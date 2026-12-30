MarmiteZ v1.0.1

## What's new

- Saved Premium licenses now load immediately on startup without waiting for the server list to finish refreshing, while online verification runs quietly in the background.
- Temporary Tipleo errors (rate limits, 5xx errors, timeouts, or unexpected responses) no longer overwrite a valid cached license or drop you back to Free mode.
- Serialized license reads and writes in the backend so a background check cannot overwrite a newer activation or deactivation, and added redacted diagnostic logging (%TEMP%\marmitez-license.log).

## Downloads

- **MarmiteZ_1.0.1_x64_en-US.msi**: Windows MSI installer (.msi), 4.2 MB
- **MarmiteZ_1.0.1_x64-setup.exe**: Windows installer (.exe), 3.1 MB

## Links

- Product page: https://www.metamarmite.com/marmitez/
- Changelog for this version: https://www.metamarmite.com/marmitez-1-0-1/

## Note

These installers are unsigned, so Windows SmartScreen may show a warning on first run.
