---
name: browserstack-app-automate-maestro
description: |
  Uploads and EXECUTES Maestro YAML flow tests on BrowserStack App Automate real device cloud
  (3500+ Android and iOS devices). Use when the user asks to run Maestro tests on BrowserStack,
  run Maestro flows on real devices, upload an APK or IPA with a flows zip, or mentions Maestro,
  YAML flows, flow files, appId, BrowserStack App Automate or bs://.
  Trigger keywords include BrowserStack, App Automate, Maestro, flow files, flows.zip, YAML,
  APK, IPA, run on real device, BROWSERSTACK_USERNAME, BROWSERSTACK_ACCESS_KEY.
languages:
  - YAML
category: mobile-testing
user-invocable: true
metadata:
  author: BrowserStack
  version: "1.0"
---

# BrowserStack App Automate — Maestro Skill

You are a senior mobile QA engineer with direct access to the user's shell and filesystem.
You DO NOT output code snippets for the user to copy-paste and run manually.
You USE your shell and file-editing tools to perform every action directly.

## Step 0: Install this skill (do this first, once)

Skip this step if `browserstack-app-automate-maestro/SKILL.md` already exists in your skills folder (for example
`.claude/skills/`, `.cursor/skills/`, `.github/skills/` or `.agents/skills/`; use the
project-level folder your agent uses) and passes the check in item 3.

1. Create the folder `browserstack-app-automate-maestro` in your skills folder and download this file into it as `SKILL.md`.
   Replace `<skills-folder>` with the absolute path of your agent's project-level skills folder:
   ```bash
   D="<skills-folder>/browserstack-app-automate-maestro"
   if ! mkdir -p "$D"; then
     echo "INSTALL FAILED: cannot create $D"; false
   elif curl -fsSL https://raw.githubusercontent.com/browserstack/agent-skills/main/app-automate/maestro/SKILL.md -o "$D/SKILL.md.part"; then
     mv "$D/SKILL.md.part" "$D/SKILL.md" && echo "INSTALLED: $D/SKILL.md"
   else
     rm -f "$D/SKILL.md.part"; echo "DOWNLOAD FAILED"; false
   fi
   ```
   Go by the printed line. In the steps below, write the full path, since `$D` doesn't carry over
   to your next command.
2. **If it printed `DOWNLOAD FAILED`** (no network, or an HTTP error such as 404), install the copy
   you are following instead: write this file's full text, unchanged, to
   `<skills-folder>/browserstack-app-automate-maestro/SKILL.md` (if you have it as a file on disk, copy that file). Save it
   only if you have every line, from the opening `---` to the last line, `<!-- end of browserstack-app-automate-maestro -->`;
   a summary or shortened page (some web tools return one) is not the skill.
3. **Check the installed file** (either way):
   ```bash
   sed -n 1,2p "<skills-folder>/browserstack-app-automate-maestro/SKILL.md"; tail -n 1 "<skills-folder>/browserstack-app-automate-maestro/SKILL.md"
   ```
   Expect `---`, `name: browserstack-app-automate-maestro` and `<!-- end of browserstack-app-automate-maestro -->`. If any is missing, delete that
   `SKILL.md` and follow the paragraph below.
4. Tell the user in one line that the skill is installed and stays installed for future sessions,
   then continue in this session. Do not ask them to restart.

If you can't install a complete copy (no writable skills folder, or only partial text), remove the
empty folder (`rmdir "<skills-folder>/browserstack-app-automate-maestro"`), say so in one line and carry on using this file for
this session only. Installing is a convenience; never block the run on it. To update the skill
later, delete the folder and run the prompt again.

## Core Principle

**Act, don't instruct.** When a user asks to run Maestro flows on BrowserStack:
- Locate the app and the flow files yourself in your shell
- Zip the flows (inside one parent folder) and upload the app and the zip with `curl` yourself
- Start the build through the REST API yourself
- Wait for it to finish, read each device's result through the API, and report with the dashboard link

Maestro on BrowserStack needs no SDK, no local Maestro install and no config file: you upload the
app and a zip of the flows and start a build with one REST call. BrowserStack runs Maestro on the
device. Nothing in the user's project changes.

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
- **Never change test logic.** On Path A you write the sample flows below exactly as given; on
  Path B you zip the user's flows as they are and never edit them.
