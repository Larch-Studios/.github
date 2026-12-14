# Contributing to Larch Studios

Thank you for your interest in contributing to **Larch Studios** open-source tools. We build software around three core principles: **Fast. Small. Efficient.**

## How to Contribute

1. **Bug Reports & Feature Requests:** Open an issue in the relevant repository with clear reproduction steps, OS/architecture details, and expected behavior.
2. **Pull Requests:**
   * Fork the repository and create a new branch from `main`.
   * Keep changes focused, minimal, and free of unnecessary external dependencies.
   * Ensure existing tests pass (`go test ./...`) and add tests for new behavior.
   * Submit a PR with a clear description of what changed and why.

## Code Philosophy
* Prefer standard library solutions over heavy third-party packages.
* Keep CLI output clean, deterministic, and script-friendly.
