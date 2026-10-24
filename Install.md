# Install

| Where | Command |
|---|---|
| **macOS, Linux (Homebrew)** | `brew install roystondwork-dev/tap/portcheck` |
| **One command, macOS or Linux** | `curl -fsSL https://roystondwork-dev.github.io/portcheck/install.sh \| sh` |
| **One command, Windows (PowerShell)** | `irm https://roystondwork-dev.github.io/portcheck/install.ps1 \| iex` |
| **Windows (Scoop)** | `scoop bucket add portcheck https://github.com/roystondwork-dev/scoop-bucket` then `scoop install portcheck` |
| **npm (any OS)** | `npx portcheck-cli 3000`, or `npm install -g portcheck-cli` |
| **PyPI (any OS)** | `pipx install portcheck-tool` |
| **Go** | `go install github.com/roystondwork-dev/portcheck/cmd/portcheck@latest` |
| **.deb, .rpm, .apk, archives** | [Latest release](https://github.com/roystondwork-dev/portcheck/releases/latest) |

The one-command installers verify the release's checksums before installing, and also connect the browser extension. Every release is signed (cosign) and ships SBOMs and SLSA provenance.

Details: [Install guide](https://roystondwork-dev.github.io/portcheck/install/) · [Verifying downloads](https://roystondwork-dev.github.io/portcheck/install/#verifying-downloads)
