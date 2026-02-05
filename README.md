# BruceSD Sync Guide

This repo is your private mirror of the SD card. It pulls only what you want from upstreams and keeps secrets out of public remotes.

## Setup (first time)

1. Init repo in this folder: `git init`
2. Add remotes:
   - `git remote add upstream-ir https://github.com/Lucaslhm/Flipper-IRDB.git`
   - `git remote add upstream-subghz https://github.com/Zero-Sploit/FlipperZero-Subghz-DB.git`
   - `git remote add upstream-main https://github.com/BruceDevices/firmware.git`
3. Make an initial snapshot (local only): `git add .` then `git commit -m "Initial private snapshot"`.
4. (Optional) Add a private origin and push: `git remote add origin <your-private-repo-url>` then `git push -u origin main`.
5. Set remotes
   - `upstream-ir: https://github.com/Lucaslhm/Flipper-IRDB.git`
   - `upstream-subghz: https://github.com/Zero-Sploit/FlipperZero-Subghz-DB.git`
   - `upstream-main: https://github.com/BruceDevices/firmware.git (use sd_files paths)`

## Update flow (quick checklist)

1. Fetch all: `git fetch --all --prune`
2. Update portals: `git archive upstream-main/main:sd_files/portals | tar -x -C BruceEvilPortals`
3. Update esp32 navigator: `git archive upstream-main/main sd_files/esp32_serial_navigator.html | tar -x --strip-components=1 -C .`
4. Update NFC: `git archive upstream-main/main:sd_files/nfc | tar -x -C BruceRFID`
5. Update IR (skip extras): `git archive upstream-ir/main | tar -x --exclude=_Converted_ --exclude=.github --exclude=README.md --exclude=LICENSE -C BruceIR` (adjust branch if needed)
6. Merge BruceIR ignore/attributes into root (then delete extras)

   ```powershell
   @(".gitignore",".gitattributes") | ForEach-Object {
      $src="BruceIR/$_"; $dst=$_; $tag="# from upstream-ir ($dst)";
      if (Test-Path $src) {
         $have=Get-Content $dst -ErrorAction SilentlyContinue;
         $missing=Get-Content $src | Where-Object { $_ -and ($_ -notin $have) };
         if ($missing) { Add-Content $dst ""; Add-Content $dst $tag; $missing | Add-Content $dst; Write-Host "Appended $($missing.Count) entries to $dst" } else { Write-Host "No new entries for $dst" };
         Remove-Item $src
      }
   }
   ```

7. Update subghz: `git archive upstream-subghz/main:subghz | tar -x -C BruceSubghz`
8. Review: `git status` then `git diff` if desired.

- Branch names: if upstream uses a different branch than `main`, swap it in the commands.
- Secrets: `.gitignore` should exclude `BruceEvilCreds`, configs, and any sensitive files. Do not push secrets to any public remote.
- `git archive` options must come before the tree-ish (`upstream-ir/main`), otherwise Git treats them as paths.

This appends only missing entries (with a one-time tag) and deletes the BruceIR copies afterward. 8. Commit locally: `git add ...` then `git commit -m "Sync from upstreams"`. 9. (Optional) Push to your private origin: `git push`.

## Notes and gotchas

- Branch names: if upstream uses a different branch than `main`, swap it in the commands.
- Secrets: `.gitignore` should exclude `BruceEvilCreds`, configs, and any sensitive files. Do not push secrets to any public remote.
- Excluding extras for IR is done during `tar` extraction for best compatibility on Windows Git.

## Copy to SD card

After syncing and committing, copy the repo contents to the SD card (excluding unuseful files and folders like `.git`, `.github`, `.gitignore`, `.gitattributes`, `esp32_serial_navigator.html`, `LICENSE`, `README.md`).
