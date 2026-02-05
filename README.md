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
3. Update esp32 navigator: `git archive upstream-main/main sd_files/esp32_serial_navigator.html | tar -x -C .`
4. Update NFC: `git archive upstream-main/main:sd_files/nfc | tar -x -C BruceRFID`
5. Update IR (skip extras): `git archive upstream-ir/main --exclude=_Converted/** --exclude=.github/** --exclude=README.md --exclude=LICENSE | tar -x -C BruceIR` (adjust branch if needed)
6. Update subghz: `git archive upstream-subghz/main:subghz | tar -x -C BruceSubghz`
7. Review: `git status` then `git diff` if desired.
8. Commit locally: `git add ...` then `git commit -m "Sync from upstreams"`.
9. (Optional) Push to your private origin: `git push`.

## Compare before replacing (optional)

If you want to review changes before applying:

- Portals: `git archive upstream-main/main:sd_files/portals | tar -x -C tmp-portals` then `git diff --no-index tmp-portals BruceEvilPortals`
- esp32: `git archive upstream-main/main sd_files/esp32_serial_navigator.html | tar -x -C tmp-root` then `git diff --no-index tmp-root/esp32_serial_navigator.html esp32_serial_navigator.html`
- NFC: `git archive upstream-main/main:sd_files/nfc | tar -x -C tmp-nfc` then `git diff --no-index tmp-nfc BruceRFID`
- IR: `git archive upstream-ir/main --exclude=_Converted/** --exclude=.github/** --exclude=README.md --exclude=LICENSE | tar -x -C tmp-ir` then `git diff --no-index tmp-ir BruceIR`
- Subghz: `git archive upstream-subghz/main:subghz | tar -x -C tmp-subghz` then `git diff --no-index tmp-subghz BruceSubghz`

## Notes and gotchas

- Branch names: if upstream uses a different branch than `main`, swap it in the commands.
- Secrets: `.gitignore` should exclude `BruceEvilCreds`, configs, and any sensitive files. Do not push secrets to any public remote.
- Renames/removals: conflicts will surface during `git diff` or after archives overwrite; keep backups if you have heavy local tweaks.
- `git archive` is read-only against upstreams; it will not modify their history.

## Copy to SD card

After syncing and committing, copy the repo contents to the SD card (excluding `.git` and any temp folders). On Windows you can use Explorer or, if you want a CLI mirror, something like:

```
robocopy . <SD_DRIVE>:\ /MIR /XD .git tmp-portals tmp-root tmp-nfc tmp-ir tmp-subghz
```

Replace `<SD_DRIVE>` with the SD card letter; `/MIR` mirrors (including deletions), so be sure you want that.
