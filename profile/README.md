# Ironflow

Agents and workflows need history that survives crashes, retries and short-lived machines. Ironflowx builds that layer in Rust: open, MIT-licensed, and usable piece by piece.

It is inspired by [Ironflow](https://ironflow.run). Ironflow 1.x, the shipping product, stays under the Ironflow License.

**Original author and architect of both projects:** [Altug Sahin](https://github.com/sahina)

![Layers: your agents and workflows sit on the ironflow engine (in development), which sits on the foundation crates (in early development) and segment-log (released), which writes sealed history to disk. Dashed layers are not yet built on segment-log.](https://raw.githubusercontent.com/ironflowx/.github/main/profile/layers.svg)

| Project | What it is | Status |
| --- | --- | --- |
| [segment-log](https://github.com/ironflowx/segment-log) | Embedded append-only event log. Group commit: one fsync per batch of appends. Per-stream revisions, idempotency keys, seal. | [![latest release](https://img.shields.io/github/v/release/ironflowx/segment-log?label=released&color=1a7f37)](https://github.com/ironflowx/segment-log/releases/latest) |
| [ironflow](https://github.com/ironflowx/ironflow) | Ironflow engine | In development |
| [foundation](https://github.com/ironflowx/foundation) | Shared foundation crates | Early development · [![latest release](https://img.shields.io/github/v/release/ironflowx/foundation?label=latest%20release)](https://github.com/ironflowx/foundation/releases/latest) |

All projects are MIT licensed. Issues welcome — see the [contributing guide](https://github.com/ironflowx/.github/blob/main/CONTRIBUTING.md). Pull requests are by invitation. Report security problems privately as described in the [security policy](https://github.com/ironflowx/.github/blob/main/SECURITY.md).