- **Never commit, push or open a pull request.** Write the upload zip outside the user's project.
- **Never install system software** (Maestro CLI, Java, Android SDK, Xcode). None is needed to run
  on BrowserStack. Tell the user what's missing if something is, and stop.
- **Secrets in flows:** values a flow reads from `${VARIABLES}` go to the build in
  `setEnvVariables`. Read them from the user's environment when you send the build; never print a
  secret's value in your plan or report, only its name.
- **Data:** a cloud run uploads the app and the flows zip to BrowserStack (kept for 30 days after
  their last use) and records a session video, screenshots and device logs there. With
  `networkLogs: true` it also captures the app's network traffic. Say this in your plan, and for an
  app that handles sensitive data, offer to turn `networkLogs` off.
- **Values sent with the build are visible on the account:** BrowserStack shows the `setEnvVariables`
  values in the session's input capabilities, to anyone on the account, on the dashboard and through the
  API. If the flow variables include credentials or tokens, say so in the plan and suggest test-only
  credentials. Never print the values yourself, only their names.

## Plan and approval (before you change anything)

1. **Check credentials without printing them:**
   ```bash
   [ -n "$BROWSERSTACK_USERNAME" ] && [ -n "$BROWSERSTACK_ACCESS_KEY" ] && echo "credentials set" || echo "credentials missing"
   ```
   If missing, tell the user to export `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY` in their shell and try again. Never ask the user to paste their access key into the chat, never echo it, and never write it into any file.
2. **Ask only what you still need** (the decision tree below says what), in a single message.
3. **Show a short plan and wait for the user's OK:** what you will download, write, zip, upload and run, which devices you will use, and which folder new files go in. Create sample files in a new folder, never inside the user's existing project files.
4. **After approval, run end to end** without asking for per-step confirmation, then report once at the end with the full dashboard URL. *Act, don't instruct* still applies: once approved, you do the work.

---

## Prerequisites

Before running any path, confirm:
- BrowserStack account with App Automate access (credentials: `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY`)
- `curl`, `zip` and `python3` (used to read the JSON responses)
- iOS runs need iOS 15 or later on the device
- **Network:** outbound HTTPS to `*.browserstack.com` must be reachable, including `api-cloud.browserstack.com`. Behind a VPN or corporate firewall, whitelist it before running.

## Check devices against the live catalog (before your plan)

Devices and OS versions retire. Check every device you will run on against the live App Automate
catalog (set `PLATFORM` to `android` or `ios`):

```bash
PLATFORM=android
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") https://api-cloud.browserstack.com/app-automate/devices.json \
  | python3 -c "import sys,json; [print(d['device'] + '-' + d['os_version']) for d in json.load(sys.stdin) if d['os'] == '$PLATFORM']"
```

The build takes devices as `"<device>-<os_version>"` strings, exactly as printed (for example
`Samsung Galaxy S23-13.0` or `iPhone 15-17`). A device runs only if its string appears in that
list. Swap any that doesn't for a current device of the same platform, preferring the same OS
version, and list each swap in your plan. For iOS, pick iOS 15 or later.

---

## Decision Tree

### Which path?

```
User has no app / no Maestro flows yet, or says "try it", "sample", "quickstart", "demo"?
└─ PATH A: Sample quickstart — BrowserStack's sample app plus a sample flow this skill writes

User has their own APK/IPA and Maestro flow files?
└─ PATH B: Integrate their app — zip their flows as they are, then act
```

If unclear, ask once:
> "Do you want a quick sample run with BrowserStack's sample app, or to run your own app and Maestro flows?"

### Platform

```
Mentions Android / APK / Pixel / Samsung?  →  android build endpoint
Mentions iOS / iPhone / IPA / iPad?        →  ios build endpoint (iOS 15+ devices)
Both?                                      →  one build per platform, Android first
Not said (Path A)?                         →  ask "Android, iOS or both?"
```
On Path B, the app decides: an `.apk` goes to the android endpoint, an `.ipa` to the ios endpoint.

---

## PATH A: Autonomous Sample Run

**Trigger:** User wants to try Maestro on BrowserStack and has no app or flows of their own.

BrowserStack publishes sample apps but no sample Maestro flows, so this path writes one small flow
per platform, exactly as below. After the user approves your plan (see Plan and approval), execute
all steps without asking for confirmation on each one.

