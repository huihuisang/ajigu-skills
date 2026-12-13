# Ajigu Skills Agent Guide

## Project Scope

This repository owns the reusable skills, plugin manifests, and [project guide template](templates/README.md).

## Required Constraints

- Keep credentials, machine-specific configuration, and private project inventories out of this public repository.
- Keep Codex and Claude plugin manifests aligned when changing bundled skills. Follow the versioning instructions before a bundle release.

## Verification

- Run `python3 scripts/validate_plugins.py` for plugin metadata changes. Use the existing skill-specific tests for changes to a skill or tool.

## Read for This Task

- Installation and distribution changes → [README](README.md).
- Template or agent routing changes → [template guide](templates/README.md) and [design record](docs-ai/004-agent-harness/000-plan.md).

## Git 分支与推送 / Git branches and pushes

- 日常开发默认在 `dev`；开始前核对当前分支及远端状态。用 Jujutsu 时，使用 `dev` 书签及该项目既有的 JJ 同步流程。
- 日常改动通过项目要求的检查后，仅提交本任务范围内的文件，默认推送到项目自有远端的 `dev`，无需逐次确认；不推其他人的改动、不强推。
- `main`（尚用 `master` 的项目则为 `master`）是正式发布分支。到正式打包或发布时，才由用户决定是否将对应版本合入并推送；打包请求本身不等于推送、部署或发布授权。保留现有 CI、签名、发布和上游边界。
