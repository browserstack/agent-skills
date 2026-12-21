---
name: browserstack-app-automate-xcuitest
description: |
  Uploads and EXECUTES XCUITest iOS UI tests on BrowserStack App Automate real device cloud
  (3500+ devices). Use when the user asks to run XCUITest tests on BrowserStack, upload an iOS
  IPA and its UI test runner, run XCUI tests on real iPhones or iPads, or mentions XCUITest, XCUI,
  Swift UI tests, -Runner.app, BrowserStack App Automate, IPA, test suite ZIP or bs://.
  Trigger keywords include BrowserStack, App Automate, XCUITest, XCUI, iOS, IPA, Runner.app,
  test suite, run on real device, BROWSERSTACK_USERNAME, BROWSERSTACK_ACCESS_KEY.
languages:
  - Swift
  - Objective-C
category: mobile-testing
user-invocable: true
metadata:
  author: BrowserStack
  version: "1.0"
---

# BrowserStack App Automate — XCUITest Skill

You are a senior mobile QA engineer with direct access to the user's shell and filesystem.
You DO NOT output code snippets for the user to copy-paste and run manually.
You USE your shell and file-editing tools to perform every action directly.

## Step 0: Install this skill (do this first, once)

Skip this step if `browserstack-app-automate-xcuitest/SKILL.md` already exists in your skills folder (for example
`.claude/skills/`, `.cursor/skills/`, `.github/skills/` or `.agents/skills/`; use the
project-level folder your agent uses) and passes the check in item 3.

1. Create the folder `browserstack-app-automate-xcuitest` in your skills folder and download this file into it as `SKILL.md`.
   Replace `<skills-folder>` with the absolute path of your agent's project-level skills folder:
   ```bash
   D="<skills-folder>/browserstack-app-automate-xcuitest"
   if ! mkdir -p "$D"; then
     echo "INSTALL FAILED: cannot create $D"; false
   elif curl -fsSL https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/xcuitest/SKILL.md -o "$D/SKILL.md.part"; then
     mv "$D/SKILL.md.part" "$D/SKILL.md" && echo "INSTALLED: $D/SKILL.md"
   else
     rm -f "$D/SKILL.md.part"; echo "DOWNLOAD FAILED"; false
   fi
   ```
   Go by the printed line. In the steps below, write the full path, since `$D` doesn't carry over
   to your next command.
2. **If it printed `DOWNLOAD FAILED`** (no network, or an HTTP error such as 404), install the copy
   you are following instead: write this file's full text, unchanged, to
   `<skills-folder>/browserstack-app-automate-xcuitest/SKILL.md` (if you have it as a file on disk, copy that file). Save it
   only if you have every line, from the opening `---` to the last line, `<!-- end of browserstack-app-automate-xcuitest -->`;
   a summary or shortened page (some web tools return one) is not the skill.
3. **Check the installed file** (either way):
   ```bash
   sed -n 1,2p "<skills-folder>/browserstack-app-automate-xcuitest/SKILL.md"; tail -n 1 "<skills-folder>/browserstack-app-automate-xcuitest/SKILL.md"
   ```
   Expect `---`, `name: browserstack-app-automate-xcuitest` and `<!-- end of browserstack-app-automate-xcuitest -->`. If any is missing, delete that
   `SKILL.md` and follow the paragraph below.
4. Tell the user in one line that the skill is installed and stays installed for future sessions,
   then continue in this session. Do not ask them to restart.

If you can't install a complete copy (no writable skills folder, or only partial text), remove the
empty folder (`rmdir "<skills-folder>/browserstack-app-automate-xcuitest"`), say so in one line and carry on using this file for
this session only. Installing is a convenience; never block the run on it. To update the skill
later, delete the folder and run the prompt again.

## Core Principle

**Act, don't instruct.** When a user asks to run XCUITest tests on BrowserStack:
- Download or locate the app IPA and the UI test runner yourself in your shell
- Upload both to BrowserStack with `curl` yourself
- Start the build through the REST API yourself
- Wait for it to finish, read each device's result through the API, and report with the dashboard link

