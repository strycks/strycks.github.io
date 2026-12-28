+++
date = '2026-12-26T23:15:18+07:00'
draft = false
title = 'How I Used Competitive Programming in My Internship Project'
summary = 'My internship project had a tuning problem that looked like a competitive programming problem. Prefix sums and difference arrays brought one sweep down from 15 seconds to 0.04 seconds.'
tags = ['storage', 'algorithms', 'competitive-programming', 'ceph']

[params]
math = true
+++

During my internship, I built a [storage tiering system](https://github.com/strycks/rgw-intelligent-tiering) that uses an EWMA (Exponentially Weighted Moving Average) of accesses to decide when to move objects between tiers. I wanted to know if it beats the simple recency rule that big cloud providers use for intelligent tiering, which moves an object down when nobody has read it for a while. To find out, I first had to tune its parameters.

The obvious way is to try every combination in a simulator, which would take about half an hour each run. The problem looked like something from competitive programming, so I tried a few techniques from there, and the search went down to about 5 seconds. This post explains how it works.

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

The problem is then:

> Given \(N = 174{,}000\) records and \(Q = 41{,}041\) threshold pairs, find the pair with the lowest total cost.

Brute force is \(N \times Q\), about 7.1 billion steps. It takes about 15 seconds on my machine, and that is one sweep, for one \(\alpha\) and one object size. I have to search 18 values of \(\alpha\) and 7 object sizes, so there are 126 sweeps, which adds up to about half an hour.

## Replay once

The score depends on the reads and on \(\alpha\), but not on the thresholds. Changing a threshold changes the total cost, but every score stays the same.

So for each \(\alpha\), I replay the trace once and record the score of every object-day. From here on, \(\alpha\) is fixed and we work with these recorded scores.

## From objects to buckets

Sort the candidate thresholds: \(g_0 < g_1 < \dots < g_{G-1}\), where \(G = 287\). I only ever compare scores with these values, so the exact score doesn't matter, only how many candidates it reaches. One binary search finds that number, which I call the score's **bucket**:

```cpp
// Returns how many thresholds the score reaches, from 0 to thresholds.size().
// The thresholds must be sorted in increasing order.
int find_bucket(double score, const vector<double>& thresholds) {
    return upper_bound(thresholds.begin(), thresholds.end(), score)
           - thresholds.begin();
}
```

If the threshold is \(g_k\), the object is HOT when \(\text{bucket} > k\), and COLD otherwise.

For a threshold \(g_k\), the total cost is a sum over every object and every day:

$$
\text{total}(k) = \sum_{\text{object-days}} \text{day cost} + \sum_{\text{object-days}} \text{move cost}
$$

The next two sections compute each part using buckets.

## Prefix sums for the day cost

For a given threshold, the tier depends only on the bucket. All object-days in the same bucket are therefore in the same tier, and we can add up their costs in advance. For each bucket \(b\), store two totals:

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

Object A is in bucket 2 on day 1 and in bucket 0 on day 2, because its score changes from day to day. This is why we group object-days instead of objects.

In general, with threshold \(g_k\), buckets \(0..k\) are COLD and the rest are HOT:

$$
\text{day}(k) = \sum_{b \le k} \text{cold}[b] + \sum_{b > k} \text{hot}[b]
$$

This adds up 288 buckets instead of 174,000 object-days, but we would still repeat those 288 additions for every threshold. Both sums cover a contiguous range of buckets, and with prefix sums over \(\text{hot}\) and \(\text{cold}\), the sum of any range is one subtraction. Each threshold then takes constant time.

> **Prefix sum**: "Each value in the prefix sum array equals the sum of values in the original array up to that position." ([Competitive Programmer's Handbook](https://cses.fi/book/book.pdf))

## A difference array for the move cost

The move cost is harder, because it depends on the buckets of two consecutive days. Take an object whose bucket goes from \(a\) to \(b\).

It moves only if the threshold separates the two buckets, so one day is HOT and the other is COLD:

$$
\min(a, b) \le k < \max(a, b)
$$

Each pair of days therefore adds a fixed move cost to a contiguous range of thresholds. Updating every threshold in the range would be slow, so I use a difference array, which only needs two updates per range.

> **Difference array**: an array "whose values indicate the differences between consecutive values in the original array. Thus, the original array is the prefix sum array of the difference array." ([Competitive Programmer's Handbook](https://cses.fi/book/book.pdf))

To add \(v\) to every position in \([l, r)\), do `diff[l] += v` and `diff[r] -= v`. The prefix sum of `diff` then gives the final values.

For example, take 4 thresholds, a move cost of 5, and an object whose bucket goes 3 \(\rightarrow\) 1 \(\rightarrow\) 4:

| | k=0 | k=1 | k=2 | k=3 |
|---|---|---|---|---|
| 3 \(\rightarrow\) 1 adds 5 to [1, 3) | | 5 | 5 | |
| 1 \(\rightarrow\) 4 adds 5 to [1, 4) | | 5 | 5 | 5 |
| `diff` | 0 | +10 | 0 | −5 |
| **Move cost** | **0** | **10** | **10** | **5** |

With the lowest threshold the object stays HOT throughout and never moves. With the two middle ones it goes down and comes back up. With the highest one it starts in COLD and only moves up once, at the end.

## Putting it together

This is the whole sweep for two tiers:

```cpp
// One object on one day.
struct Record {
    int prev_bucket;   // the bucket that decided yesterday's tier
    int cur_bucket;    // the bucket that decided today's tier
    double hot_cost;   // today's storage + read cost if the object is in HOT
    double cold_cost;  // today's storage + read cost if the object is in COLD
};

// Returns the total cost of every candidate threshold.
// demote_cost is the cost of moving HOT -> COLD, promote_cost of COLD -> HOT.
vector<double> sweep(const vector<Record>& records, int num_thresholds,
                     double demote_cost, double promote_cost) {
    int num_buckets = num_thresholds + 1;
    vector<double> bucket_hot_cost(num_buckets);
    vector<double> bucket_cold_cost(num_buckets);
    vector<double> move_cost_diff(num_buckets);

    for (const Record& record : records) {
        bucket_hot_cost[record.cur_bucket] += record.hot_cost;
        bucket_cold_cost[record.cur_bucket] += record.cold_cost;

        // The object moves for every threshold in [low, high).
        int low = min(record.prev_bucket, record.cur_bucket);
        int high = max(record.prev_bucket, record.cur_bucket);
        bool goes_down = record.cur_bucket < record.prev_bucket;
        double cost = goes_down ? demote_cost : promote_cost;
        move_cost_diff[low] += cost;
        move_cost_diff[high] -= cost;
    }

    // Start with every bucket in HOT.
    double day_cost = 0;
    for (double cost : bucket_hot_cost) {
        day_cost += cost;
    }

    // Each step raises the threshold, which turns one more bucket COLD.
    double move_cost = 0;
    vector<double> total_cost(num_thresholds);
    for (int k = 0; k < num_thresholds; k++) {
        day_cost += bucket_cold_cost[k] - bucket_hot_cost[k];
        move_cost += move_cost_diff[k];
        total_cost[k] = day_cost + move_cost;
    }
    return total_cost;
}
```

The last loop visits the thresholds in order, so it keeps the prefix sums in two running variables instead of separate arrays.

New objects start in HOT, so their first record has `prev_bucket = num_thresholds`. That is the bucket of a score that reaches every threshold, which is HOT for any threshold we pick.

With \(N\) records and \(G\) thresholds, brute force takes \(O(N \cdot G)\) time. This version takes \(O(N \log G)\) to find the buckets and \(O(N + G)\) for the sweep.

## Three tiers

With three tiers there are two thresholds, \(g_j\) and \(g_i\) with \(j < i\). An object is HOT if \(\text{bucket} > i\), WARM if \(j < \text{bucket} \le i\), and COLD otherwise.

The day cost works the same way. Each tier covers a contiguous range of buckets, so it takes three range sums instead of two.

The move cost now depends on both \(i\) and \(j\), so we need a 2D table and a 2D difference array. Take an object that goes from bucket 3 to bucket 1, and say HOT \(\rightarrow\) WARM costs 5, HOT \(\rightarrow\) COLD costs 8 and WARM \(\rightarrow\) COLD costs 4. The move cost for each pair of thresholds is:

| | j=0 | j=1 | j=2 |
|---|---|---|---|
| **i=1** | 5 | | |
| **i=2** | 5 | 8 | |
| **i=3** | 0 | 4 | 4 |

The same costs are next to each other. For example, raising \(i\) from 1 to 2 only affects bucket 2, and this object is never in bucket 2, so its cost stays the same.

A threshold only matters to this object when it reaches one of the object's own two buckets. Those two points cut each axis into at most 3 pieces, so the table has at most 9 rectangles, each with a single cost. In a 2D difference array, adding a value to a whole rectangle takes four updates, one for each corner:

```cpp
// Adds value to every cell in rows [row_begin, row_end)
// and columns [col_begin, col_end).
void add_to_rectangle(vector<vector<double>>& diff,
                      int row_begin, int row_end,
                      int col_begin, int col_end, double value) {
    diff[row_begin][col_begin] += value;
    diff[row_begin][col_end] -= value;
    diff[row_end][col_begin] -= value;
    diff[row_end][col_end] += value;
}
```

After adding every pair of days, a running sum down the columns and then along the rows turns `diff` into the final table (the usual one-pass 2D prefix sum formula works too). The move cost of any threshold pair is then one lookup.

With four or more tiers, the full table gets too big and the search needs a different approach. This post is already long, so I'll leave that for another one.

## How much faster?

I timed one sweep with three tiers, one \(\alpha\) and all 41,041 pairs. I ran each method 200 times, and each run used one thread of a Ryzen 9 3950X:

| Method | Mean | p95 | p99 |
|---|---|---|---|
| Brute force: replay the trace for every pair | 15,028 ms | 15,083 ms | 15,099 ms |
| Build the tables, then look up every pair | 38.4 ms | 38.8 ms | 40.3 ms |

Almost all of those 38.4 ms go into building the tables (36.8 ms on average). Looking up all 41,041 pairs takes only 1.6 ms.

On average, the second method is about 390 times faster, and both find the same minimum cost. At these speeds, all 126 sweeps take about 5 seconds instead of 32 minutes.

## Outro

Finding the best thresholds is only a small part of what the simulator does. To find out whether the tuned policy is any good, I compared it with the recency rule and with a lower bound, which is the cheapest possible cost if you knew every future read (computed with dynamic programming). These are the results for 1 GiB objects (on synthetic traces):

| Workload | EWMA vs recency | EWMA vs lower bound |
|---|---|---|
| Mixed | 16% cheaper | 43% more expensive |
| Periodic | 4% cheaper | 10% more expensive |
| Archive | about the same | 32% more expensive |

The tuned EWMA wins or ties here, but on the archive workload, recency is still cheaper for a few of the smaller object sizes. EWMA loses there mainly on objects that are written once and then barely read.

No real policy can fully close the gap to the lower bound, since, I believe, none of them can see the future. But some reads can be predicted. If an object is read every week or every month, a policy could detect that period and move the object back to HOT before the next read. There is a [draft design for Ceph](https://github.com/ceph/ceph/pull/73695) (I contributed a small part of it) that proposes this, using autocorrelation to find the period.

Binary search, prefix sums and difference arrays are nothing new if you do competitive programming, but it was nice to find a use for them in a storage project.

The full simulator is [on GitHub](https://github.com/strycks/rgw-intelligent-tiering/tree/main/algo) if you want to look around. Thanks for reading!

P.S. Thanks to [Yang Tuấn Anh](https://www.yangtuananh.dev) for the valuable review. He helped me a lot with my first ever blog post.
