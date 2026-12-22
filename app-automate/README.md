# App Automate skills

Each skill takes a coding agent from one pasted prompt to a build on the BrowserStack App Automate dashboard: BrowserStack's sample app build, or your own app and tests with no changes to your test logic. The agent checks your credentials, shows a plan (with every file change as a diff), waits for your OK, runs the build and returns the dashboard link with each device's result.

| Framework | Language | Platforms | Sample repo | Skill |
| --- | --- | --- | --- | --- |
| Appium | Python | Android, iOS | [`python-appium-app-browserstack@master`](https://github.com/browserstack/python-appium-app-browserstack) | [`appium-python`](appium-python/SKILL.md) |
| Appium | Java (TestNG) | Android, iOS | [`testng-appium-app-browserstack@master`](https://github.com/browserstack/testng-appium-app-browserstack) | [`appium-java`](appium-java/SKILL.md) |
| Appium | JavaScript (WebdriverIO) | Android, iOS | [`webdriverio-appium-app-browserstack@sdk`](https://github.com/browserstack/webdriverio-appium-app-browserstack/tree/sdk) | [`appium-javascript`](appium-javascript/SKILL.md) |
| Espresso | Java, Kotlin | Android | Sample Calculator APK and test APK | [`espresso`](espresso/SKILL.md) |
| XCUITest | Swift, Objective-C | iOS | Sample iOS app and XCUITest runner | [`xcuitest`](xcuitest/SKILL.md) |
| Maestro | YAML flows | Android, iOS | Sample apps, with a sample flow the skill writes | [`maestro`](maestro/SKILL.md) |

The Espresso, XCUITest and Maestro skills need no SDK: they upload the app and the test suite and start the build through the REST API.

Builds started by these skills are named `bsk-app-automate-…`, so you can find them on the dashboard. A cloud run uploads your app to BrowserStack and records a session video, screenshots and device logs (and network logs, which the agent offers to turn off for sensitive apps).

## Prompts

Set `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY` as environment variables first; never paste the key into a prompt.

**Appium Python**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/appium-python/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-appium-python/SKILL.md, then follow that skill to run the Appium Python sample build on BrowserStack App Automate.
```

**Appium Java**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/appium-java/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-appium-java/SKILL.md, then follow that skill to run the Appium Java sample build on BrowserStack App Automate.
```

**Appium JavaScript (WebdriverIO)**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/appium-javascript/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-appium-javascript/SKILL.md, then follow that skill to run the Appium JavaScript sample build on BrowserStack App Automate.
```

**Espresso**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/espresso/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-espresso/SKILL.md, then follow that skill to run the Espresso sample build on BrowserStack App Automate.
```

**XCUITest**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/xcuitest/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-xcuitest/SKILL.md, then follow that skill to run the XCUITest sample build on BrowserStack App Automate.
```

**Maestro**
```
Download https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/maestro/SKILL.md and save it permanently in this project's skills folder as browserstack-app-automate-maestro/SKILL.md, then follow that skill to run the Maestro sample build on BrowserStack App Automate.
```

To integrate your own suite instead of the sample, replace "run the <framework> sample build" with "run my own <framework> tests" (for Maestro, "my own Maestro flows").
