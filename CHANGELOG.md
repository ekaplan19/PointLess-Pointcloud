# Release notes

[Türkçe](CHANGELOG.tr.md)

## 1.1.0 (November 2026)

[Download](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe) | SHA-256 `967266f5f05cd1eb4591dce9e07855cd9161aca659011af3cf65b47d57e9b419`

### New and changed

- AI models are no longer installed on your computer; the model comes from the server for each run.
- The new general model G262 is the default; G261 can still be selected.
- AI Classification has three speeds: Very fast (default), Fast and Best result.
- The model step runs about twice as fast without changing results.
- The Tree, Vehicle and Noise tasks need no license.
- GIS mode no longer needs a license; the license covers only the general AI model.
- Every AI run is counted. For the general model the full file paths are kept for 2 years; the Tree, Vehicle and Noise tasks send no file paths.
- Caches are written to a `PointLess_cache` folder next to the opened file. You can set a fixed folder in Settings.
- Menu names in the Turkish interface were updated; the English names (Processing, Mouse mode) stay the same.
- Tool windows show the basic settings; the rest open with More options.
- The top bar has a new order. Recent files also show their folder.
- Point clouds and OBJ models open faster.
- Registration verifies your e-mail address with a 6-digit code and shows the Terms of Use and the Privacy Notice.
- Users upgrading from 1.0.0 accept the Terms of Use and verify their e-mail address once at first start.
- The phone field was removed from registration and the license application.
- A new License button at the right of the top bar shows the days left; without a license it reads "Request license". The License window also takes extension requests, and a warning appears at startup 7 days before the end date.
- OpenStreetMap data is shown with attribution, and fair-use limits are respected.
- Coordinate system: when the file has none, any EPSG coordinate system in the world can be searched and chosen.

### Fixed

- Classification tools in the installed version
- Adding orthophotos, vector basemaps and OBJ models from the menu
- Block manager
- Saving edits while the disk is busy
- Opening several files when one of them cannot be read
