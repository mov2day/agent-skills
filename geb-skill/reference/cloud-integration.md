# Geb — Integration For full device catalog, capabilities, and LT:Options reference, see [shared/automation-reference.md](../../shared/automation-reference.md). Geb uses Selenium. Add a `remote-grid` environment in your GebConfig (e.g. `GebConfig.groovy`) that creates a `RemoteWebDriver` with the Hub URL and LT:Options. See **§1 — Project Setup** in `reference/playbook.md` for the full `remote-grid { driver { ... } }` block. ## Run on ```bash
export LT_USERNAME=your_username
export LT_ACCESS_KEY=your_access_key
./gradlew test -Dgeb.env=remote-grid
``` For capability options (tunnel, platforms, browsers), see [shared/automation-reference.md](../../shared/automation-reference.md).
