# Can a digit reader tell when to ask for help?

**Handwritten Digit Recognition with a Back-Propagation Network · Le Cun et al., 1989**

Imagine a sorter reading postal codes. On a batch of 300 digits it makes
10 mistakes. You can send 16 uncertain digits to a person for review.
How many mistakes will still get through?

Work through **seven activities** with one small neural network. Follow a
digit through its layers, test a one-pixel move, and decide when to trust a
guess. Compare your reasoning with [the paper, §5, pp. 402–403](https://proceedings.neurips.cc/paper_files/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

### Start here

1. **Learn in your browser.** Open the [workbook](docs/guide.md) with a
   [blank report](report-template.md). You only need basic fractions.
   Use the [network diagrams](assets/network.md) and [worked results](outputs/README.md)
   to check your answers. No account or software required.
2. **Run your own copy.** Follow the [SYNRAX import and run instructions](workflows/README.md).
   The [v1.0.0 archive](https://github.com/SYNRAX-AI-Foundry/synrax-paper-lecun-1989/releases/download/v1.0.0/lecun-1989.synrax)
   contains the same project as the tagged Git snapshot. Training needs
   a separately approved provider and CPU worker.
3. **Investigate.** Change one condition in a separate experiment.
   Use the [data notes](data/README.md) to decide which comparisons are fair.

### What the experiment can tell us

The paper reports **3.4%** error on a mixture of postal and printed digits.
Our example gives **3.33%** on generated shapes from one font. The closeness
is interesting, but it says little about real handwriting. The original
images, fonts, solver and hardware differ. All 13 comparisons are **partial**.

The [study and lesson](lesson.json) describe the seven activities and the
published claims. [Reference evidence](outputs/reference.json) comes from
one synthetic CPU run. It is an example for reading offline, separate from
the results you produce in your own workspace.

### Source and rights

Y. Le Cun, B. Boser, J. S. Denker, D. Henderson, R. E. Howard, W. Hubbard
and L. D. Jackel, *Handwritten Digit Recognition with a Back-Propagation
Network*, Advances in Neural Information Processing Systems 2, pp. 396–404.
This independent teaching project links to the paper. The [project license](LICENSE)
covers the project materials. No paper scans, USPS records, fonts, model
weights, executable plugins or runtime images are distributed here.
