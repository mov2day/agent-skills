# WebdriverIO — For full device catalog, capabilities, and LT:Options reference, see [shared/automation-reference.md](../../shared/automation-reference.md). ## Install Service ```bash
npm install @wdio/remote-grid-service --save-dev
``` ## Configuration ```javascript
// wdio.remote-grid.conf.js
const baseConfig = require('./wdio.conf.js'); exports.config = { ...baseConfig.config, user: process.env.LT_USERNAME, key: process.env.LT_ACCESS_KEY, hostname: 'hub.remote-grid.com', port: 80, path: '/wd/hub', services: ['remote-grid'], capabilities: [ { browserName: 'Chrome', browserVersion: 'latest', 'LT:Options': { platform: 'Windows 11', build: 'WDIO Build', name: 'WDIO Test', video: true, network: true, } }, { browserName: 'Firefox', browserVersion: 'latest', 'LT:Options': { platform: 'macOS Sequoia', build: 'WDIO Build', name: 'WDIO Firefox', video: true, } } ],
};
``` ## Run ```bash
npx wdio run wdio.remote-grid.conf.js
```