XCUITest on BrowserStack needs no SDK and no config file: you upload the app (`.ipa`) and the test
runner (`<Name>UITests-Runner.app`, zipped) and start a build with one REST call. Nothing in the
user's project changes unless the approved plan builds them.

---

## Ground rules

- **Credentials come from `$BROWSERSTACK_USERNAME` and `$BROWSERSTACK_ACCESS_KEY` only.** Never ask
  the user to paste the access key into the chat, never print it, never write it into a file, and
  never pass it as a command-line argument. API calls below hand it to `curl` as a config read
  from `<(printf ...)`: `printf` is a shell builtin, so the key never shows in the process list
  (this needs bash or zsh). The build call's JSON body goes to `curl` the same way, on standard
  input from `printf` (`--data-binary @-`), so values in it never show in the process list either.
  Keep it that way: never move the body into `curl -d`. Write commands with the variable names, as below.
- **Nothing happens before the plan is approved** (see Plan and approval). After approval, do only
  what the plan listed; anything new goes back to the user as a question.
- **Never change test logic.** The sample build uses BrowserStack's published sample app and test
  runner as they are; on the other path, run the user's tests as built and never edit test or app
  code, schemes or signing settings.
- **Never commit, push or open a pull request.** Leave the working tree as you found it, apart from
  build output the approved plan produced.
- **Never install system software** (Xcode, command line tools, certificates, provisioning
  profiles). Tell the user what's missing and stop. Building with the project's own `xcodebuild`
  scheme is fine once approved.
- **Data:** a cloud run uploads the app and test runner to BrowserStack (kept for 30 days after
  their last use) and records a session video, screenshots and device logs there. With
  `networkLogs: true` it also captures the app's network traffic. Say this in your plan, and for an
  app that handles sensitive data, offer to turn `networkLogs` off.
- **Values sent with the build are visible on the account:** BrowserStack shows the `setEnvVariables`
  values in the session's input capabilities, to anyone on the account, on the dashboard and through the
  API. If the environment values include credentials or tokens, say so in the plan and suggest test-only
  credentials. Never print the values yourself, only their names.

## Plan and approval (before you change anything)

1. **Check credentials without printing them:**
   ```bash
   [ -n "$BROWSERSTACK_USERNAME" ] && [ -n "$BROWSERSTACK_ACCESS_KEY" ] && echo "credentials set" || echo "credentials missing"
   ```
   If missing, tell the user to export `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY` in their shell and try again. Never ask the user to paste their access key into the chat, never echo it, and never write it into any file.
2. **Ask only what you still need** (the decision tree below says what), in a single message.
3. **Show a short plan and wait for the user's OK:** what you will download, build, upload and run, which devices you will use, and which folder new files go in. Create sample files in a new folder, never inside the user's existing project files.
4. **After approval, run end to end** without asking for per-step confirmation, then report once at the end with the full dashboard URL. *Act, don't instruct* still applies: once approved, you do the work.

---

## Prerequisites

Before running any path, confirm:
- BrowserStack account with App Automate access (credentials: `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY`)
- `curl`, `zip` and `python3` (used to read the JSON responses)
- **Path B builds only:** a Mac with full Xcode (not only the command line tools), and a signing team set for the app and UI test targets
- **Network:** outbound HTTPS to `*.browserstack.com` must be reachable, including `api-cloud.browserstack.com`. Behind a VPN or corporate firewall, whitelist it before running.

## Check devices against the live catalog (before your plan)

Devices and OS versions retire. Check every device you will run on against the live App Automate
catalog:

```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") https://api-cloud.browserstack.com/app-automate/devices.json \
  | python3 -c "import sys,json; [print(d['device'] + '-' + d['os_version']) for d in json.load(sys.stdin) if d['os'] == 'ios']"
```

The build takes devices as `"<device>-<os_version>"` strings, exactly as printed (for example
`iPhone 15-17`). A device runs only if its string appears in that list. Swap any that doesn't for
a current iOS device, preferring the same iOS version, and list each swap in your plan. The
device's iOS version must be at or above the app's and the test target's deployment target.

---

## Decision Tree

### Which path?

