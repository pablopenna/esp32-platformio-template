# ESP32 Template

Starter project for ESP32 development with [PlatformIO](https://platformio.org/) and VS Code.

## Requirements

- [VS Code](https://code.visualstudio.com/)
- [PlatformIO IDE extension](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)
- [mise](https://mise.jdx.dev/) for the Python toolchain

## Setup

### 1. Install mise

If mise is not installed yet:

```bash
curl https://mise.run | sh
```

See the [mise installation docs](https://mise.jdx.dev/getting-started.html).

### 2. Install the project toolchain

From the repository root:

```bash
mise install
```

This reads `mise.toml` and installs Python 3.12. `mise` uses a self-contained
`python-build-standalone` build that bundles `ensurepip`/`pip`, which
PlatformIO needs in order to create its virtual environment
(`~/.platformio/penv`). This avoids depending on the distro's `python3-venv`
package.

> If mise asks you to trust the repository config, run `mise trust` and retry.

### 3. Point PlatformIO at the interpreter

Run this **from the repository root** so the local `mise.toml` is used:

```bash
echo "$(mise where python)/bin/python3"
```

Then, in VS Code:

1. Open this folder.
1. Click on the PlatformIO button on the toolbar on the left.
1. When PlatformIO reports **"Can not find working Python 3.6+ Interpreter"**,
   choose **I have Python**.
1. Paste the full path printed by the command above.
1. Reload the VS Code window: Command Palette → **Developer: Reload Window**.

PlatformIO will create `~/.platformio/penv` from that interpreter and install PlatformIO Core on first run.

> **Do not** use `~`, `$HOME`, or a relative path in
> `platformio-ide.customPATH`. The extension passes that setting through
> verbatim and only expands `%VAR%` on Windows, so those forms do not resolve
> on Linux/macOS. Use the absolute interpreter path above instead.

## Build and upload

Once PlatformIO Core is installed, use the PlatformIO toolbar or the VS Code
Command Palette (`PlatformIO: Build`, `PlatformIO: Upload`, etc.).

## Toolchain

The Python version is pinned in [`mise.toml`](mise.toml). Update it there, then run `mise install` again.
