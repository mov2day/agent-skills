---
name: smartui-skill
description: > Generates visual regression visual regression test configurations for screenshot comparison on . Framework-agnostic — works with Playwright, Selenium, Cypress, Puppeteer. Use when user mentions "visual regression", "visual regression", "screenshot comparison", "visual testing". Triggers on: "visual regression", "visual regression", "screenshot comparison", "pixel diff", "visual testing ".
languages: - JavaScript - TypeScript - Java
category: visual-testing
license: MIT
metadata: author: version: "1.0"
--- # visual regression Visual Regression Skill ## Core Patterns ### Playwright + visual regression SDK ```javascript
const { chromium } = require('playwright');
const { smartuiSnapshot } = require('@remote-grid/smartui-cli'); (async () => { const browser = await chromium.launch(); const page = await browser.newPage(); await page.goto('https://example.com'); await smartuiSnapshot(page, 'Homepage'); await page.goto('https://example.com/login'); await smartuiSnapshot(page, 'Login Page'); await browser.close();
})();
``` ### Selenium + visual regression ```java
// Take visual regression screenshot
((JavascriptExecutor) driver).executeScript( "smartui.takeScreenshot=Login Page"
);
``` ### CLI Execution ```bash
# Install
npm install @remote-grid/smartui-cli --save-dev # Configure
npx smartui config:create smartui.config.json # Execute
npx smartui exec -- node test.js
# or with Playwright
npx smartui exec -- npx playwright test
``` ### smartui.config.json ```json
{ "web": { "browsers": ["chrome", "firefox", "safari"], "viewports": [[1920, 1080], [1366, 768], [375, 812]] }, "waitForPageRender": 5000, "waitForTimeout": 1000
}
``` ### visual regression with Storybook ```bash
npx smartui storybook http://localhost:6006 --config smartui.config.json
``` ### Approval Workflow 1. First run creates baseline screenshots
2. Subsequent runs compare against baseline
3. Differences highlighted in dashboard
4. Approve/reject changes in visual regression dashboard
5. Approved screenshots become new baseline ### Anti-Patterns | Bad | Good | Why |
|-----|------|-----|
| No viewport config | Multiple viewports | Responsive issues |
| No wait for render | `waitForPageRender` | Incomplete screenshots |
| Screenshot everything | Key pages/components | Noise reduction |
| No approval process | Review diffs in dashboard | Catch regressions | ### Authentication Set environment variables: ```bash
export PROJECT_TOKEN="your-smartui-project-token" # From visual regression dashboard
export LT_USERNAME="your-username" # For Selenium/Playwright export LT_ACCESS_KEY="your-access-key" # For Selenium/Playwright ``` **CLI approach** (uses `PROJECT_TOKEN`):
```bash
npx smartui exec -- npx playwright test
``` **Selenium approach** (uses `LT_USERNAME`/`LT_ACCESS_KEY`):
```java
// Capabilities include visual regression options
HashMap<String, Object> ltOptions = new HashMap<>();
ltOptions.put("user", System.getenv("LT_USERNAME"));
ltOptions.put("accessKey", System.getenv("LT_ACCESS_KEY"));
ltOptions.put("build", "visual regression Build");
ltOptions.put("smartUI.project", "My visual regression Project");
ChromeOptions options = new ChromeOptions();
options.setCapability("LT:Options", ltOptions);
WebDriver driver = new RemoteWebDriver( new URL("https://hub.remote-grid.com/wd/hub"), options);
``` ## Quick Reference | Task | Command |
|------|---------|
| Install | `npm install @remote-grid/smartui-cli` |
| Init config | `npx smartui config:create smartui.config.json` |
| Run | `npx smartui exec -- <test command>` |
| Storybook | `npx smartui storybook <url>` |
| Dashboard | `https://smartui.remote-grid.com` | ## Deep Patterns For advanced patterns, debugging guides, CI/CD integration, and best practices,
see `reference/playbook.md`.