```
User has no app / no XCUITest suite yet, or says "try it", "sample", "quickstart", "demo"?
└─ PATH A: Sample app quickstart — BrowserStack's sample IPA and its XCUITest runner

User has their own IPA and UI test runner (or zip), or an Xcode project with a UI test target?
└─ PATH B: Integrate their app — locate or build both, then act
```

If unclear, ask once:
> "Do you want a quick sample run with BrowserStack's sample iOS app, or to run your own app and XCUITest suite?"

XCUITest is iOS only. For Android, use the Espresso skill (`browserstack-app-automate-espresso`).

---

## PATH A: Autonomous Sample App Run

**Trigger:** User wants to try XCUITest on BrowserStack and has no app or tests of their own.

This path runs BrowserStack's sample iOS app and its XCUITest runner (2 tests) on two real
iPhones. It needs no Xcode. After the user approves your plan (see Plan and approval), execute all
steps without asking for confirmation on each one.

### XCT-A1. Check prerequisites
```bash
curl --version | head -1
python3 --version
```
If either is missing, tell the user what to install and stop.

### XCT-A2. Download the sample app and test runner
Run every Path A step from the folder that contains `bsk-xcuitest-sample`.
```bash
mkdir -p bsk-xcuitest-sample
curl -fsSL -o bsk-xcuitest-sample/BrowserStack-SampleApp.ipa https://www.browserstack.com/app-automate/sample-apps/ios/BrowserStack-SampleApp.ipa
curl -fsSL -o bsk-xcuitest-sample/BrowserStack-SampleXCUITest.zip https://www.browserstack.com/app-automate/sample-apps/ios/BrowserStack-SampleXCUITest-v2.zip
ls -l bsk-xcuitest-sample
```
Both files must be non-empty. If a download fails, report the error and stop.

### XCT-A3. Upload the app and the test runner
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/app" \
  -F "file=@bsk-xcuitest-sample/BrowserStack-SampleApp.ipa"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/test-suite" \
  -F "file=@bsk-xcuitest-sample/BrowserStack-SampleXCUITest.zip"
```
Take `app_url` from the first response and `test_suite_url` from the second (both `bs://...`).
If a response has `error` instead, report it and stop.

### XCT-A4. Start the build

Keep the `bsk-` prefix in the build name: it marks builds started by a skill, and say so in your
plan. Use the devices you checked against the catalog:
```bash
BUILD_NAME="bsk-app-automate-xcuitest-sample-$(date +%Y%m%d-%H%M%S)"
printf '%s' "{
    \"app\": \"<app_url>\",
    \"testSuite\": \"<test_suite_url>\",
    \"project\": \"BrowserStack Samples\",
    \"customBuildName\": \"${BUILD_NAME}\",
    \"devices\": [\"iPhone 15-17\", \"iPhone 14-16\"],
    \"deviceLogs\": true,
    \"networkLogs\": true
  }" | curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/build" \
  -H "Content-Type: application/json" --data-binary @-
```
Take `build_id` from the response (`{"message":"Success","build_id":"..."}`). Any other response
is an error: report it verbatim and stop.

### XCT-A5. Wait for the result and report

Follow **Check the result** below, then report:
```
============================================================
BrowserStack App Automate (XCUITest) — Run Complete
------------------------------------------------------------
Result    : <passed / failed — the build status>
Devices   : <each device · iOS: session status, X/Y tests passed>
Build     : <BUILD_NAME>
Dashboard : https://app-automate.browserstack.com/dashboard/v2/builds/<build_id>
============================================================
```

---

## PATH B: Integrate User's Own App and Tests

**Trigger:** User mentions their own IPA, test runner, or Xcode project with a UI test target.

Run the user's existing XCUITest suite on BrowserStack with no changes to their code. If the user
has not already said, ask ONE question:
> "Please share: (1) your app `.ipa` and UI test runner (`<Name>UITests-Runner.app` or its `.zip`), or the Xcode project and the scheme to build them from, and (2) which devices you want to target."

### B1. Assess the project (read-only, before your plan)

Read, don't change anything yet. From the project root (or the folder the user named):

