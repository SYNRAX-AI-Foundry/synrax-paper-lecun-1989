# A zero moves one pixel

This is `test:0` from the [example run](../outputs/reference.json). The label
is zero. Each column of the picture is one pixel. The bright loop is the
input. The two panels on the right show the first filter’s response after
training, before and after moving the input right. A dot is a low response;
a hash mark is a high one. The probe pads the left edge and drops the
rightmost column. This extra trial stays outside the benchmark.

```text
Input (28 × 28)               Original (24 × 24)        Shifted (24 × 24)
............................
............................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............::..............  ........................  ........................
...........*###;............  ..........:.............  ...........:............
..........=#*+##;...........  .........+**+:;.........  ..........+**+:;........
..........=#:..##:..........  .........=##++=;........  ..........=##++=;.......
..........+#+..;#*..........  .........+*+.:=*:.......  ..........+*+.:=*:......
..........:#*...*#:.........  .........:*;..;*+.......  ..........:*;..;*+......
...........*#;..+#+.........  ..........+=...=*.......  ...........+=...=*......
...........:##..:#*.........  ..........:=:..+*:......  ...........:=:..+*:.....
............=#*.;#*.........  ..........:++:;**;......  ...........:++:;**;.....
.............=####;.........  ...........+*=**=:......  ............+*=**=:.....
..............;==:..........  ............+**=:.......  .............+**=:......
............................  .............::.........  ..............::........
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................  ........................  ........................
............................
............................
```

## Trace a signal

The filter scans a 5 × 5 patch, using the same 25 weights everywhere.
A 28-pixel row has 24 places for such a filter. Pooling averages adjacent
2 × 2 groups. A one-pixel move can put an edge in a different group.
The receptive field tells you how much of the original input can affect
one cell. Follow [Figure 4 and Table 1](https://proceedings.neurips.cc/paper_files/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

| Stage | Maps × height × width | Field width | Learned numbers |
|---|---|---:|---:|
| First convolution | 4 × 24 × 24 | 5 | 4 × (25 + 1) = 104 |
| First pooling | 4 × 12 × 12 | 6 | 8 |
| Second convolution | 12 × 8 × 8 | 14 | 20 × 25 + 12 = 512 |
| Second pooling | 12 × 4 × 4 | 16 | 24 |
| Digit scores | 10 | 28 | 10 × (192 + 1) = 1,930 |

The second convolution uses 20 selected pairs of maps. Each pooling map
has a learned scale and offset in this reconstruction. Shared weights let
**2,578 parameters** serve **98,442 connections** including biases. Counting
784 inputs, 3,840 hidden cells, ten outputs and a shared constant gives
**4,635 units**. The guided model uses tanh and Adam (rate 0.003, batch 64,
seed 42) in place of an exact historical training implementation.

## Which score wins?

| Digit | Before training | Trained | Trained, shifted |
|---:|---:|---:|---:|
| 0 | 0.0833 | **0.7106** | -0.8754 |
| 1 | -0.1060 | -1.0000 | -0.9979 |
| 2 | -0.1638 | -0.9553 | **-0.7767** |
| 3 | 0.0471 | -0.9999 | -1.0000 |
| 4 | **0.1550** | -0.9998 | -0.9986 |
| 5 | -0.0588 | -0.9960 | -0.9743 |
| 6 | -0.1405 | -0.9484 | -0.8566 |
| 7 | 0.0614 | -0.9993 | -0.9357 |
| 8 | -0.1281 | -0.9976 | -0.9806 |
| 9 | 0.0313 | -0.9652 | -0.9987 |

The trained guess changes from **0 to 2**. Even the highest shifted score
is negative. The margin over the runner-up is below 0.25, so the E04 rule
would send the shifted example to review. One example shows a possible
failure; measuring its frequency would need a separate experiment.

## Training loss

Each block represents roughly 0.01 MSE. The bars show selected passes;
the example report includes all 30. Compare the early drop with the small
changes near the end.

```text
Pass    MSE
   1    0.4564  ██████████████████████████████████████████████
   2    0.3837  ██████████████████████████████████████
   5    0.3288  █████████████████████████████████
  10    0.1372  ██████████████
  15    0.0747  ███████
  20    0.0493  █████
  25    0.0343  ███
  30    0.0259  ███
```

[Return to the workbook](../docs/guide.md)