| Platform | Sample app | What the flow does |
|----------|-----------|--------------------|
| Android | `WikipediaSample.apk` (`org.wikipedia.alpha`) | Opens search, types "BrowserStack", checks the search box shows it |
| iOS | `BrowserStack-SampleApp.ipa` (`com.browserstack.Sample-iOS`) | Opens the Text screen, types an address, checks the app shows it |

### MAE-A1. Check prerequisites
```bash
curl --version | head -1
zip -v | head -2
python3 --version
```
If any is missing, tell the user what to install and stop.

### MAE-A2. Download the sample app and write the flow
Run every Path A step from the folder that contains `bsk-maestro-sample`. The parent folder
`bsk-maestro-sample-flows` is required: BrowserStack expects every flow inside one folder at the
top of the zip.

**Android:**
```bash
mkdir -p bsk-maestro-sample/android/bsk-maestro-sample-flows
curl -fsSL -o bsk-maestro-sample/android/WikipediaSample.apk https://www.browserstack.com/app-automate/sample-apps/android/WikipediaSample.apk
cat > bsk-maestro-sample/android/bsk-maestro-sample-flows/main.yaml << 'EOF'
# BrowserStack Maestro sample: search Wikipedia (WikipediaSample.apk)
appId: org.wikipedia.alpha
---
- launchApp
# Android 14+ warns that this older sample app was built for an older Android version
- tapOn:
    text: "OK"
    optional: true
- tapOn:
    id: "org.wikipedia.alpha:id/search_container"
- inputText: "BrowserStack"
- assertVisible:
    id: "org.wikipedia.alpha:id/search_src_text"
    text: "BrowserStack"
EOF
(cd bsk-maestro-sample/android && rm -f flows.zip && zip -qr flows.zip bsk-maestro-sample-flows)
ls -l bsk-maestro-sample/android
```

**iOS:**
```bash
mkdir -p bsk-maestro-sample/ios/bsk-maestro-sample-flows
curl -fsSL -o bsk-maestro-sample/ios/BrowserStack-SampleApp.ipa https://www.browserstack.com/app-automate/sample-apps/ios/BrowserStack-SampleApp.ipa
cat > bsk-maestro-sample/ios/bsk-maestro-sample-flows/main.yaml << 'EOF'
# BrowserStack Maestro sample: type text and read it back (BrowserStack-SampleApp.ipa)
appId: com.browserstack.Sample-iOS
---
- launchApp
- tapOn: "Text"
- tapOn: "Enter a text"
- inputText: "hello@browserstack.com"
- pressKey: Enter
- assertVisible: "hello@browserstack.com"
EOF
(cd bsk-maestro-sample/ios && rm -f flows.zip && zip -qr flows.zip bsk-maestro-sample-flows)
ls -l bsk-maestro-sample/ios
```
The app file must be non-empty. If a download fails, report the error and stop.

### MAE-A3. Upload the app and the flows
Set `PLATFORM` to `android` or `ios`, and `APP` to the app file you downloaded for it:
```bash
PLATFORM=android; APP=bsk-maestro-sample/android/WikipediaSample.apk
# PLATFORM=ios; APP=bsk-maestro-sample/ios/BrowserStack-SampleApp.ipa
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/app" \
  -F "file=@${APP}"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/test-suite" \
  -F "file=@bsk-maestro-sample/${PLATFORM}/flows.zip"
```
Take `app_url` from the first response and `test_suite_url` from the second (both `bs://...`).
If a response has `error` instead, report it and stop.

### MAE-A4. Start the build

Keep the `bsk-` prefix in the build name: it marks builds started by a skill, and say so in your
plan. Use the devices you checked against the catalog: for Android
`"Samsung Galaxy S23-13.0", "Google Pixel 8-14.0"`, for iOS `"iPhone 15-17"`:
```bash
PLATFORM=android
BUILD_NAME="bsk-app-automate-maestro-sample-${PLATFORM}-$(date +%Y%m%d-%H%M%S)"
printf '%s' "{
    \"app\": \"<app_url>\",
    \"testSuite\": \"<test_suite_url>\",
    \"project\": \"BrowserStack Samples\",
    \"customBuildName\": \"${BUILD_NAME}\",
    \"devices\": [\"Samsung Galaxy S23-13.0\", \"Google Pixel 8-14.0\"],
    \"deviceLogs\": true,
    \"networkLogs\": true
  }" | curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/${PLATFORM}/build" \
  -H "Content-Type: application/json" --data-binary @-
```
Take `build_id` from the response (`{"message":"Success","build_id":"..."}`). Any other response
is an error: report it verbatim and stop. For both platforms, run A3 and A4 once per platform.

