+++
date = '2026-12-26T23:15:18+07:00'
draft = false
title = 'How I Used Competitive Programming in My Internship Project'
summary = 'My internship project had a tuning problem that looked a lot like a competitive programming problem. Prefix sums and difference arrays took one sweep from 15 seconds to 0.04.'
tags = ['storage', 'algorithms', 'competitive-programming', 'ceph']

[params]
math = true
+++

During my internship, I built a [storage tiering system](https://github.com/strycks/rgw-intelligent-tiering) that uses an EWMA (Exponentially Weighted Moving Average) of accesses to decide when to move objects between tiers. The idea looks good on paper. But to see if it really beats the simple recency rule that big cloud providers use for intelligent tiering (move an object down when nobody has read it for a while), I had to tune its parameters.

The obvious way is to try every combination in a simulator, which would take about half an hour each run. Then I noticed that the whole thing looked like a competitive programming problem. With a few classic tricks, it was down to about 5 seconds.

So yes, prefix sums and difference arrays do show up in real projects. Here is how.

## The problem

Object storage has a hot tier, which is expensive to store in and cheap to read from, and colder tiers, which are the reverse. My policy keeps a score for each object, a moving average of its daily reads:

$$
s_d = \alpha \, y_d + (1 - \alpha) \, s_{d-1}
$$

Here \(y_d\) is the number of reads on day \(d\). Each day, the policy compares the latest score with its thresholds. With two tiers there is one threshold \(\theta\): the object goes to HOT if \(s \ge \theta\), and to COLD otherwise.

For a given \(\theta\), the total cost has two parts:

- **Day cost**: storage plus reads, which depends on the tier the object is in that day.
- **Move cost**: paid whenever the tier differs from the day before.

The goal is to find the thresholds with the lowest total cost.

A threshold can be any positive number, so I need a finite list of candidates. Scores range from tiny fractions to hundreds, so I start at 0.0001 and grow by 5% each time until 100. That gives 284 values. Adding 100 itself and the two thresholds I was already using (0.25 and 1) makes 287. With three tiers there are two thresholds, and the first must be higher than the second, so that leaves \((287 \times 286) / 2 = 41{,}041\) pairs to try.

My trace has 2,000 objects over an 87-day tuning window, so 174,000 object-days (one object on one day).

So the problem simplifies to this:

> Given \(N = 174{,}000\) records and \(Q = 41{,}041\) threshold pairs, find the pair with the lowest total cost.

Brute force is \(N \times Q\), about 7.1 billion steps. That's a clear Time Limit Exceeded and it ran for about 15 seconds on my machine. And that's only one sweep. I have to search 18 values of \(\alpha\) and 7 object sizes, so there are 126 sweeps, which adds up to about half an hour.

Nobody was going to give me a TLE verdict, but I still didn't want to wait. Let's optimize it.

## Replay once

The first observation is a simple one: the score depends on the reads and on \(\alpha\), but not on the thresholds. So for each \(\alpha\), I replay the trace once and record the score of every object-day.

## Replace scores with buckets

Sort the candidate thresholds: \(g_0 < g_1 < \dots < g_{G-1}\), where \(G = 287\). I only ever compare scores with these values, so the exact score doesn't matter, only how many candidates it reaches. One binary search finds that number, which I call the score's **bucket**:

```cpp
// bucket returns how many thresholds are <= s, from 0 to thresholds.size().
int bucket(double s, const vector<double>& thresholds) {
    return upper_bound(thresholds.begin(), thresholds.end(), s)
           - thresholds.begin();
}
```

This gives a handy rule: if the threshold is \(g_k\), the object is HOT exactly when \(\text{bucket} > k\).

## From objects to buckets

Why bother with buckets? Because they let us stop thinking about individual objects. The total cost is a sum over every object and every day:

$$
\text{total}(k) = \sum_{\text{object-days}} \text{day cost} + \sum_{\text{object-days}} \text{move cost}
$$

Let's look at the day cost first. For a given threshold, the bucket alone decides the tier. So all object-days in the same bucket always go HOT together or COLD together, and we can add up their costs in advance. For each bucket \(b\), store two totals:

- \(\text{hot}[b]\): what its object-days would cost if they were all HOT.
- \(\text{cold}[b]\): what they would cost if they were all COLD.

Here is a small example with 2 thresholds, so 3 buckets. HOT costs 3 per day. COLD costs 1 per day plus 4 per read.

| Object-day | Reads | Bucket | Cost if HOT | Cost if COLD |
|---|---|---|---|---|
| A, day 1 | 2 | 2 | 3 | 9 |
| A, day 2 | 0 | 0 | 3 | 1 |
| B, day 1 | 1 | 2 | 3 | 5 |
| B, day 2 | 0 | 1 | 3 | 1 |

Group the rows by bucket:

| Bucket | hot | cold |
|---|---|---|
| 0 | 3 | 1 |
| 1 | 3 | 1 |
| 2 | 6 | 14 |

With threshold \(g_1\), buckets 0 and 1 are COLD and bucket 2 is HOT, so the day cost is 1 + 1 + 6 = 8. Adding up the four object-days one by one gives the same 8.

Notice that object A is in bucket 2 on one day and bucket 0 on the next. We're grouping object-days, not whole objects.

In general, with threshold \(g_k\), buckets \(0..k\) are COLD and the rest are HOT:

$$
\text{day}(k) = \sum_{b \le k} \text{cold}[b] + \sum_{b > k} \text{hot}[b]
$$

Just like that, a sum over 174,000 object-days has become a sum over 288 buckets. The move cost is trickier, so we'll get to it after finishing the day cost.

## Prefix sums for the day cost

Computing that formula naively still takes 288 additions per threshold. But each of its two sums covers a contiguous range of buckets, so with prefix sums over \(\text{hot}\) and \(\text{cold}\), each threshold takes \(O(1)\).

## A difference array for the move cost

Now the hard part. The move cost can't be added up bucket by bucket, because it depends on two consecutive days, and so on two buckets. Take an object whose bucket goes from \(a\) to \(b\).

It moves only if the threshold separates the two buckets, so one day is HOT and the other is COLD:

$$
\min(a, b) \le k < \max(a, b)
$$

So each pair of days adds a fixed move cost to a contiguous range of thresholds. Lots of range updates, and we only read the result once at the end: that's exactly what a difference array is for. To add \(v\) to the range \([l, r)\), do two updates, `diff[l] += v` and `diff[r] -= v`. A running sum at the end computes the final values.

For example, take 4 thresholds, a move cost of 5, and an object whose bucket goes 3 \(\rightarrow\) 1 \(\rightarrow\) 4:

| | k=0 | k=1 | k=2 | k=3 |
|---|---|---|---|---|
| 3 \(\rightarrow\) 1 adds 5 to [1, 3) | | 5 | 5 | |
| 1 \(\rightarrow\) 4 adds 5 to [1, 4) | | 5 | 5 | 5 |
| `diff` | 0 | +10 | 0 | −5 |
| **Move cost** | **0** | **10** | **10** | **5** |

With the lowest threshold the object stays HOT throughout and never moves. With the two middle ones it goes down and comes back up. With the highest one it starts in COLD and only moves up once, at the end.

## Putting it together

Here is the whole two-tier sweep. It returns the total cost of every candidate threshold:

```cpp
// Record is one object on one day.
struct Record {
    int prev, cur;     // buckets that decided yesterday's and today's tier
    double hot, cold;  // today's storage + read cost in each tier
};

// sweep returns the total cost for each of the G thresholds.
// down and up are the costs of moving HOT->COLD and COLD->HOT.
vector<double> sweep(const vector<Record>& recs, int G, double down, double up) {
    vector<double> hot(G + 1), cold(G + 1), diff(G + 1);
    double hotTotal = 0;

    for (const Record& r : recs) {
        hot[r.cur] += r.hot;
        cold[r.cur] += r.cold;
        hotTotal += r.hot;

        if (r.prev > r.cur) {  // moves down for k in [cur, prev)
            diff[r.cur] += down;
            diff[r.prev] -= down;
        } else {               // moves up for k in [prev, cur)
            diff[r.prev] += up;
            diff[r.cur] -= up;
        }
    }

    vector<double> total(G);
    double hotSum = 0, coldSum = 0, move = 0;
    for (int k = 0; k < G; k++) {
        hotSum += hot[k];
        coldSum += cold[k];
        move += diff[k];
        total[k] = coldSum + (hotTotal - hotSum) + move;
    }
    return total;
}
```

One small trick: new objects start in HOT, so their first record gets `prev = G`. That is the bucket of a score that reaches every threshold, so it's HOT whichever one we pick, and there's no special case to handle.

For \(N\) records, brute force costs \(O(N \cdot G)\). This costs \(O(N \log G)\) to assign scores to their corresponding buckets, then \(O(N + G)\) for the sweep.

## Three tiers - same idea but in 2D

With three tiers there are two thresholds, \(g_j\) and \(g_i\) with \(j < i\). An object is HOT if \(\text{bucket} > i\), WARM if \(j < \text{bucket} \le i\), and COLD otherwise.

The day cost barely changes. Each tier still owns a contiguous range of buckets, so it just takes three range sums instead of two.

The move cost now depends on both \(i\) and \(j\), so it becomes a 2D table. Take an object that goes from bucket 3 to bucket 1, and say HOT \(\rightarrow\) WARM costs 5, HOT \(\rightarrow\) COLD costs 8 and WARM \(\rightarrow\) COLD costs 4. Trying every pair by hand gives:

| | j=0 | j=1 | j=2 |
|---|---|---|---|
| **i=1** | 5 | | |
| **i=2** | 5 | 8 | |
| **i=3** | 0 | 4 | 4 |

Equal costs form blocks. For example, raising \(i\) from 1 to 2 only affects bucket 2, and this object is never in bucket 2, so its cost stays the same.

A threshold only matters to this object when it reaches one of the object's own two buckets. Those two points cut each axis into at most 3 pieces, so the table has at most 9 blocks. Each block is a rectangle, and adding a constant to a whole rectangle takes only four updates:

```cpp
// addRect adds v to every cell in rows [r0, r1) and columns [c0, c1).
void addRect(vector<vector<double>>& diff,
             int r0, int r1, int c0, int c1, double v) {
    diff[r0][c0] += v;
    diff[r0][c1] -= v;
    diff[r1][c0] -= v;
    diff[r1][c1] += v;
}
```

After all the pairs are added, one running sum down the columns and one along the rows turn `diff` into the final lookup table for any threshold pair (the usual one-pass 2D prefix sum formula works too).

With four or more tiers, a full table gets too big, so the search needs a different approach. This post is already quite long, so I'll save that for a future one.

## How much faster?

I timed one sweep with three tiers, one \(\alpha\), all 41,041 pairs, on one thread of a Ryzen 9 3950X.

| Method | Time |
|---|---|
| Replay the trace for every pair | 14.8 s |
| Build the tables, then look up every pair | 0.039 s |
| *of which: building the tables* | *0.037 s* |
| *of which: 41,041 lookups* | *0.002 s* |

That's about 380 times faster, and both find the same minimum cost. At these speeds, all 126 sweeps are about 5 seconds of work instead of 31 minutes. Accepted!

## Outro

Finding the best thresholds is only a small part of what the simulator does. To find out whether the tuned policy is any good, I compared it with the recency rule and with a lower bound, which is the cheapest possible cost if you knew every future read (that one is a small dynamic programming, so more competitive programming!). These are the results for 1 GiB objects (on synthetic traces):

| Workload | EWMA vs recency | EWMA vs lower bound |
|---|---|---|
| Mixed | 16% cheaper | 43% more expensive |
| Periodic | 4% cheaper | 10% more expensive |
| Archive | about the same | 32% more expensive |

So the tuned EWMA wins or ties here, but not always: on the archive workload, recency is still cheaper for a few of the smaller object sizes. And no real policy can fully close the gap to the lower bound, since, I believe, none of them can see the future.

If you've done competitive programming, nothing here was new to you: binary search, prefix sums, difference arrays. What I found interesting is that a storage problem turned out to be one of those problems in disguise.

The full simulator is [on GitHub](https://github.com/strycks/rgw-intelligent-tiering/tree/main/algo) if you want to look around. Thanks for reading!
