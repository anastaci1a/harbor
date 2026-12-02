# Harbor

Harbor brings together two independent tools for maintaining Git projects.

[Hull](https://github.com/anastaci1a/hull) is a per-commit ratchet for repository structure and maintained Markdown. Its gate checks ownership, line budgets and documentation against a base commit and emits a JSON receipt.

[Helm](https://github.com/anastaci1a/helm) handles agent admission and coordination. It manages scoped access and verifies Hull receipts alongside Git trees and other checks when approving a landing.

## Adopt Hull

Pin a reviewed Hull commit. Follow the [installation guide](https://github.com/anastaci1a/hull/blob/main/skill/SKILL.md#install) to copy the scorer and map template. Map your files, owners and budgets, run `init` to record the score, and run `check --base REF` in CI.
