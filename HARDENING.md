<!-- markdownlint-disable -->

# Hardening Report: PSModule--Install-PowerShell/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **PSModule--Install-PowerShell/v1.2.0** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. scripts/linux/install.sh writes $INSTALL_DIR to $GITHUB_PATH without sanitization. $INSTALL_DIR is constructed from $MAJOR_VERSION, which is extracted from the user-controlled $REQUESTED_VERSION (set from inputs.Version) via `cut -d'.' -f1` with no numeric validation. A crafted version string containing a newline (e.g. "7\nKEY=injected") would cause MAJOR_VERSION to include the injected content, and the unsanitized `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` write would inject arbitrary entries into GITHUB_PATH. The required sanitization (`printf '%s' "$INSTALL_DIR" | tr -d '\n\r'`) is absent.

Locations:

- `scripts/linux/install.sh:166`
- `action.yml:49`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. scripts/macos/install.sh writes $INSTALL_DIR to $GITHUB_PATH without the required sanitization step. $INSTALL_DIR is derived from $REQUESTED_VERSION (set from inputs.Version via env:) through MAJOR_VERSION. Although MAJOR_VERSION is validated to be numeric (^[0-9]+$), the write `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` does not apply the required `printf '%s' ... | tr -d '\n\r'` sanitization before writing to the special environment file.

Locations:

- `scripts/macos/install.sh:80`
- `action.yml:60`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. scripts/windows/install.ps1 writes $installDir to $env:GITHUB_PATH without the required sanitization step. $installDir is derived from $env:REQUESTED_VERSION (set from inputs.Version via env:) through $majorVersion. Although $majorVersion is validated to match ^\d+$, the write `Add-Content -Path $env:GITHUB_PATH -Value $installDir` does not apply the required newline-stripping sanitization before writing to the special environment file.

Locations:

- `scripts/windows/install.ps1:196`
- `action.yml:71`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d678911..3612bde 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,6 @@ author: PSModule
 branding:
   icon: terminal
   color: purple
-
 inputs:
   Version:
     description: |
@@ -35,12 +34,26 @@ inputs:
       Use github.com for GitHub.com or your GHES hostname.
     required: false
     default: github.com
-
-
-
 runs:
   using: composite
   steps:
     - name: Install PowerShell
       if: runner.os == 'Linux'
       shell: bash
@@ -53,7 +66,6 @@ runs:
         GH_ENTERPRISE_TOKEN: ${{ inputs.Token }}
         GH_HOST: ${{ inputs.Host }}
       run: bash ./scripts/linux/install.sh
-
     - name: Install PowerShell
       if: runner.os == 'macOS'
       shell: bash
@@ -66,7 +78,6 @@ runs:
         GH_ENTERPRISE_TOKEN: ${{ inputs.Token }}
         GH_HOST: ${{ inputs.Host }}
       run: bash ./scripts/macos/install.sh
-
     - name: Install PowerShell
       if: runner.os == 'Windows'
       shell: powershell

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/linux/install.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/linux/install.sh b/scripts/linux/install.sh
index b07df88..feb3863 100755
--- a/scripts/linux/install.sh
+++ b/scripts/linux/install.sh
@@ -193,5 +193,6 @@ echo "Installation complete. PowerShell [$REQUESTED_VERSION] is now available."
 # `shell: pwsh` steps resolve to the version we just installed.
 if [[ "$IS_PRERELEASE" == "true" && -d "$INSTALL_DIR" ]]; then
 	echo "Adding install directory to GITHUB_PATH: $INSTALL_DIR"
-	echo "$INSTALL_DIR" >>"$GITHUB_PATH"
+	safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+	echo "$safe_install_dir" >>"$GITHUB_PATH"
 fi

```

Locations:

- `scripts/linux/install.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/macos/install.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/macos/install.sh b/scripts/macos/install.sh
index f1820f2..024b3c2 100755
--- a/scripts/macos/install.sh
+++ b/scripts/macos/install.sh
@@ -103,7 +103,8 @@ if [[ "$REQUESTED_VERSION" == *-* ]]; then
 		INSTALL_DIR="/usr/local/microsoft/powershell/${MAJOR_VERSION}-preview"
 		if [[ -d "$INSTALL_DIR" ]]; then
 			echo "Adding install directory to GITHUB_PATH: $INSTALL_DIR"
-			echo "$INSTALL_DIR" >>"$GITHUB_PATH"
+			safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+			echo "$safe_install_dir" >>"$GITHUB_PATH"
 		fi
 	else
 		echo "Warning: Computed MAJOR_VERSION ('$MAJOR_VERSION') is invalid; skipping GITHUB_PATH update." >&2

```

Locations:

- `scripts/macos/install.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/windows/install.ps1 without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/windows/install.ps1 b/scripts/windows/install.ps1
index d493d21..5c8e315 100644
--- a/scripts/windows/install.ps1
+++ b/scripts/windows/install.ps1
@@ -225,7 +225,8 @@ Write-Host "Installation complete. PowerShell [$($env:REQUESTED_VERSION)] is now
 # install directory (7-preview) is not on the runner's default PATH.
 if (Test-Path $installDir) {
     Write-Host "Adding install directory to GITHUB_PATH: $installDir"
-    Add-Content -Path $env:GITHUB_PATH -Value $installDir
+    $safeInstallDir = $installDir -replace '[\r\n]', ''
+    Add-Content -Path $env:GITHUB_PATH -Value $safeInstallDir
 } else {
     Write-Host "Warning: Expected install directory not found: $installDir"
 }

```

Locations:

- `scripts/windows/install.ps1`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I re-applied the previous harden's newline stripping on all three GITHUB_PATH writes. In scripts/linux/install.sh and scripts/macos/install.sh, $INSTALL_DIR now goes through printf '%s' | tr -d '\n\r' before it is appended. In scripts/windows/install.ps1, $installDir has CR/LF removed with -replace '[\r\n]', '' before Add-Content. I haven't run any of the scripts.

I made no change to action.yml. The diff I was given for it only shows blank lines being removed. Its hunk header says 14 lines were also added, but those lines aren't in the diff, so I couldn't reproduce them. The current action.yml already passes every input to the scripts through env: and has no ${{ }} expressions inside run:, so I found nothing that needs fixing there.

