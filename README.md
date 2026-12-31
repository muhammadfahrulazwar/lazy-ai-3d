# Lazy AI 3D

**Lazy AI 3D** is a Codex skill that searches the web for free assets before creating them from scratch. When an asset fits the project and its license allows the intended use, the skill uses it and records the source, license, and required attribution in `licensi.md`.

## Install in Codex

1. Clone or download this repository.
2. Copy the [lazy-ai-3d](lazy-ai-3d/) folder to your Codex skills directory. On Windows, the default is `%USERPROFILE%/.codex/skills/`. If you set `CODEX_HOME`, use its `skills` subdirectory.
3. Start a new Codex chat and invoke `$lazy-ai-3d`.

## Example prompt

> Use $lazy-ai-3d to find three free 3D building models licensed for commercial use. Download them into this project and record their licenses.
