---
name: disk-cleanup
description: >-
  Analyze macOS disk usage, identify the largest space consumers (Rust target/,
  Docker/OrbStack, old Rust toolchains, caches, and Mole), and safely reclaim
  disk space. Use for /disk-cleanup, "dọn ổ đĩa", "kiểm tra dung lượng",
  "disk full", "free up disk space", `mo clean`, or `mo optimize`.
---

# Disk Cleanup & Optimization

Audit macOS storage usage, surface actionable cleanup candidates, and safely reclaim space — including Mole (`mo clean`, `mo optimize`) maintenance. Respond in the user's language.

## Modes

- **Default / `audit`**: Run Phase 1 (read-only scan + `mo` dry-run) and Phase 2 (report + numbered cleanup plan). Stop and ask for confirmation before deleting anything.
- **`mo`**: Preview `mo clean --dry-run` and `mo optimize --dry-run`, run `mo clean` and `mo optimize`, then report before/after disk usage (Phase 4).
- **`clean` (or explicit targets/numbers)**: Run Phase 1–2 if not already audited in this conversation, execute only the user-approved items (Phase 3), then verify and report before/after (Phase 4).

## Safety Rules

1. **Audit first, delete on confirmation**: Never delete files, prune Docker, or uninstall toolchains without explicit user approval of the selected items (except when the user explicitly invokes `/disk-cleanup mo` to run Mole's safe cleanup/optimize pass).
2. **Unsandboxed access**: Scanning and cleaning paths outside the current workspace (e.g., `~`, `/Applications`, `/Library`, `/private/var`, `docker`, `rustup`, `mo`) requires unsandboxed terminal execution.
3. **Preserve active toolchains**: Before removing any Rust toolchain, check `rustup toolchain list` and any `rust-toolchain` / `rust-toolchain.toml` in active repos. Always keep `stable`, rolling `nightly`, `system`, and any active/pinned toolchain unless explicitly told otherwise.
4. **Never touch user data or VMs unprompted**: Never delete OrbStack VMs (`orb delete ...`), git repositories, or personal folders (`~/Desktop`, `~/Documents`, `~/Downloads`, `~/Pictures`, `~/Movies`, `~/Music`) without explicit user confirmation.
5. **Verify paths before removal**: Confirm target directories (e.g., `target/`, cache directories) are real directories and not unexpected symlinks before running `cargo clean` or `rm -rf`.

## Phase 1 — Fast Parallel Audit (Read-Only)

Run targeted checks in parallel (never run a single slow recursive `du` over all of `$HOME`):

1. **APFS volumes & snapshots**:
   ```bash
   df -h / /System/Volumes/Data
   diskutil apfs list
   tmutil listlocalsnapshots /
   ```
2. **System & Homebrew directories**:
   ```bash
   du -x -d 1 -h /Applications /Library /opt /usr/local /private/var 2>/dev/null | sort -hr | head -n 30
   ```
3. **Home breakdown (run as separate parallel checks)**:
   - Workspaces (then drill into top repos for `target/`, `node_modules/`, build dirs):
     ```bash
     du -x -d 2 -h ~/Workspaces 2>/dev/null | sort -hr | head -n 35
     ```
   - Visible home folders:
     ```bash
     du -xsh ~/Applications ~/Desktop ~/Documents ~/Downloads ~/Movies ~/Music ~/Parallels ~/Pictures ~/go 2>/dev/null | sort -hr
     ```
   - Hidden dotfiles (`.rustup`, `.cargo`, `.local`, `.cache`, `.m2`, `.bun`, `.npm`, AI agent caches):
     ```bash
     du -xsh ~/.[!.]* 2>/dev/null | sort -hr | head -n 35
     du -x -d 1 -h ~/.local/share ~/.rustup/toolchains ~/.cargo ~/.cache 2>/dev/null | sort -hr | head -n 30
     ```
   - User Library:
     ```bash
     du -x -d 1 -h ~/Library 2>/dev/null | sort -hr | head -n 25
     du -x -d 1 -h ~/Library/Application\ Support ~/Library/Caches ~/Library/Parallels ~/Library/Developer 2>/dev/null | sort -hr | head -n 30
     ```
4. **Containers & toolchains (if installed)**:
   ```bash
   docker system df 2>/dev/null || true
   docker volume ls 2>/dev/null || true
   orb list 2>/dev/null || true
   rustup toolchain list 2>/dev/null || true
   ```
5. **Mole preview (if `mo` is installed; pass `</dev/null` for non-interactive runs)**:
   ```bash
   mo clean --dry-run </dev/null 2>&1 || true
   mo optimize --dry-run </dev/null 2>&1 || true
   ```
6. **TCC-protected paths**: If `du` reports `Operation not permitted` on `~/.Trash` or `~/Library/Group Containers/*` (including OrbStack's container storage), state clearly what could not be read and remind the user to check Finder Trash and **System Settings → General → Storage**.

## Phase 2 — Report & Numbered Cleanup Plan

1. Show APFS container (`disk3`) used/free capacity, `Data` volume size, and whether Time Machine local snapshots exist.
2. Group top consumers by category (`Workspaces` build artifacts, Docker/OrbStack, toolchains & dotfiles, `~/Library` caches/downloads, System/Apps, TCC-protected gap).
3. Present a numbered list of safe, reversible cleanup options with estimated recoverable space:
   - **1. Build artifacts**: `cargo clean --manifest-path <repo>/Cargo.toml` (or targeted `node_modules/` / build dirs).
   - **2. Docker unused data**: `docker system prune -a -f --volumes` and `docker builder prune -a -f` (note OrbStack VMs separately as kept unless requested).
   - **3. Old Rust toolchains**: `rustup toolchain uninstall <old-toolchains>` (keeping `stable`, rolling `nightly`, and active repo toolchains).
   - **4. Regenerable caches**: `uv cache clean`, `brew cleanup --prune=all`, `~/Library/Caches/ms-playwright`, stale installers like `~/Library/Parallels/Downloads/*` (only when unused).
   - **5. Mole maintenance**: `mo clean` (caches/logs/leftovers) and `mo optimize` (refresh Finder/QuickLook/DNS/app state caches).

## Phase 3 — Execute Approved Actions

Execute only the items approved by the user:

- **Rust `target/`**: Verify each path is not an unexpected symlink and has `Cargo.toml`, then run `cargo clean --manifest-path "<repo>/Cargo.toml"` with a generous timeout (`NotificationTimeoutSeconds: 120`+) for multi-GB `target/` directories. Fall back to `rm -rf "<repo>/target"` only if there is no root `Cargo.toml` or `cargo clean` fails.
- **Docker**: Run `docker system prune -a -f --volumes && docker builder prune -a -f`. Do not delete OrbStack VMs unless explicitly asked.
- **Rust toolchains**: Uninstall only the approved non-active toolchains via `rustup toolchain uninstall ...`.
- **Caches**: Run approved commands (`uv cache clean`, `brew cleanup --prune=all`, `rm -rf` on verified cache subdirectories).
- **Mole**:
  ```bash
  mo clean </dev/null
  mo optimize </dev/null
  ```
  Note if `mo clean` skipped system-level caches or Trash because of missing `sudo -v` or Full Disk Access, and note if `mo optimize` asks to close Safari/browsers before database optimization.

## Phase 4 — Verify & Report Before/After

After cleanup finishes, verify actual state:

```bash
df -h / /System/Volumes/Data
diskutil apfs list
docker system df 2>/dev/null || true
rustup toolchain list 2>/dev/null || true
```

Report:
- Exact **Before vs After** on the APFS container (`disk3`), `Data` volume, and `df -h` available space, plus total reclaimed space.
- Per-item results (files/GB freed, toolchains removed, Mole summary).
- Anything intentionally preserved (e.g., OrbStack VMs, active Rust toolchains) and any skipped items requiring user action (Trash/TCC, `sudo -v`, open Safari).
