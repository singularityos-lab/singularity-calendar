# Singularity Calendar

> [!IMPORTANT]
> Report bugs and request features in the
> [Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

Calendar app for the Singularity Desktop.

## Requirements

- [Meson](https://mesonbuild.com/) >= 0.59
- The Foundation compiler (`foundationc`)
- [libsinty](https://github.com/singularityos-lab/libsinty) and [sit](https://github.com/singularityos-lab/sit), next to this repository in `libsinty-own`

## Build & Install

```sh
meson setup build
meson compile -C build
meson install -C build
```

`-Dfoundation_binary=PATH` installs a program that was built before.
`-Dlegacy_vala=true` builds the former Vala implementation in `legacy/`.

## License

GPL-3.0-only, see [LICENSE](LICENSE).

## Use of Generative AI

Maintainers may use generative AI tools as assistants while working on singularity-calendar. Non-trivial assisted commits disclose the tool, model, and scope of the work.

AI tools may assist with code comments, documentation, repetitive code, and issue triage. Maintainers make project decisions and review every assisted change before it is merged.

Use these trailers for non-trivial assisted commits:

```plain
Assisted-by: <tool>:<model-version>
AI-Scope: <what the tool generated and the prompt or a short prompt summary>
```

Single-line completions, renames, and formatting changes do not need trailers.

Coding agents must also follow [AGENTS.md](AGENTS.md) before changing files,
creating commits, or opening pull requests.
