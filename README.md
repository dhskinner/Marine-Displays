# 7" display test installer

Served at https://dhskinner.github.io/Marine-Displays/ by GitHub Pages from this `gh-pages` branch.
The firmware is built from the `seven_inch_web_installer` branch, which is `seven_inch_display` (PR #58) plus
one commit that points the display's "Check for updates" here.

## Publishing a new build

1. Merge `seven_inch_display` into `seven_inch_web_installer` and commit everything.
2. Choose the next version, e.g. `v1.1.2-beta.3`. Build with the environment variables
   `GITHUB_REF_TYPE=tag` and `GITHUB_REF_NAME=v1.1.2-beta.3`, so the display reports that version.
   Don't push it as a tag: `v*` tags start the main project's release workflow.
3. From the repo root, run `tools/merge_firmware.py`, writing `marine-display-seven-inch-nmea.bin`
   into this branch's `beta/` folder.
4. Run `tools/split_installer_image.py` on that file and `beta/manifest-seven-inch-nmea.json`.
5. Set `version` in that manifest to the same version. Copy it to `beta/manifest-first-install.json`
   without the `new_install_prompt_erase` line, which makes that button always erase the board.
6. Commit and push this branch.
