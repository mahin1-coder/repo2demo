# Local project runs

repo2demo ran against its own checkout and PlaybookVision with the pinned local model and the same Docker sandbox used for public repositories. These runs sit outside the 25-repository evaluation.

| Automatic run | Source commit | Outcome | Attempts | Elapsed |
|---|---|---|---:|---:|
| repo2demo | `917b8e6829db` | Infrastructure unavailable | 1 | 306 s |
| PlaybookVision | `79892c1a4877` | Plan validation failed (category `unclear`) | 3 | 710 s |
| laptop-llm-speedrun | — | Optional local checkout absent | — | — |

The self-run selected `repo2demo doctor`, which checks the host's Docker and model installation. Those prerequisites are outside the isolated target container. PlaybookVision's three plans proposed placeholder media or model files, and validation rejected them before execution. Neither automatic run produced a video. The external drive holds the full attempt evidence. [Machine-readable results](results.json) · [Earlier runs](../eval/dogfood-history/6c1e7aee039b95ab/README.md)
