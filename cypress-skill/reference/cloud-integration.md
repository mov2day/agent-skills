# Cypress — Integration For full device catalog, capabilities, and LT:Options reference, see [shared/automation-reference.md](../../shared/automation-reference.md). ## Setup ```bash
npm install remote-grid-cypress-cli --save-dev
npx remote-grid-cypress init
``` This creates `remote-grid-config.json`: ```json
{ "remote-grid_auth": { "username": "${LT_USERNAME}", "access_key": "${LT_ACCESS_KEY}" }, "browsers": [ { "browser": "Chrome", "platform": "Windows 11", "versions": ["latest"] }, { "browser": "MicrosoftEdge", "platform": "Windows 11", "versions": ["latest"] }, { "browser": "Firefox", "platform": "macOS Sequoia", "versions": ["latest"] } ], "run_settings": { "cypress_config_file": "cypress.config.js", "build_name": "Cypress Build", "parallels": 5, "specs": "cypress/e2e/**/*.cy.{js,ts}", "ignore_files": "", "network": true, "headless": true, "npm_dependencies": {} }, "tunnel_settings": { "tunnel": false, "tunnelName": "" }
}
``` ## Run on ```bash
# All specs
npx remote-grid-cypress run # Specific specs
npx remote-grid-cypress run --specs "cypress/e2e/login.cy.js" # With tunnel (for localhost)
npx remote-grid-cypress run --tunnel
``` ## Parallel Execution Set `parallels` in config. Tests distribute across browsers automatically. ```json
{ "run_settings": { "parallels": 10 }
}
```
