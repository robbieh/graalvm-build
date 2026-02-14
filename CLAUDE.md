# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Reusable GitHub Actions workflow for building GraalVM native-image binaries across multiple platforms: linux/amd64, linux/aarch64, macos/aarch64, and windows/amd64.

## Files

- `.github/workflows/native-image.yml` - Reusable workflow (`workflow_call`). Other repos reference this with `uses: robbieh/graalvm-build/.github/workflows/native-image.yml@main`. Inputs: `build-command`, `artifact-path`, `artifact-name-prefix`, `java-version`, `targets`.
- `example-caller-workflow.yml` - Template showing how a project repo calls the reusable workflow, including optional GitHub Release creation on tags.

## How Projects Use This

Add a workflow file to a project repo:

```yaml
jobs:
  native-image:
    uses: robbieh/graalvm-build/.github/workflows/native-image.yml@main
    with:
      build-command: 'native-image -jar app.jar app --no-fallback -march=compatibility'
      artifact-path: 'app*'
      artifact-name-prefix: 'my-app'
```

The reusable workflow runs on GitHub-hosted runners for each target platform. No cross-compilation — each runner builds natively for its own OS/arch.

## Build Conventions

- Use `-march=compatibility` for portable binaries across CPU generations
- Use `--no-fallback` to ensure a true native binary (no JVM fallback)
- Use `-H:+UnlockExperimentalVMOptions` if using `-H:Name` or `-H:ReflectionConfigurationFiles`
- The `targets` input accepts a JSON array to build a subset, e.g. `'["linux-amd64","macos-aarch64"]'`
