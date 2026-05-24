# TestCafe — Integration For full device catalog, capabilities, and LT:Options reference, see [shared/automation-reference.md](../../shared/automation-reference.md). ## Setup TestCafe uses the `remote-grid` browser alias. Set credentials and run: ```bash
export LT_USERNAME=your_username
export LT_ACCESS_KEY=your_access_key
npx testcafe "remote-grid:Chrome@latest:Windows 11" tests/
``` ## Multiple Browsers ```bash
npx testcafe "remote-grid:Chrome@latest:Windows 11,remote-grid:Firefox@latest:macOS Sequoia" tests/
``` ## In Code (Programmatic) When using TestCafe's programmatic API, pass the same browser string. For tunnel (localhost), use TestCafe's `--tunnel` or configure via tunnel settings in the dashboard. For capability options (tunnel, geoLocation, resolution, video), see [shared/automation-reference.md](../../shared/automation-reference.md).
