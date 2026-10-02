<!-- markdownlint-disable -->

# Hardening Report: PSModule--Install-PowerShell/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **PSModule--Install-PowerShell/v1.2.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

scripts/linux/install.sh writes $INSTALL_DIR to $GITHUB_PATH without sanitization. $INSTALL_DIR is constructed from $MAJOR_VERSION, which is extracted from the user-controlled $REQUESTED_VERSION (set from inputs.Version) via `cut -d'.' -f1` with no numeric validation. A crafted version string containing a newline (e.g. "7\nKEY=injected") would cause MAJOR_VERSION to include the injected content, and the unsanitized `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` write would inject arbitrary entries into GITHUB_PATH. The required sanitization (`printf '%s' "$INSTALL_DIR" | tr -d '\n\r'`) is absent.

Locations:

- `scripts/linux/install.sh:166`
- `action.yml:49`

### github-env-injection (severity: high)

scripts/macos/install.sh writes $INSTALL_DIR to $GITHUB_PATH without the required sanitization step. $INSTALL_DIR is derived from $REQUESTED_VERSION (set from inputs.Version via env:) through MAJOR_VERSION. Although MAJOR_VERSION is validated to be numeric (^[0-9]+$), the write `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` does not apply the required `printf '%s' ... | tr -d '\n\r'` sanitization before writing to the special environment file.

Locations:

- `scripts/macos/install.sh:80`
- `action.yml:60`

### github-env-injection (severity: high)

scripts/windows/install.ps1 writes $installDir to $env:GITHUB_PATH without the required sanitization step. $installDir is derived from $env:REQUESTED_VERSION (set from inputs.Version via env:) through $majorVersion. Although $majorVersion is validated to match ^\d+$, the write `Add-Content -Path $env:GITHUB_PATH -Value $installDir` does not apply the required newline-stripping sanitization before writing to the special environment file.

Locations:

- `scripts/windows/install.ps1:196`
- `action.yml:71`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

Fixed all three github-env-injection findings:
1. scripts/linux/install.sh (line 166): Added `safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')` before writing to $GITHUB_PATH. Note: MAJOR_VERSION in this script has no numeric validation, making the injection risk real.
2. scripts/macos/install.sh (line 80): Added the same `printf '%s' ... | tr -d '\n\r'` sanitization before writing to $GITHUB_PATH. MAJOR_VERSION is validated as numeric here, but sanitization is still required per policy.
3. scripts/windows/install.ps1 (line 196): Added `$safeInstallDir = $installDir -replace '[\r\n]', ''` before the `Add-Content` write to $env:GITHUB_PATH. $majorVersion is validated as numeric here too, but sanitization is still required.

