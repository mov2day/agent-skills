# Robot Framework — Integration For full device catalog, capabilities, and LT:Options reference, see [shared/automation-reference.md](../../shared/automation-reference.md). Use SeleniumLibrary with a remote URL pointing to the Hub. See **§7 — Integration** in `reference/playbook.md` for the full `Open Browser` keyword and capability setup. ## Remote URL ```
https://${LT_USERNAME}:${LT_ACCESS_KEY}@hub.remote-grid.com/wd/hub
``` Run with: ```bash
export LT_USERNAME=your_username
export LT_ACCESS_KEY=your_access_key
robot --variable REMOTE_URL:https://%{LT_USERNAME}:%{LT_ACCESS_KEY}@hub.remote-grid.com/wd/hub tests/
``` For capability options (tunnel, platforms, status reporting), see [shared/automation-reference.md](../../shared/automation-reference.md).
