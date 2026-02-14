---
name: stellar-cli
description: Interact with the Stellar blockchain — manage keys, networks, and smart contracts using the Stellar CLI.
user-invocable: true
metadata: {"openclaw":{"emoji":"🌟","homepage":"https://developers.stellar.org/docs/tools/developer-tools/cli","os":["darwin","linux","win32"],"requires":{"bins":["stellar"]},"install":[{"id":"script","kind":"download","url":"https://github.com/stellar/stellar-cli/raw/main/install.sh","label":"Install Stellar CLI (install script — macOS/Linux)","os":["darwin","linux"],"bins":["stellar"]},{"id":"brew","kind":"brew","formula":"stellar-cli","bins":["stellar"],"label":"Install Stellar CLI (Homebrew — macOS/Linux)","os":["darwin","linux"]},{"id":"cargo","kind":"download","url":"https://crates.io/crates/stellar-cli","label":"Install Stellar CLI from source (cargo install --locked stellar-cli@25.1.0)","os":["darwin","linux","win32"],"bins":["stellar"]},{"id":"winget","kind":"download","url":"https://github.com/stellar/stellar-cli/releases/latest","label":"Install Stellar CLI (winget — Windows)","os":["win32"],"bins":["stellar"]}]}}
---

# Stellar CLI Skill

Use the **Stellar CLI** (`stellar`) to interact with the Stellar blockchain directly from the command line.
This skill teaches OpenClaw how to manage identities, configure networks, and work with Soroban smart contracts.

---

## Installation

The Stellar CLI must be installed on your system before this skill can be used.
Below are the supported installation methods by platform.

### macOS / Linux

**Option A — Install script (recommended):**

```bash
curl -fsSL https://github.com/stellar/stellar-cli/raw/main/install.sh | sh
```

**Option B — Homebrew:**

```bash
brew install stellar-cli
```

**Option C — From source (requires Rust/Cargo):**

```bash
cargo install --locked stellar-cli@25.1.0
```

### Windows

**Option A — Windows installer:**

Download the installer from the [latest release](https://github.com/stellar/stellar-cli/releases/latest), run it, and restart your terminal.

**Option B — winget:**

```powershell
winget install --id Stellar.StellarCLI --version 25.1.0
```

**Option C — From source (requires Rust/Cargo):**

```powershell
cargo install --locked stellar-cli@25.1.0
```

### Verify installation

After installing, confirm the CLI is available:

```bash
stellar --version
```

You should see output like `stellar 25.1.0` (or newer).