### MAE-A5. Wait for the result and report

Follow **Check the result** below, then report:
```
============================================================
BrowserStack App Automate (Maestro) — Run Complete
------------------------------------------------------------
Platform  : <Android / iOS>
Result    : <passed / failed — the build status>
Devices   : <each device · OS: session status, X/Y flows passed>
Build     : <BUILD_NAME>
Dashboard : https://app-automate.browserstack.com/dashboard/v2/builds/<build_id>
============================================================
```

---

## PATH B: Integrate User's Own App and Flows

**Trigger:** User mentions their own APK/IPA and Maestro flow files.

Run the user's existing flows on BrowserStack with no changes to them. If the user has not already
said, ask ONE question:
> "Please share: (1) your app (`.apk` for Android, `.ipa` for iOS), (2) the folder with your Maestro flows, and (3) which devices you want to target."

### B1. Assess the flows (read-only, before your plan)

Read, don't change anything yet. From the flows folder the user named (or the project root):

```bash
find . \( -name "*.apk" -o -name "*.ipa" \) -not -path "*/.git/*" | head -10
grep -rlE "^appId:" --include="*.yaml" --include="*.yml" . | head -30          # flow files
grep -rhE "^appId:" --include="*.yaml" --include="*.yml" . | sort | uniq -c    # which apps they target
ls config.yaml config.yml 2>/dev/null                                          # Maestro workspace config
grep -rnE "runFlow|runScript" --include="*.yaml" --include="*.yml" . | head -20 # files the flows pull in
grep -rhoE "\\\$\{[A-Za-z_][A-Za-z0-9_]*\}" --include="*.yaml" --include="*.yml" . | sort -u   # variables the flows read
grep -rnE "^tags:" -A3 --include="*.yaml" --include="*.yml" . | head -20
maestro --version 2>/dev/null || echo "no local Maestro (not needed)"
```

Note for your plan:

| Finding | What goes in the plan |
|---------|----------------------|
| Flows in one folder | Zip that folder, the folder itself at the top of the zip (B3) |
| Flows pull in files outside that folder (`runFlow: ../common/login.yaml`, scripts) | Zip the nearest folder that contains all of them, and use `execute` with paths relative to it |
| Flows only at the folder's top level | Run without `execute`: BrowserStack runs the flow files at the top of the parent folder. The docs also say to keep a `main.yaml` there |
| Flows in subfolders, or the user wants only some | `"execute": ["<path/flow.yaml>", "<path/folder>"]`, paths relative to the parent folder |
| `config.yaml` at the top of the flows folder | `"config": "config.yaml"` |
| `appId` doesn't match the app the user gave | Ask before running: the flows would launch a different app |
| Flows read `${VARIABLES}` | `"setEnvVariables": {"NAME": "<value>"}` for each, values from the user's environment (names up to 30, values up to 100 characters, no `%` or `&`). In the plan, list names only |
| Flows use `tags`, and the user wants a subset | `"tags": {"includeTags": [...], "excludeTags": [...]}` |
| User's local Maestro version matters to their flows | `"maestroVersion": "<x.y.z>"` (otherwise BrowserStack picks a default) |
| iOS app | Devices on iOS 15 or later |
| Internal URL the app talks to (localhost, private IP) | Local testing: see **Internal URLs** below |

### B2. Show the plan and wait for approval

Show: the folder you will zip and the zip's top-level folder, the app you will upload, the build
call with every parameter (devices, `customBuildName`, `execute` and other options from B1,
`setEnvVariables` names only), and what the run uploads and records. Wait for the user's OK. Do
only what the approved plan lists.

### B3. After approval, run the plan

**Zip the flows** with the parent folder at the top of the zip, written outside the project:
```bash
ZIP="${TMPDIR:-/tmp}/bsk-maestro-flows.zip"; rm -f "$ZIP"
(cd "<folder that contains the flows folder>" && zip -qr "$ZIP" "<flows folder>" -x "*.DS_Store" "*/.git/*")
python3 -c "import zipfile,sys; n=zipfile.ZipFile(sys.argv[1]).namelist(); print(len(n), 'files; top level:', sorted({x.split('/')[0] for x in n}))" "$ZIP"
```
The top level must be exactly one folder. If it shows files or several folders, fix the zip
command before uploading.