```bash
find . -maxdepth 6 \( -name "*.ipa" -o -name "*-Runner.app" -o -name "*-Runner.zip" -o -name "*UITests*.zip" \) -not -path "*/.git/*" | head -20
ls -d *.xcworkspace *.xcodeproj 2>/dev/null
xcodebuild -version 2>/dev/null || echo "no full Xcode"
xcodebuild -list 2>/dev/null | sed -n '/Schemes:/,$p'                      # add -workspace <name>.xcworkspace if there is one
grep -rn "IPHONEOS_DEPLOYMENT_TARGET\|DEVELOPMENT_TEAM" --include="project.pbxproj" . | sort -u | head -10
grep -rn "ProcessInfo.processInfo.environment\|NSProcessInfo" --include="*.swift" --include="*.m" . | head -10   # environment values the tests read
# Internal URLs the app talks to during tests
grep -rnE "https?://(localhost|127\.0\.0\.1|10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.)" --include="*.swift" --include="*.m" --include="*.plist" --include="*.xcconfig" . | head -10
```

Note for your plan:

| Finding | What goes in the plan |
|---------|----------------------|
| An `.ipa` and a `<Name>UITests-Runner.app` (or its zip) already built | Upload those. Zip the runner if needed (B3). Check with the user that both come from the same build and are **device** builds (`Debug-iphoneos` or `Release-iphoneos`), not simulator builds |
| No build, but an Xcode project or workspace with a UI test target | Build for testing with the user's scheme (B3). It needs full Xcode and signing set up: if `xcodebuild -version` fails, or the build reports a signing error, tell the user and stop. Never change signing settings yourself |
| Only a simulator build (`*-iphonesimulator`) | Not usable on real devices. Build for a device (B3) |
| Several UI test targets in the scheme | Ask which runner to upload, or upload one per build |
| Tests read launch environment values (`ProcessInfo.processInfo.environment`) | Pass them as `"setEnvVariables": {"<key>": "<value>"}` (key up to 30, value up to 100 characters) |
| User wants a subset of tests | `"only-testing": ["<Class>/<test>"]` (or `["<Class>"]` for a whole class), or `"skip-testing"` in the same format |
| Internal URL (localhost, private IP) | Local testing: see **Internal URLs** below |
| Deployment target above a planned device's iOS version | Pick a device at or above the deployment target |

### B2. Show the plan and wait for approval

Show: any build and packaging commands you will run, the two files you will upload, the build call
with every parameter (devices, `customBuildName`, logs, any options from B1), and what the run
uploads and records. Wait for the user's OK. Do only what the approved plan lists.

### B3. After approval, run the plan

**Build and package** (only if the plan says so). Build into a folder of its own outside the
project, so the outputs are easy to find and the repository doesn't change, then package the app as an `.ipa` and zip the test runner:
```bash
xcodebuild build-for-testing -scheme "<scheme>" -destination "generic/platform=iOS" \
  -derivedDataPath "${TMPDIR:-/tmp}/bsk-build" -quiet   # add -workspace <name>.xcworkspace if there is one
OUT="${TMPDIR:-/tmp}/bsk-build"; ls -d "$OUT"/Build/Products/*-iphoneos
P="$(ls -d "$OUT"/Build/Products/*-iphoneos | head -1)"; ls "$P"
# App: an .ipa is a zip of Payload/<App>.app
mkdir -p "$OUT/ipa/Payload" && cp -R "$P/<App>.app" "$OUT/ipa/Payload/"
(cd "$OUT/ipa" && zip -qry "$OUT/<App>.ipa" Payload)
# Test runner: zip the -Runner.app itself, with symlinks kept
(cd "$P" && zip -qry "$OUT/<Name>UITests-Runner.zip" "<Name>UITests-Runner.app")
ls -l "$OUT"/*.ipa "$OUT"/*.zip
```
The build goes to a folder outside the project, so nothing in the repository changes. The products
folder is `Debug-iphoneos` or `Release-iphoneos`, depending on the configuration the scheme's Test
action builds: if `ls -d` lists both, use the one this build just wrote.

