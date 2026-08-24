# sebzaduka/openpilot

Project information, fork-specific features, update and provenance details,
upstream resources, and data-collection notes are in the
[project wiki](https://github.com/sebzaduka/openpilot/wiki).

## Source baseline

`sbz-src` is based on [EVPilot's `stg-src`](https://github.com/evpilotgo/openpilot/tree/stg-src)
at [`e28c86c05`](https://github.com/evpilotgo/openpilot/commit/e28c86c05f4aba25b8158a85b6911e68422acb3e).
This fork adds a one-second right scroll-wheel press to toggle MADS on
Rivians with the longitudinal harness upgrade when no trailer is detected.

## License and safety notice

This repository is released under the [MIT License](LICENSE) and contains work
derived from EVPilot, xnor-tech, sunnypilot, and comma.ai openpilot, along with the
fork-specific changes described above.

> **This is alpha-quality software for research purposes, not a product. You
> are responsible for complying with local laws and regulations. No warranty is
> expressed or implied.**

The original openpilot license notice and indemnification terms are retained in
the [license file](LICENSE).
