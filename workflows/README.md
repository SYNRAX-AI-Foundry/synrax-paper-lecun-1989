# Import, run and compare

## Import the study

In SYNRAX, open **Projects → Import project**. Pick one route:

* **Public Git repository**: enter
  `https://github.com/SYNRAX-AI-Foundry/synrax-paper-lecun-1989`
  and tag `v1.0.0`. Use the full reviewed commit for a fixed reference.
* **.synrax file**: download `lecun-1989.synrax` from the
  [release](https://github.com/SYNRAX-AI-Foundry/synrax-paper-lecun-1989/releases/tag/v1.0.0).
  Verify its SHA-256 with the release checksum. GitHub's automatic source
  ZIP has a wrapper directory; use the attached `.synrax` file.

Choose **Check project**. Review *Digit recognition · Le Cun 1989*,
version `1.0.0`, the files and project digest. Compare the project digest
with the release notes. The archive checksum covers different bytes.
If something differs, stop and obtain the reviewed version. Choose
**Confirm import** for a new project. Preserve existing local work by
importing a copy when needed.

## Run one training job

Importing this blueprint only copies material. It requires no execution
permissions, network downloads of data or plugin installation. The
[lesson requirements](../lesson-requirements.json) apply to a new run.

1. An operator must independently trust the project and approve the
   `org.synrax.digit-study` algorithm and evaluator matching the listed
   hashes. The optional lab needs `synrax.paper-cpu/v1` and a catalog
   entry for the exact project, commit and protocol. A different project
   using the same provider has a different approval.
2. In signed Workbench the operator must arrange a signed CPU runtime
   and offer the job for this imported copy. Open **Projects → Manage →
   Project jobs**. Verify the offer and time limit before approving it.
   The reference run used one CPU, 2,048 MiB and a 120-second limit.
   In an optional Paper Lab with a matching catalog and worker, use
   **Run experiment** instead. Use one route per attempt.
3. Open the completed report. Check for E01 through E07 and 13 comparisons.
   Save your evidence ID and environment in a [report](../report-template.md).
   Reading a saved result does not require another training job.

**No offer or missing worker?** Ask the operator to check the project
digest, approved release, permissions and worker availability. Do not
approve a different provider to clear an error. After interruption,
look for a completed report before requesting a retry. The public project
does not provide access to a SYNRAX installation. Anyone can use the
[offline exercise](../docs/guide.md) and the included example.

## Change one condition

Use a separate exploratory project for each variation. Keep the guided
report intact. These are experiment designs; the archive runs one fixed
protocol. Changing settings requires new fingerprints and review.

| Question | Vary | Hold fixed | Record |
|---|---|---|---|
| Does initialization change the optimizer ranking? | Adam, SGD, momentum × model seeds 42 and 43 | Data seed 42, split identities, 30 passes, batch 64 | Validation error per run and failed attempts |
| Does pooling matter at both sizes? | First 600 or all 1,200 training rows × average or max | Same validation and test rows, Adam, model seed 42 | Mistake count out of 300 for each pair |

Use separately reviewed pooling providers and matching checkpoints. More
rows per pass also mean more weight updates. Two seeds cannot establish
a general ranking. If the test results influence your choice, describe
the comparison as exploratory and reserve new data for confirmation.