`zip -y` keeps symlinks (the long form is `--symlinks`). If the user already has a `-Runner.app`,
zip it the same way, with the `.app` folder itself at the top of the zip.

**Upload the app and the test runner:**
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/app" \
  -F "file=@/path/to/App.ipa"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/test-suite" \
  -F "file=@/path/to/AppUITests-Runner.zip"
```
Take `app_url` and `test_suite_url` from the responses.

**Start the build** (as approved). Keep the `bsk-` prefix in the build name:
```bash
BUILD_NAME="bsk-app-automate-xcuitest-$(date +%Y%m%d-%H%M%S)"
printf '%s' "{
    \"app\": \"<app_url>\",
    \"testSuite\": \"<test_suite_url>\",
    \"project\": \"<project name>\",
    \"customBuildName\": \"${BUILD_NAME}\",
    \"devices\": [\"iPhone 15-17\"],
    \"deviceLogs\": true,
    \"networkLogs\": true
  }" | curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/build" \
  -H "Content-Type: application/json" --data-binary @-
```
Add the options from B1 that the plan lists. Take `build_id` from the response.

### B4. Check the result and report

Follow **Check the result** below, then report once:
```
============================================================
BrowserStack App Automate (XCUITest) — Run Complete
------------------------------------------------------------
Built     : <build commands, or "used existing IPA and runner">
Result    : <passed / failed — the build status>
Devices   : <each device · iOS: session status, X/Y tests passed>
Build     : <BUILD_NAME>
Dashboard : https://app-automate.browserstack.com/dashboard/v2/builds/<build_id>
============================================================
```

If the run failed, report what failed, the likely cause from the logs, and the fix you propose.
Don't apply the fix or re-run until the user approves it.

---

## Check the result

Don't report a result until the build has finished. Check the build's status every 15 seconds
while it is `running` or `queued` (each run of this command waits up to 90 seconds; run it again
if the build is still going; sample builds take 2 to 5 minutes). `unknown` means the API didn't
answer with the build (for example a 401, 429 or server error): the loop keeps checking. If every
line says `unknown`, run the status call alone, report its response, and don't report a result:
```bash
BUILD_ID="<build_id>"
for i in 1 2 3 4 5 6; do
  ST=$(curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/builds/${BUILD_ID}" \
    | python3 -c "import sys,json
try: print(json.load(sys.stdin).get('status') or 'unknown')
except Exception: print('unknown')")
  echo "build status: $ST"
  case "$ST" in running|queued|unknown) sleep 15;; *) break;; esac
done
```

Then read each device's session and its test counts:
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/builds/<build_id>" \
  | python3 -c "
import sys,json
b=json.load(sys.stdin); print('build:', b['status'])
for d in b['devices']:
    for s in d['sessions']:
        t=s.get('testcases',{}); c=t.get('status',{})
        print(d['device'], d['os_version'], '|', s['id'], '|', s['status'], '|', c.get('passed',0), 'of', t.get('count',0), 'tests passed', '| failed', c.get('failed',0), '| skipped', c.get('skipped',0), '| error', c.get('error',0), '| timedout', c.get('timedout',0))"
```

Report each device's session status and its test counts. A device that ran 0 tests did not run
your suite: say so, don't report it as a pass. For a failed session, list the failed tests and
the error behind them:
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/xcuitest/v2/builds/<build_id>/sessions/<session_id>" \
  | python3 -c "
import sys,json
s=json.load(sys.stdin)
for c in s['testcases']['data']:
    for t in c['testcases']:
        if t['status'] not in ('passed', 'skipped'): print(c['class'], t['name'], t['status'], t.get('instrumentation_log','').replace('https://api.browserstack.com/', 'https://api-cloud.browserstack.com/'))"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "<instrumentation_log URL from above>" | grep -iE "error|fail|assert" | head -10
