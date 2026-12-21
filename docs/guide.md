# The digit reader: learner workbook

You are deciding whether to use a digit reader for a postal sorting line.
Write your prediction before you look at each result. Use a copy of the
[report sheet](../report-template.md). If you have a saved SYNRAX run, use
its counts in place of the examples below.

## E01 · What does the network learn?

A digit starts as a grid of light and dark squares. A small filter slides
across it looking for a pattern such as an edge. Reusing the same filter
at many positions lets the network recognize that pattern in several places.
The last layer gives ten scores, one per digit. The highest score wins.

Open the [layer walkthrough](../assets/network.md). Follow a single square
from the first layer to the last pooled map. Predict whether moving a digit
one pixel changes the winning score, the winning digit, or both. Check the
two sets of scores. Why might a shift change which pixels get averaged?

During training the network compares its scores with target scores.
Back-propagation works backwards through the layers to find how a small
weight change affects the loss. The optimizer uses those gradients to
update the weights. A pass visits the entire training set once.

**Try it:** Compare the first and last points on the loss curve. Mean
squared error (MSE) averages squared score differences across ten outputs
and all examples. Can loss improve even when the top guess stays the same?
Give an example using two scores.

## E02 · Will it read new examples?

Choose a set for each job: **train**, **validation**, **test**.
Which updates weights? Which helps choose a rejection rule? Which should
stay sealed until those choices are frozen?

Calculate the error for 17 mistakes in 1,200 training examples and 10 in
300 test examples. Subtract the first percentage from the second. Explain
why fewer mistakes can still mean a higher error rate. Check the paper's
test population before interpreting the difference from its 3.4%.

## E03 · Has it learned a typeface?

One printed example out of 100 was wrong. The authors counted zero errors
in 700 printed examples. Read the [generation recipe](../data/README.md).
How many new fonts did our test introduce? Sketch a stronger experiment:
assign entire fonts to sets before rendering any digits. Explain why a new
rotation of a familiar font answers a different question.

## E04 · When should it ask for help?

Call the top two scores `a` and `b`, highest first. Accept only if **all**
three checks pass: `a > -1`, `b < 0`, `a − b > 0.25`. Scores range from
−1 to 1. They are not probabilities.

| Example | a | b | Accept or send to a person? |
|---|---:|---:|---|
| A | 0.80 | −0.20 | |
| B | 0.80 | 0.10 | |
| C | 0.15 | −0.10 | |

On the full test set, 280 correct and 4 wrong predictions passed. Another
16 went to review. Calculate coverage, rejection rate and error among
accepted guesses. Which denominator would a customer care about? How many
of the original 10 wrong guesses did the rule catch? If nothing passes,
coverage is zero and accepted error is undefined.

## E05 · Does the rule transfer?

On the distorted subset a separately selected rule accepted 176 correct
and 2 wrong guesses and rejected 22. Compute the same three rates. Both
rules targeted at most 1% accepted error on validation data. Did either
meet that target on its test population? Why would changing the threshold
after seeing this result make a new test necessary?

## E06 · Who made the mistake?

Read the [error table](../outputs/README.md). Rows describe given labels.
How often did a 2 become a 3? How often did the reverse happen? In a
workspace with example review, inspect one such image before looking at
the model's scores. Ask a second reader for a label without showing them
your answer. Keep the source label and both judgments.

Describe one observation that could support a broken crop and one that
could support a wrong label. If you only have the scores, record
“insufficient evidence.” What would you need to defend the paper's
explanation of its errors?

## E07 · How fast is fast enough?

For a batch of 32, estimate digits per second as `32,000 / milliseconds`.
Use the middle time after sorting nine trials. Compare preparation,
inference and the combined path separately. Can this measurement predict
how many envelopes a camera system can read in a minute? List the missing
steps and consider how often a person would need to intervene.

## Decide

Write a two-sentence recommendation for the sorting team. Include an error
rate with its denominator and one question that still needs real data.
Check your [answers and the 13 comparisons](../outputs/README.md). Then
propose [one controlled change](../workflows/README.md#change-one-condition).
