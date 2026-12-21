# Answer key and example results

[Try the questions first](../docs/guide.md). These numbers come from a
[saved CPU run](reference.json) using the [study protocol](../lesson.json).
They are a reading aid. Keep your own attempts, including failures, separate.

## Thirteen claims

Published values: [Le Cun et al., §5](https://proceedings.neurips.cc/paper_files/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf),
p. 402 for E01–E06 and p. 403 for E07. The last column uses synthetic
digits. All comparisons stay **partial**.

| Activity and measure | Paper | Example |
|---|---:|---:|
| E01 Training error | 1.1% | 17/1,200 = 1.42% |
| E01 Training MSE | 0.017 | 0.02619 |
| E02 Test error | 3.4% | 10/300 = 3.33% |
| E02 Test MSE | 0.024 | 0.03961 |
| E03 Printed mistakes | 0/700 | 1/100 |
| E04 Error among accepted | 1% | 4/284 = 1.41% |
| E04 Rejected | 5.7% | 16/300 = 5.33% |
| E05 Error among accepted, handwriting proxy | 1% | 2/178 = 1.12% |
| E05 Rejected, handwriting proxy | 9% | 22/200 = 11% |
| E06 Errors attributed to segmentation | About 50% | Unreviewed |
| E06 Errors attributed to labels | About 25% | Unreviewed |
| E07 Normalized digits/s | Over 30 | About 37,950 on one modern CPU thread |
| E07 Camera to decision, digits/s | 10–12 | Unmeasured |

## E01–E03 · Learning and transfer

Training adjusts the weights. Validation chooses thresholds. Test measures
the frozen choices. For targets +1 and −1, moving scores from (0.6, −0.2)
to (0.9, −0.9) reduces both squared errors and leaves the winner unchanged.
The last pass averages losses while weights are changing; the training
MSE above evaluates the final weights.

The test error exceeds training error by **1.92 percentage points** before
rounding. One test mistake moves the rate by a third of a percentage
point. The apparent proximity to 3.4% cannot verify the historical claim.
Our test introduced **zero** new fonts.

## E04–E05 · The cost of asking for help

A passes. B fails because its runner-up is above zero. C has a gap of
exactly 0.25, so it fails the strict greater-than check.

* **All digits:** 284/300 = 94.67% coverage. Review caught six of the
  ten errors and also diverted ten correct guesses. Four mistakes got
  through. Accepted error uses 284 as the denominator.
* **Distorted digits:** 178/200 = 89% coverage. The second rule used
  `a > −1`, `b < 0.5`, `a − b > 0.5`. Its 22 rejections can exceed 16
  because the threshold settings changed.

Both test error rates among accepted cases exceeded 1%. The paper chose
thresholds on its test set. Here the target applies to validation only.
Retuning on these results would use up the independent test.

## E06 · All ten mistakes

Each row of the full matrix in `activities.E06.matrix` contains 30
examples. Here are the nonzero cells away from its diagonal:

| Given | Guessed (count) |
|---|---|
| 0 | 9 (1) |
| 2 | 3 (2) |
| 3 | 2 (2) |
| 6 | 8 (1), 9 (1) |
| 7 | 1 (1), 2 (1) |
| 9 | 8 (1) |

The swap between 2 and 3 accounts for four errors. A stroke cut off at a
crop boundary could suggest segmentation trouble. Readers who independently
agree against the given label could flag it for review. Neither cause follows
from the matrix alone. Zero reviews means the cause percentages are unknown.

## E07 · Timing boundaries

With PyTorch 2.6.0+cpu, float32, one x86-64 CPU thread and batches of 32,
the median of nine trials after three warm-ups was 0.341 ms for preparation,
0.843 ms for inference and 1.025 ms for both measured together. Each is a
separate measurement. The inference rate is about 32,000 / 0.843 digits/s.
Hardware and load change the timings. Capture, address location,
segmentation and human review are outside the clock.

**Example decision:** Four of the 284 accepted guesses were wrong, above
our 1% goal. Before relying on the reader, measure that rate on a fresh,
permitted sample of real postal digits and time the review queue.
