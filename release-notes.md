MarmiteZ v0.1.10 (Alpha)

## What's new

- Fixed Windows **Install update silently** so it no longer closes MarmiteZ without installing:
  - Replaced the mutually exclusive `CREATE_NO_WINDOW | DETACHED_PROCESS` spawn flags with `CREATE_NO_WINDOW | CREATE_NEW_PROCESS_GROUP` and `-NonInteractive`.
  - Properly quoted the MSI installer path for `msiexec.exe`, fixing temp paths that contain spaces, and added verbose MSI logging.
  - Matched the installer type to the current installation mode: the NSIS `.exe` with `/S` for per-user Local AppData installs, and the elevated `.msi` for per-machine Program Files installs.
  - Delayed `app.exit(0)` by about 300 ms so the updater initializes cleanly, waits for handles to settle, and always relaunches MarmiteZ afterwards.

## Downloads

- **MarmiteZ_0.1.10_x64_en-US.msi**: Windows MSI installer (.msi), 3.9 MB
- **MarmiteZ_0.1.10_x64-setup.exe**: Windows installer (.exe), 2.9 MB

## Links

- Product page: https://www.metamarmite.com/marmitez/
- Changelog for this version: https://www.metamarmite.com/marmitez-0-1-10/

## Note

Early alpha builds are unsigned, so Windows SmartScreen may show a warning on first run.