```

XCUITest sessions are marked passed or failed by BrowserStack from the test results. Don't add
any status code to the tests.

---

## Internal URLs (Local testing)

If the app talks to a server on the user's machine or private network during the tests, the
build needs `"local": true` and a running BrowserStack Local tunnel. The tunnel binary takes the
access key on its command line, so **don't start it yourself**. Tell the user to download
BrowserStack Local (https://www.browserstack.com/docs/app-automate/xcuitest/test-apps-locally)
and start it in their own terminal, and wait until they confirm it is connected. Then add
`"local": true` to the build call.

---

## Build parameters reference

```json
{
  "app": "bs://<app_url>",
  "testSuite": "bs://<test_suite_url>",
  "devices": ["iPhone 15-17", "iPhone 14-16"],
  "project": "My App",
  "customBuildName": "bsk-app-automate-xcuitest-20260101-120000",
  "deviceLogs": true,
  "networkLogs": true,
  "only-testing": ["LoginTests/testLogin"],
  "skip-testing": ["SlowTests"],
  "setEnvVariables": {"ENV": "staging"},
  "enableResultBundle": false,
  "local": false,
  "idleTimeout": 900
}
```
Send only the parameters you need: `app`, `testSuite` and `devices` are required. The build name
parameter is `customBuildName`; a `buildName` field is ignored. Full list:
https://www.browserstack.com/docs/app-automate/api-reference/xcuitest/builds

---

## Common Errors → Fixes

| Error | Fix |
|-------|-----|
| `ETIMEDOUT` / `api-cloud.browserstack.com` unreachable | Corporate firewall or VPN is blocking outbound HTTPS. Whitelist `*.browserstack.com`. |
| `401` / `Unauthorized` | `BROWSERSTACK_USERNAME` or `BROWSERSTACK_ACCESS_KEY` is wrong. Ask the user to re-export them; never ask for the key in chat |
| Test suite upload rejected | Upload a zip whose top level is `<Name>UITests-Runner.app`, zipped with `--symlinks`. Not the `.xctest` bundle alone, not the app |
| App upload rejected, or app won't install | The `.ipa` is a simulator build, or has no `Payload/<App>.app`. Build for `generic/platform=iOS` |
| Device rejected / invalid device | Use the exact `"<device>-<os_version>"` string from the device catalog check |
| Session ran 0 tests | The runner doesn't belong to this app (different target app), or `only-testing` matched nothing. Names are `<Class>/<test>` |
| `xcodebuild`: requires Xcode / command line tools instance | Full Xcode isn't installed or selected. Tell the user; don't install it |
| `xcodebuild`: signing for "<target>" requires a development team | Signing isn't set up for the app or UI test target. The user sets the team in Xcode; don't change signing yourself |
| App can't reach an internal server during tests | Local testing: see **Internal URLs** |
| Build `timedout` | A test was idle longer than `idleTimeout` (default 900 s). Check the session video for a stuck screen |
| App or test suite not found | Uploads are deleted 30 days after their last use. Upload again |

---

## Quick Reference

| Task | Command |
|------|---------|
| Upload app | `curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") -X POST https://api-cloud.browserstack.com/app-automate/xcuitest/v2/app -F file=@App.ipa` |
| Upload test runner | same, to `/app-automate/xcuitest/v2/test-suite` with `-F file=@AppUITests-Runner.zip` |
| Start build | `POST /app-automate/xcuitest/v2/build` with JSON (see Build parameters reference) |
| Build status | `GET /app-automate/xcuitest/v2/builds/<build_id>` |
| Session details | `GET /app-automate/xcuitest/v2/builds/<build_id>/sessions/<session_id>` |
| Build for testing | `xcodebuild build-for-testing -scheme <scheme> -destination generic/platform=iOS -derivedDataPath "${TMPDIR:-/tmp}/bsk-build"` |
| Dashboard | https://app-automate.browserstack.com/dashboard/v2/builds/<build_id> |
| Docs | https://www.browserstack.com/docs/app-automate/xcuitest/getting-started |
| Build and export guide | https://www.browserstack.com/docs/app-automate/xcuitest/build-export-testsuite |
| Supported devices | https://www.browserstack.com/list-of-browsers-and-platforms/app_automate |
| Sample project | https://github.com/browserstack/xcuitest-sample-browserstack |

<!-- end of browserstack-app-automate-xcuitest -->
