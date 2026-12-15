# Local project runs

repo2demo ran against its own checkout and PlaybookVision with the pinned local model and the same Docker sandbox used for public repositories. These runs sit outside the 25-repository evaluation.

| Automatic run | Source commit | Outcome | Attempts | Elapsed |
|---|---|---|---:|---:|
| repo2demo | `917b8e6829db` | Infrastructure unavailable | 1 | 306 s |
| PlaybookVision | `79892c1a4877` | Plan validation failed (category `unclear`) | 3 | 710 s |
| laptop-llm-speedrun | — | Optional local checkout absent | — | — |

The self-run selected `repo2demo doctor`, which checks the host's Docker and model installation. Those prerequisites are outside the isolated target container. PlaybookVision's three plans proposed placeholder media or model files, and validation rejected them before execution. Neither automatic run produced a video. The external drive holds the full attempt evidence. [Machine-readable results](results.json) · [Earlier runs](../eval/dogfood-history/6c1e7aee039b95ab/README.md)

## Maintainer-selected examples

After the automatic runs failed, we selected one real operation in each project and recorded it in the same offline sandbox. Each example passed an output check, a separate model functionality check, caption verification and an agent review of the finished video. The two examples are excluded from the automatic success rates.

| Project | Recorded operation | Ten-second preview |
|---|---|---|
| repo2demo | The bundled core example validates a CLI plan, redacts a sample credential and refuses a GPU-required plan. | [Watch the core example](../assets/repo2demo-core.gif) |
| PlaybookVision | With an illustrative scale of 0.1 feet per pixel, the library maps `(470, 250)` pixels to `(47, 25)` feet and back. All three input points match their known court positions. The recording covers projection math on labeled input. | [Watch the projection example](../assets/playbookvision-projection.gif) |

The full local videos are available as `demos/repo2demo-example.mp4` and `demos/PlaybookVision-example.mp4` with the external drive mounted. The source revision, exact observed output and video hashes are recorded for each example. [Recording records](results.json)