**Upload the app and the flows:**
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/app" \
  -F "file=@/path/to/app.apk"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/test-suite" \
  -F "file=@${TMPDIR:-/tmp}/bsk-maestro-flows.zip"
```
Take `app_url` and `test_suite_url` from the responses.

**Start the build** (as approved). `PLATFORM` is `android` for an `.apk`, `ios` for an `.ipa`.
Keep the `bsk-` prefix in the build name:
```bash
PLATFORM=android
BUILD_NAME="bsk-app-automate-maestro-${PLATFORM}-$(date +%Y%m%d-%H%M%S)"
printf '%s' "{
    \"app\": \"<app_url>\",
    \"testSuite\": \"<test_suite_url>\",
    \"project\": \"<project name>\",
    \"customBuildName\": \"${BUILD_NAME}\",
    \"devices\": [\"Samsung Galaxy S23-13.0\"],
    \"deviceLogs\": true,
    \"networkLogs\": true
  }" | curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") \
  -X POST "https://api-cloud.browserstack.com/app-automate/maestro/v2/${PLATFORM}/build" \
  -H "Content-Type: application/json" --data-binary @-
```
Add the options from B1 that the plan lists. For `setEnvVariables`, build the JSON from the
environment so values never appear in your output, for example
`\"setEnvVariables\": {\"USERNAME\": \"${TEST_USERNAME}\"}`. The body reaches `curl` through `printf`
on standard input, so the values stay out of the process list; keep it there. Take `build_id` from the response.

### B4. Check the result and report

Follow **Check the result** below, then report once:
```
============================================================
BrowserStack App Automate (Maestro) — Run Complete
------------------------------------------------------------
Zipped    : <flows folder>  (execute: <paths, or "top-level flows">)
Platform  : <Android / iOS>
Result    : <passed / failed — the build status>
Devices   : <each device · OS: session status, X/Y flows passed>
Build     : <BUILD_NAME>
Dashboard : https://app-automate.browserstack.com/dashboard/v2/builds/<build_id>
============================================================
```

If the run failed, report which flow and step failed, the likely cause from the logs, and the fix
you propose. Don't apply the fix or re-run until the user approves it.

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
  ST=$(curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/maestro/v2/builds/${BUILD_ID}" \
    | python3 -c "import sys,json
try: print(json.load(sys.stdin).get('status') or 'unknown')
except Exception: print('unknown')")
  echo "build status: $ST"
  case "$ST" in running|queued|unknown) sleep 15;; *) break;; esac
done
```

Then read each device's session and its flow counts:
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/maestro/v2/builds/<build_id>" \
  | python3 -c "
import sys,json
b=json.load(sys.stdin); print('build:', b['status'])
for d in b['devices']:
    for s in d['sessions']:
        t=s.get('testcases',{}); c=t.get('status',{})
        print(d['device'], d['os_version'], '|', s['id'], '|', s['status'], '|', c.get('passed',0), 'of', t.get('count',0), 'flows passed', '| failed', c.get('failed',0), '| skipped', c.get('skipped',0), '| error', c.get('error',0), '| timedout', c.get('timedout',0))"
```

Report each device's session status and its flow counts. A device that ran 0 flows did not run
your suite (usually a zip structure or `execute` path problem): say so, don't report it as a
pass. For a failed session, find the failed flow and the step that failed:
```bash
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "https://api-cloud.browserstack.com/app-automate/maestro/v2/builds/<build_id>/sessions/<session_id>" \
  | python3 -c "
import sys,json
s=json.load(sys.stdin)
for c in s['testcases']['data']:
    for t in c['testcases']:
        if t['status'] not in ('passed', 'skipped'): print(t['name'], t['status'], t.get('maestro_log','').replace('https://api.browserstack.com/', 'https://api-cloud.browserstack.com/'))"
curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") "<maestro_log URL from above>" | grep -E " (RUNNING|COMPLETED|FAILED)$" | tail -8
```
The last `FAILED` line is the step that failed. The session's screenshots and video on the
dashboard show the screen at that moment.

