# idrive7-speedcam — notes for agents

SpeedCam for the BMW iDrive 7 head unit (MGU), installed through MGU Store as a repo-tree source
(`RomanZubriychuk/idrive7-speedcam`, branch `main`). The repository is public. It goes on from Zakhar Vityk's
`Zakh294/bmw-sugar-apps` (MIT: keep LICENSE and the credit in the READMEs).

- Layout: `apps/speedcam/` code only (subfolders there become data packs, e.g. `packs/`), `docs/speedcam/`,
  `data/speedcam/`, `tools/speedcam/`, `test/speedcam/`, shared `kit/`, `tools/store_build.py`, `test/lib/`.
- Texts for people: README.md / LEGAL.md / CONTRIBUTING.md in English, README.uk.md in Ukrainian;
  docs/speedcam/README.en.md + CHANGELOG.en.md in English, README.md + CHANGELOG.md in Ukrainian. Keep both in step.
- Runtime is Node 8.16.2 on the car: no `?.`, `??`, `catch {}`, object spread, `fs.mkdirSync({recursive})` in app code.
  The Store build runs `tools/store_build.py speedcam` with Python 3.12 on the car, then `kit/tools/build.py`.
- `kit/` is the vendored MGU App Kit (cauliflowermossgrape, MIT); keep it unchanged apart from its font atlases
  `kit/runtime/fonts/{cyrillic,label,bold,light}.json`, extended by `tools/bake_fonts_i18n.py`.
- Texts in 8 languages in `apps/speedcam/lang.js` (the unit test checks every entry); countries and legal modes in
  `tools/speedcam/countries.py`; camera packs built by `tools/speedcam/build_packs.py`.
- `.github/workflows/camera-packs.yml` rebuilds the packs every two weeks and **commits to `main`**: fetch and merge
  `origin/main` before working. Pushing to branch `actions/packs` runs it there (testing the workflow).
- Bump `version` in `apps/speedcam/app.json` for any change that should reach the car, and with it its Store
  `description` + `texts` (8 languages, ≤ 1000 characters; the unit test checks the version is named) and both changelogs.
- Before pushing: `node test/speedcam/unit.js`, `node test/speedcam/e2e_drive.js`, `python3 test/speedcam/*_test.py` (one by
  one) and `python3 kit/tools/build.py --preview-only speedcam`.
- Never commit SSH keys, tokens, VIN-specific backups (FA, SVT, coding, E-Sys files), photos with a VIN, a plate or the
  owner's home position.