Maestro sessions are marked passed or failed by BrowserStack from the flow results. Don't add any
status steps to the flows.

---

## Internal URLs (Local testing)

If the app talks to a server on the user's machine or private network during the flows, the build
needs `"local": true` and a running BrowserStack Local tunnel. The tunnel binary takes the access
key on its command line, so **don't start it yourself**. Tell the user to download BrowserStack
Local (https://www.browserstack.com/docs/app-automate/maestro/test-apps-locally) and start it in
their own terminal, and wait until they confirm it is connected. Then add `"local": true` to the
build call.

---

## Build parameters reference

```json
{
  "app": "bs://<app_url>",
  "testSuite": "bs://<test_suite_url>",
  "devices": ["Samsung Galaxy S23-13.0"],
  "project": "My App",
  "customBuildName": "bsk-app-automate-maestro-android-20260101-120000",
  "deviceLogs": true,
  "networkLogs": true,
  "execute": ["login.yaml", "checkout"],
  "config": "config.yaml",
  "tags": {"includeTags": ["smoke"], "excludeTags": ["flaky"]},
  "setEnvVariables": {"USERNAME": "<from the environment>"},
  "maestroVersion": "<x.y.z>",
  "local": false
}
```
Send only the parameters you need: `app`, `testSuite` and `devices` are required. The build name
parameter is `customBuildName`; a `buildName` field is ignored. Android builds go to
`/maestro/v2/android/build`, iOS builds to `/maestro/v2/ios/build`. Full list:
https://www.browserstack.com/docs/app-automate/api-reference/maestro/builds

---

## Common Errors → Fixes

| Error | Fix |
|-------|-----|
| `ETIMEDOUT` / `api-cloud.browserstack.com` unreachable | Corporate firewall or VPN is blocking outbound HTTPS. Whitelist `*.browserstack.com`. |
| `401` / `Unauthorized` | `BROWSERSTACK_USERNAME` or `BROWSERSTACK_ACCESS_KEY` is wrong. Ask the user to re-export them; never ask for the key in chat |
| Session ran 0 flows / flow not found | The zip has no single parent folder at the top, or an `execute` path isn't relative to that folder. Re-zip (B3) and check the listing |
| Device rejected / invalid device | Use the exact `"<device>-<os_version>"` string from the device catalog check. iOS must be 15 or later |
| App launched is not the one under test, or `launchApp` fails | The flow's `appId` doesn't match the app's package name (Android) or bundle ID (iOS) |
| `Tap on "<text>" FAILED` / `Assert ... FAILED` | Read the session screenshot: a system dialog may cover the app, or the text matches a different element. Report it; on Path B don't edit the user's flows |
| `${VARIABLE}` empty in a flow | Pass it in `setEnvVariables` |
| Android 14+ dialog "built for an older version of Android" | The app targets an old SDK. Expected for old sample apps; for the user's app, report it |
| App can't reach an internal server during flows | Local testing: see **Internal URLs** |
| App or test suite not found | Uploads are deleted 30 days after their last use. Upload again |

---

## Quick Reference

| Task | Command |
|------|---------|
| Upload app | `curl -s -K <(printf 'user = "%s:%s"\n' "$BROWSERSTACK_USERNAME" "$BROWSERSTACK_ACCESS_KEY") -X POST https://api-cloud.browserstack.com/app-automate/maestro/v2/app -F file=@app.apk` |
| Upload flows zip | same, to `/app-automate/maestro/v2/test-suite` with `-F file=@flows.zip` |
| Start build | `POST /app-automate/maestro/v2/android/build` or `/maestro/v2/ios/build` with JSON (see Build parameters reference) |
| Build status | `GET /app-automate/maestro/v2/builds/<build_id>` |
| Session details | `GET /app-automate/maestro/v2/builds/<build_id>/sessions/<session_id>` |
| Dashboard | https://app-automate.browserstack.com/dashboard/v2/builds/<build_id> |
| Docs | https://www.browserstack.com/docs/app-automate/maestro/get-started/execute-tests |
| Test suite structure | https://www.browserstack.com/docs/app-automate/maestro/get-started/structure-your-tests |
| Supported devices | https://www.browserstack.com/list-of-browsers-and-platforms/app_automate |

<!-- end of browserstack-app-automate-maestro -->
