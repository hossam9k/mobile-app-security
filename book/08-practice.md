---
part: 08
last_verified: 2026-12-29
volatility: medium
recheck_because: "Method is stable; jailbreak coverage (Dopamine; the unreleased iOS 27 demonstrations), tool CLIs, masaudit's rule counts, MAS profiles, store incident procedures (Play key upgrade, App Store phased release) and Remote Config defaults move"
---

# Part 8: Practice

You learn this by doing it. By the end of this part you'll have a lab, an assessment of your own app that someone else can act on, and a plan for the day something goes wrong.

---

## Chapter 22: Build your test lab

This chapter gets you to a working setup where you can attack your own app, safely and legally.

**One rule before you start: only test apps you own or have written permission to test.** Testing someone else's app without authorization is illegal in most jurisdictions, regardless of intent. Your own app, your employer's app with sign-off, and OWASP's deliberately vulnerable practice apps are all fine.

### 22.1 What you need

Free tools and an emulator get you useful results. The list below runs in order of how much you'll use each item.

#### An Android device you control completely

You need **root**: the Unix superuser account, which the normal Android security model keeps away from you and from apps. Root lets you read any app's private files and attach instrumentation tools such as Frida (below) to any process.

| Option | Root | Cost | Use it for |
|---|---|---|---|
| **Android Emulator** with an **AOSP** (Android Open Source Project) or **Google APIs** system image | `adb root` works | Free | Your default lab. Start here |
| **Android Emulator** with a **Google Play** image | No: Google signs these with a release key | Free | Play Integrity or Play-only flows, not root work |
| **Genymotion Desktop** | Android 11 and older images rooted by default; Android 12+ images ship unrooted, with a root toggle that needs a paid license | Free for personal use; root on Android 12+ is paid | Faster x86 emulation, scripted device fleets |
| **Corellium** (owned by Cellebrite since December 2025) | Rooted Android and jailbroken iOS virtual devices | Commercial | iOS at scale without physical jailbroken phones |
| A cheap physical phone, rooted | Yes, once rooted | A second-hand handset | Behavior closer to real users; hardware-backed Keystore |

[Google's emulator documentation](https://developer.android.com/studio/run/managing-avds) explains why: Google Play images "are signed with a release key", so you can't get root on them. Pick an image *without* the Play Store, and `adb root` works.

> **Trap:** rooting changes the environment you're measuring. That's fine when you're reading storage or proxying traffic. It matters when you're testing *detection* (your root check, Play Integrity verdicts, or anti-debugging), because root is the very condition those checks look for. A rooted lab device tells you whether detection fires, not how your app behaves on a normal user's phone.

#### An iOS device, or a plan for not having one

iOS is harder for a structural reason, not for lack of effort. A **jailbreak** (the iOS equivalent of rooting, which removes Apple's code-signing and sandbox restrictions) depends on an exploit, and Apple patches software exploits in the next update. So jailbreaks exist only for older hardware and older iOS versions; only a bootrom flaw (a bug in the chip's read-only startup code, which software can't change) survives updates. As of December 2026:

| Tool | How it works | What it covers |
|---|---|---|
| **palera1n** | Uses `checkm8`, a bootrom flaw Apple cannot patch in software | A8–A11 devices and T2 Macs, iOS 15 and later; in practice an iPhone 8 or X, whose last iOS is 16. On A11, palera1n requires the passcode to be disabled while jailbroken (on iOS 16, after a device reset). With no passcode, Data Protection classes and passcode-bound Keychain items (`…WhenPasscodeSetThisDeviceOnly`) cannot be tested properly, so use Dopamine on those devices when you need that |
| **Dopamine** 3.0 | App-based, "rootless" | iOS 15.0–17.3.1 on A14–A17 and M1–M2; iOS 15.0–18.7.1 and 26.0–26.0.1 on A12–A13; iOS 15.0–18.7.1 on A9–A11 (in practice every iOS 15 and 16 release those devices run) |
| Current flagships on iOS 26.x or 27.x | n/a | No public jailbreak tool. In October 2026 the security firm Calif demonstrated jailbreaks of an iPhone 18 Pro (iOS 27.0.1) and an iPhone Duo (iOS 27.1) but released nothing, and iOS 27.2 fixed most of the bugs it used *(reported: [iTnews](https://www.itnews.com.au/news/apple-rains-on-mie-bypassing-iphone-jailbreak-parade-with-ios-update-629978))* |

Those demonstrations matter for your threat model even though you can't use them in a lab: "nobody can jailbreak this phone" is not a safe assumption for a new device.

That leaves three practical options: buy an old iPhone for the lab and keep it off the upgrade path, rent jailbroken virtual devices (Corellium), or work without a jailbreak.

Working without one still gets you a long way. You can do static analysis of the binary, check entitlements and `Info.plist`, inspect a Simulator app's container on your Mac, and review your own source. You can also inject **Frida Gadget** (a library form of Frida) into an IPA (the iOS app package) that you re-sign with your own development certificate. That gives you runtime hooking on a stock device (`MASTG-TECH-0090`, and `MASTG-TECH-0146` for dynamic analysis on non-jailbroken devices). Start there rather than waiting for a jailbroken device.

#### The tools, in rough order of usefulness

**`adb`** (Android Debug Bridge, part of the Android SDK Platform-Tools) gives you a shell on the device and moves files to and from it.

**JADX** decompiles an APK into readable Java. Open your own app in `jadx-gui` and browse it for twenty minutes: you'll see how much of your code anyone can read. If your JADX download bundles its own Java, use version 1.5.7 or later: that release replaces the bundled Java because of a vulnerability known as Java4Shell, CVE-2026-114938 ([release notes](https://github.com/skylot/jadx/releases/tag/v1.5.7)).

**Frida** does runtime instrumentation: you inject JavaScript into a running process to observe or replace any function. Install the client with `pip install frida-tools` and push the matching `frida-server` binary to the device (commands in §22.3). Two setup problems are common:

- **Version match.** The client and `frida-server` must be the same version. A mismatch is the most common setup problem by far.
- **Frida 17 moved the language bridges out of the core** (May 2025). The `Java` and `ObjC` bridges are no longer built into the runtime. The `frida` REPL and `frida-trace` still bundle them, so a script loaded with `frida -l` works as before. A script loaded through the Python or Node API, though, must now import the bridge it uses (for example `frida-java-bridge`) and be compiled before loading, with `frida-compile` or the API's built-in compiler. Older blog posts don't mention this.

**objection** is built on Frida and gives you ready-made commands for the common tasks, so you don't write scripts on day one. The current syntax (objection 1.12) is `objection -n <package> start`, then `android sslpinning disable` at its prompt. The older `objection -g <package> explore` still runs but prints a deprecation warning; older tutorials use it.

**An interception proxy** sits between the app and the server so you can read and modify traffic. **mitmproxy** is free and scriptable; **Burp Suite** (Community edition is free) and **HTTP Toolkit** are common alternatives. Install the proxy's CA certificate on the device and point the device's proxy at your machine. Getting the app to *trust* that certificate is the hard part on modern Android, as the next subsection explains.

**semgrep** does pattern-based static analysis. Many MASTG demos use it, and it finds every instance of a class of issue across a whole codebase, not one instance at a time.

**masaudit** is this book's free companion scanner ([github.com/hossam9k/masaudit](https://github.com/hossam9k/masaudit)). It reads the source and configuration of an Android, iOS, React Native (Expo included), Kotlin Multiplatform, or Flutter project. You need Python 3.9 or later. In the project's root folder, run:

```bash
pipx run masaudit .
```

It asks what kind of app you're building, uses the answer to pick your MAS profiles (§23.1), and writes `SECURITY-AUDIT.md`. Each finding there names the file and line, the fix, a way to verify it, its MASWE ID where one applies, and the section of this book that explains it. §23.2 shows how to work through that report.

masaudit doesn't run the app or read the built binary, so it complements JADX and Frida rather than replacing them. In December 2026 it had 228 rules; [its rule list](https://github.com/hossam9k/masaudit/blob/main/docs/rules.md) shows the current ones.

Four smaller tools round out the kit:

- **apktool** decodes and repackages APKs.
- **apkanalyzer**, part of the Android SDK Command-Line Tools, shows what a built APK declares. For example, `apkanalyzer manifest debuggable app-release.apk` prints whether the APK is debuggable, and `apkanalyzer manifest print app-release.apk` prints its manifest ([command reference](https://developer.android.com/tools/apkanalyzer)).
- **radare2** (and its `rabin2` utility) inspects iOS binaries.
- **`strings`** ships with macOS and Linux.

#### Getting a proxy CA trusted on modern Android

Most first attempts at proxying fail here, so understand the mechanism rather than copying commands.

Android has two certificate trust stores. **User-added CAs** are the ones you install through Settings. **System CAs** are the ones the OS ships with. Since Android 7 (2016), apps that target API level 24 or higher do **not** trust user-added CAs by default. Google made that change deliberately, to stop the kind of interception you're now trying to do. So installing your proxy CA through Settings isn't enough for most apps.

Your three options, in order of preference for a lab:

1. **Trust the CA for your own app only, with a debug network security configuration.** Add a `network_security_config.xml` that trusts `user` certificates inside `debug-overrides`, and reference it from a debug build. This is the cleanest option for your own app: it needs no root, and it shows you why the setting matters. It works only on an app you can rebuild. One catch: trust anchors in `debug-overrides` also bypass your pins by default (§7.1). For experiment four (§22.3), use a test-only build that adds the proxy CA to `base-config` instead, as in step 1 of §8.10 *Verify it*.

2. **Add the CA to the system store on a rooted emulator.** On Android 13 and earlier, boot the emulator with `-writable-system` and remount `/system`. Then copy the certificate, named by its subject hash (for example `<hash>.0`), into `/system/etc/security/cacerts/`. From Android 10 you must also turn off verified boot first; [mitmproxy's guide](https://docs.mitmproxy.org/stable/howto/install-system-trusted-ca-android/) lists the commands. On Android 14 and later this no longer works; see the trap below.

3. **Use a Magisk module** on a rooted physical device to inject the CA into the system store. (Magisk is a widely used Android root tool.) On Android 14 and later, check that the module handles the APEX path described in the trap below. The module mitmproxy generates writes only to `/system/etc/security/cacerts/`.

> **Trap:** on **Android 14 and later** the system root store moved into a Mainline APEX module (an OS component Google updates through Google Play) at `/apex/com.android.conscrypt/cacerts/`. The old trick of mounting over `/system/etc/security/cacerts` is silently ignored: apps read the APEX path, not `/system`. The APEX path is read-only and uses private mount propagation, so a mount you make from an `adb shell` never reaches app processes.
>
> [HTTP Toolkit's workaround](https://httptoolkit.com/blog/android-14-install-system-ca-certificate/) for rooted devices has two steps. It builds a writable copy of the certificate directory with your CA added. It then uses `nsenter` to bind-mount that copy over the APEX path inside two kinds of mount namespace (a process's own view of the file system): that of the Zygote, the process every app is started from, and that of each running app. The workaround needs root and lasts only until the next reboot. For testing your own app, option 1 avoids the whole problem.

### 22.2 Practice targets before your own app

Learn the tools on apps built for practice, so you debug one thing at a time: your tooling, not your app.

| Target | What it is | Platform | Link |
|---|---|---|---|
| **MAS Test Apps** | Two minimal mirror-image apps that every MASTG demo is built on. Paste a demo's sample into `MastgTest.kt` (or `MastgTest.swift` on iOS), run it, and compare your result with the demo's | Android, iOS | <https://github.com/cpholguera/mas-app-android> · <https://github.com/cpholguera/mas-app-ios> |
| **MAS Crackmes** (UnCrackable) | Deliberately protected apps for reverse-engineering practice: Android L1–L4, iOS L1–L2 | Android, iOS | <https://mas.owasp.org/crackmes/> |
| **iGoat-Swift** | OWASP's deliberately insecure iOS app, organized as lessons | iOS | <https://github.com/OWASP/iGoat-Swift> |
| **DIVA Android** | Classic "damn insecure" app covering storage, logging, and input validation | Android | <https://github.com/payatu/diva-android> |
| **InsecureBankv2** | Vulnerable banking app with a small backend, good for traffic and auth exercises | Android | <https://github.com/dineshshetty/Android-InsecureBankv2> |

Start with the **MAS Test Apps**: each demo tells you what to run and what you should see, so you're checking your tooling against a known answer. OWASP keeps the full list in the [MASTG reference applications](https://mas.owasp.org/MASTG/apps/).

> **In practice:** DIVA was last updated in 2016 and InsecureBankv2 in 2019. They still teach the concepts, but expect to run them on an older emulator image, and don't treat their API usage as current.

### 22.3 Your first five experiments

Do these in order, on your own app. Each takes minutes once the lab works, and each is likely to show you something you didn't expect.

**One: `strings` on your release APK.** Use the release build, not the debug build: the release build is what an attacker downloads. `strings` prints every run of readable characters in a file. An APK is a ZIP archive and its DEX files are usually compressed inside it, so unzip it first and run `strings` over the extracted `classes*.dex`, `resources.arsc`, and any `.so` files. If you ship an app bundle (AAB), build a universal APK from it with `bundletool`, or pull the installed APK from a device. Read what comes out, and write down anything sensitive: keys, internal URLs, credentials.

**Two: open it in JADX.** Find your API base URL. Find one security decision: a root check, a feature flag, or an input validation. Estimate how long an attacker would need to change it and repackage the app. In a React Native or Flutter app, JADX won't show your JavaScript or Dart code, because it sits elsewhere in the APK:

- **React Native:** `assets/index.android.bundle`. If `file` reports Hermes bytecode (the compiled form of your JavaScript), decompile it with [hermes-dec](https://mas.owasp.org/MASTG/tools/generic/MASTG-TOOL-0104/).
- **Flutter:** `libapp.so`, which [blutter](https://mas.owasp.org/MASTG/tools/android/MASTG-TOOL-0116/) can parse.

**Three: read your own app's data directory.** Run `adb shell`, then `run-as <package>` (debuggable builds only; for the release build from experiment one, use root), and look in `/data/data/<package>/`. Open the shared preferences files and any SQLite database. Look for tokens and personal data in plaintext.

**Four: proxy your traffic.** Put mitmproxy between the app and its server, and read one request. Use a test-only build that trusts the proxy CA through `base-config`, not `debug-overrides`, which would switch your pins off and hide the result (§22.1, option 1). If the app pins certificates (Chapter 8), confirm that the pinned hosts fail. Then disable pinning with objection and watch them succeed. Seeing a control you rely on switched off in seconds teaches you more about client-side security than any amount of reading.

**Five: hook something.** First get `frida-server` running on the device. The version must match your client (`frida --version`):

```bash
# On the host: download the frida-server build for your device's ABI from
# github.com/frida/frida/releases, matching your installed frida version.
# The asset is compressed and versioned; unpack it and give it a plain name.
# (Use android-x86_64 for an x86_64 emulator image.)
unxz frida-server-*-android-arm64.xz
mv frida-server-*-android-arm64 frida-server
adb root                                        # AOSP/Google APIs image or rooted device
adb push frida-server /data/local/tmp/
adb shell "chmod 755 /data/local/tmp/frida-server"
adb shell "/data/local/tmp/frida-server &"
```

Then, with Frida, hook your root-detection function and make it return `false`. Next, hook `Cipher.doFinal` (the Java call that performs encryption or decryption) and log its arguments, so you see the data before it's encrypted. [`MASTG-DEMO-0106`](https://mas.owasp.org/MASTG/demos/android/MASVS-RESILIENCE/MASTG-DEMO-0106/MASTG-DEMO-0106/) shows you how; it's the demo for `MASTG-TEST-0341`. Watching your own plaintext scroll past changes how you design.

### 22.4 What to do when a step fails

You'll hit each of these. None of them means you did something wrong.

**Frida won't connect.** The client and `frida-server` versions don't match, the server isn't running, or you're not root. Check versions first.

**Proxy shows no traffic.** The app may ignore the system proxy (some HTTP clients do, Flutter's among them: §34.9), use a non-HTTP protocol, or reject the connection through pinning before you see it. Check `logcat` for connection or TLS errors.

**Certificate errors everywhere.** The device doesn't trust your proxy CA, or the app doesn't trust user-added CAs, which on modern Android is the default and correct behavior. Use a test build that trusts your CA (§22.1, option 1).

**Nothing in the data directory.** You may be looking under the wrong Android user (work profiles and secondary users have their own data directories), or the app stores little locally, which is good news.

Each of these failures is itself information about your app's posture. Write it down instead of fighting it.

**Key takeaways**

- Test only what you own or have written permission to test.
- Learn the tools on a practice target with a known answer before you point them at your own app.
- Keep the Frida client and `frida-server` on the same version; it saves you most setup pain.
- A failed lab step is data about your app, not only a tooling problem.

**Try it**

1. Build one MAS Test App, run one MASTG demo that matches a weakness you care about, and check that your output matches the demo's.
2. Do experiments one to three from §22.3 on your own app (experiment one on the release build, as §22.3 says), and write down anything you'd be uncomfortable seeing in a stranger's hands.

---

## Chapter 23: Running an assessment and writing it up

With a lab in place, this chapter gives you the method, then shows you how to communicate what you found. The communication decides whether anything changes.

The shape of an assessment is always the same, whatever the app:

```mermaid
flowchart TD
    A["Scope: app, build,<br/>platforms, flows, profile"] --> B["Walk the MASWE catalog<br/>yes / no / N-A per weakness"]
    B --> C["For each 'yes', run the<br/>matching MASTG test"]
    C --> D["Rate each finding<br/>impact x likelihood (CVSS v4.0)"]
    D --> E["Write it up: findings,<br/>what held, remediations, residual risk"]
    E --> F["Turn findings into tickets<br/>with owners"]
    F --> G["Retest and record<br/>date + build"]
    G -->|next cycle| B
```

*Figure 37: The shape of every assessment*

### 23.1 Scope it first

Write down, before you start: which app and build, which platforms, which device and OS versions, which flows are in scope, and what you're *not* looking at. Ten minutes of scoping saves you from a report that's impossible to interpret later.

Pick a **testing profile** to aim at. OWASP's profiles (MAS-L1, MAS-L2, MAS-R, and MAS-P) each encode an attacker model, which is what makes them useful for scoping; §3.2 has the table. Profiles combine: a banking app is typically **L2+P+R**, a news app **L1+P**. A point-of-sale app is closer to the bank *(reasoned)*, and §35.6 lists what to test on it. Setting the profile first stops you from writing up a missing anti-debugging control on a content app that never needed one.

> **In practice:** the MASTG doesn't yet have a test for every MASWE (Chapter 27). When a profile requires a weakness that has no test, OWASP's own guidance is to work from the weakness's *Modes of Introduction*, the section of each MASWE page that lists how the weakness gets into an app. Borrow the structure of a related test and, if you build a reliable procedure, contribute it back.

### 23.2 Work the standard, not your instincts

Take the MASWE catalog in Chapter 27 (seventy-eight weaknesses) and go down it, marking each **yes**, **no**, or **not applicable** for your app. For each *yes*, find the matching MASTG test and run it. The table's **Where** column names the places in this book that teach the weakness.

This is slower than exploring freely, and much better, for two reasons. You cover the things you'd never have thought of, and your output maps to a standard someone else recognizes.

Each MASTG test page tells you what to look for, which tools to use, how to reproduce it on each platform, and what a passing implementation looks like. Build the page URL from the platform, the MASVS category, and the test ID:

`https://mas.owasp.org/MASTG/tests/android/MASVS-STORAGE/MASTG-TEST-0207/`

Check that the page is not deprecated first; Chapter 28 explains the banners.

**Start from a masaudit report.** A scanner can give you a first pass. Run masaudit (§22.1) before you start the catalog, then take each finding in `SECURITY-AUDIT.md` through these steps:

1. **Confirm it.** Open the file and line it names. Scanners misread code: in masaudit 0.7.0's own [benchmark on 16 apps it wasn't tuned on](https://github.com/hossam9k/masaudit/blob/main/docs/benchmark.md), 29% of the sampled app-code findings were false alarms. The *Check by hand* section holds the rules most often wrong.
2. **Learn why it matters.** Follow the finding's **Book** link to the section that explains the weakness.
3. **Mark the catalog row.** Most findings list a MASWE ID under **IDs**. Mark that weakness *yes* in your list. A finding with no MASWE ID, such as most CI findings, still goes in your report.
4. **Prove it on the built app.** If the finding also lists a `MASTG-TEST` ID, run that test. masaudit reads source code; the test shows what users receive.
5. **Fix it, then scan again.** The finding should be gone. Rerun the MASTG test too, and record the result (§23.5).

The *Checked, nothing found* section is not a list of *no* answers. It means a rule found no match in your source. masaudit's rules touch 52 of the 78 weaknesses, and no scanner of source code can see your server, your business logic, or how the app behaves at runtime. So you still walk every row.

### 23.3 Rate what you find

Severity combines likelihood and impact, and you need to reason about both.

For **impact**, ask what an attacker gains. An attacker reading their own cached data is not the same as one reading another user's account, and neither is the same as one moving money.

For **likelihood**, ask what the attack requires. Something exploitable remotely with no special access is far more likely than something requiring a rooted device and physical possession. "Requires root" is a real mitigating factor. Stating it honestly builds trust, and so does refusing to use it to dismiss a finding that matters.

Be consistent, and be prepared to defend each rating. Readers ignore a report in which everything is critical.

#### Use a scoring system, and use it honestly

Pick one scale and apply it to every finding so your ratings are comparable. The current standard is **CVSS v4.0**, published in November 2023 by FIRST (the Forum of Incident Response and Security Teams) and still the current version in December 2026. Two of its metrics fit mobile findings closely, so learn them by name:

- **Attack Vector (AV).** `Network` for anything reachable over the internet; `Adjacent` for same-network attacks; `Local` for something needing on-device code or a shell; **`Physical` (P)** for "the attacker must physically hold the device". The plaintext-token-on-disk finding is usually `AV:P` or `AV:L`, which is the mitigating factor you should state, not hide.
- **Attack Requirements (AT).** `Present` when the attack needs specific conditions, such as a rooted device or a race window. This is where "requires root" belongs.

CVSS v4.0 also separates **Vulnerable System** impact (`VC/VI/VA`) from **Subsequent System** impact (`SC/SI/SA`), that is, the app versus the backend or other systems it reaches. That split lets you express "reading this token lets the attacker act on the server".

> **Trap:** FIRST's [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) is explicit that a Base score measures *severity, not risk*. Treat it as a starting point; you're meant to enrich it with the Threat and Environmental metrics for your situation before you call something a priority. A High Base score on a finding that needs physical possession of an unlocked device is a number, not a decision. Record the full vector string (for example `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N`, which scores 5.1) so a reader can see your reasoning, not only the number.

If your organization already uses the OWASP Risk Rating methodology or an internal scale, use that: consistency matters more than the choice of scale, as long as everyone reads it the same way.

### 23.4 Write the report

Structure it so a reader can act:

**Scope and date.** What you tested, which build, which devices and OS versions. Without this, nobody can tell a few releases later whether the report still describes the app.

**Summary.** Three or four sentences: what you assessed, what the overall posture looks like, and the two or three things that matter most. Assume this is all a senior stakeholder reads, and write it accordingly.

**Findings.** For each one: a clear title, the MASVS control and MASWE weakness, severity, reproduction steps precise enough that someone else gets the same result, evidence, and **impact in business terms.**

That last part is what gets work funded. Compare:

> *Token stored in plaintext in SharedPreferences.*

with:

> *An attacker who can get root on the phone (with a root exploit, or because the user has rooted it) can extract a session token that remains valid for 90 days and is not bound to the device, allowing full account access from the attacker's own machine with no further interaction from the user.*

Both describe one bug. Only one of them gets prioritized.

**What held.** List the controls you tested that worked. It feels counterintuitive, but it's what makes your report credible. "Pinning held against objection's standard bypass and required a custom Frida script" tells a reader you understand the difference between a tool's output and an assessment.

**Remediations.** Specific, with before and after where you can. Link the relevant `MASTG-BEST` practice so the developer has the pattern, not only the problem.

**Residual risk.** What you're accepting and why. Senior reviewers read this section first, because it shows whether you understand trade-offs or merely found things.

#### A worked finding

Here is the token example written up in full, as one entry in a report. *(illustrative)*

**F-03: Refresh token stored in plaintext in SharedPreferences**

- **Maps to:** `MASVS-STORAGE-1`; `MASWE-0001` (Sensitive Data Stored Unencrypted in Private Storage); tested with `MASTG-TEST-0287` and `MASTG-TEST-0207`.
- **Build and scope:** `com.example.app` 4.12.0 (build 4120), release variant, Android 17 AOSP emulator image with `adb root`.
- **Severity:** `CVSS:4.0/AV:P/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:N`, Base score 5.8 (Medium).

| Metric | Value | Why |
|---|---|---|
| Attack Vector | `P` Physical | The path I reproduced needs the phone in hand. Malware on a phone the user has rooted is the other path; it scores `AV:L` and 7.0 (High). If you model the malware as already holding root, CVSS puts that in `PR:H`, not `AT:P` (`AV:L/AT:N/PR:H` scores 8.2). Say which model you scored |
| Attack Complexity | `L` Low | Once the file is readable, nothing else stands in the way: no key to recover, no race |
| Attack Requirements | `P` Present | The device must be rooted, or the attacker needs a root exploit for it |
| Privileges Required | `N` None | The attacker needs no account of their own |
| User Interaction | `N` None | The victim does nothing |
| VC / VI / VA | `H` / `N` / `N` | The token and the cached profile on the device are disclosed; nothing on the device is changed or disabled |
| SC / SI / SA | `H` / `H` / `N` | The token works against the backend: the attacker reads the whole account and can act as the user. Availability is untouched |

**Reproduction.**

1. Install the release build on the emulator and sign in as test user `qa-07`.
2. Run `adb root`, then `adb shell cat /data/data/com.example.app/shared_prefs/auth_prefs.xml`. The `refresh_token` value is in plaintext.
3. On a different machine, send that token to the refresh endpoint (`POST /oauth/token`, `grant_type=refresh_token`). A new access token comes back, and `GET /v1/me` returns the account.

**Evidence.** `[screenshot: auth_prefs.xml with the token redacted after the first 6 characters]` · `[HTTP log: the refresh request from the second machine and its 200 response]`

**Impact.** Anyone who can get root on the phone, either with the phone in hand and a root exploit or as malware on a phone the user has rooted, gets a credential that stays valid for 90 days and is not bound to the device. From their own machine they can read the account and act as the user, and the user sees nothing. Logging out on the phone does not help, because the server never revokes the refresh token.

**Remediation.** Encrypt the token with a key held in Android Keystore before writing it (§6.6; [`MASTG-BEST-0050`](https://mas.owasp.org/MASTG/best-practices/MASTG-BEST-0050/)), keep the access token in memory only, and revoke the refresh token on the server at logout. The fix that changes the severity is on the server: bind the token to a device key with DPoP (Demonstrating Proof of Possession, §12.6) and rotate it on every use, so a copied token is useless on its own.

**What held.** The access token was not written to disk, and nothing sensitive appeared in `logcat`.

**Retest record.**

| Date | Build | Test | Result |
|---|---|---|---|
| 2026-09-01 | 4.12.0 (4120) | `MASTG-TEST-0287` | Fail: token in plaintext |
| 2026-09-22 | 4.13.0 (4131) | `MASTG-TEST-0287`, repro step 3 | Pass: value is ciphertext; a copied token is rejected (`401`) |

### 23.5 Getting it fixed

A report nobody acts on was a waste of a week. Two things help.

**Turn findings into tickets** yourself, with owners, rather than handing over a document and hoping. Include the reproduction steps in the ticket so the developer doesn't have to open the report.

**Retest and record it.** A finding isn't closed because someone pushed a commit; it's closed because you ran the test again and it passed. Note the date and the build. That retest history is what turns an assessment into a security program.

### 23.6 Make it a habit

An annual assessment finds a year of accumulated problems at the worst possible moment. Instead:

Pick **one MASWE weakness a week.** Find the matching test. Run it against your app. Write down the result. After a year of that you've covered most of the catalog (it has 78 entries, and some won't apply to your app), built the skill, and produced a documented history. You also become the person the team asks.

It also earns you a specific claim. Not "I know which controls to specify", but: **"I attacked my own app, here is what I found, here is what I changed, and here is what I decided to accept."** Interviewers and reviewers can tell those two claims apart within two questions.

**Key takeaways**

- Scope and profile before you touch a tool; the profile's attacker model tells you what "done" means.
- Walk the MASWE catalog rather than your instincts; it covers what you'd never think of and maps to a standard others recognize.
- Score with one honest scale (CVSS v4.0), and remember it measures severity, not risk.
- A finding is closed when a retest passes on a named build, not when a commit lands.

**Try it**

1. Scope a one-page assessment of your own app: build, platforms, devices, in-scope flows, and the MAS profile you're aiming at.
2. Take three MASWE weaknesses, run their tests, and write each finding with impact in business terms and a full CVSS v4.0 vector.
3. Turn one finding into a ticket with an owner, reproduction steps, and the linked `MASTG-BEST` fix.

---

## Chapter 24: When something goes wrong

Every other chapter is about prevention. This one is about the day prevention fails. That day does arrive, and mobile has specific constraints that make it different from a server incident. By the end of the chapter, you'll know which actions work without an app release and what to prepare before you need them.

### 24.1 The constraint that shapes everything

Mobile incident response differs from server incident response for one reason, and everything else follows from it.

**You cannot patch a mobile app quickly.** A server fix deploys in minutes. A mobile fix needs a build, a store review, and then *users choosing to update*. A meaningful share of your install base won't update for weeks, or ever.

So mobile incident response leans on things you can change *without* a release:

**Server-side mitigation.** Reject the vulnerable request pattern, tighten validation, revoke credentials, or disable an endpoint. This is almost always your fastest lever, and often enough on its own.

**Feature flags and remote configuration.** If you can turn the affected feature off remotely, you can stop the damage in minutes. This is why remote kill switches are a security capability and not only a product one, and why Chapter 8 asks for one on pinning specifically.

**Forced update.** `MASVS-CODE-2` and `MASWE-0043` (Enforced Updating Not Implemented) exist for this moment. If your app checks a minimum version from the server and blocks older builds, you can force users onto the fix. If you don't, build one before you need it: during an incident is a bad time to discover you can't.

Here are the levers side by side. The last column is the point: every fast lever has to exist before the incident.

| Lever | Time to effect | Needs a release? | Prerequisite |
|---|---|---|---|
| Server-side block or revocation | Minutes | No | Your backend can reject the pattern, the credential, or the endpoint |
| Real-time Remote Config (`addOnConfigUpdateListener`) | Seconds, on devices with the app in the foreground; others on their next foreground | No | The flag shipped in an earlier build, the update listener calls `activate()`, and the code reads the flag on the next request |
| Remote Config with the default fetch | Up to 12 hours (the default minimum fetch interval) | No | As above; not an incident tool on its own (§24.4) |
| Expedited review plus forced update | Days | Yes | A minimum-version check shipped in an earlier build (`MASWE-0043`) |
| App Store phased release | Seven days to reach all users with automatic updates on (1% to 100%), unless you release to all; anyone can update manually at once | Yes | None, but turn it off for an urgent fix |

### 24.2 Prepare before you need it

Prepare four things. None takes long, and all are painful to arrange under pressure:

**Know who to call.** Who decides to disable a feature? Who talks to the regulator? Who approves an emergency release? Write down names, not roles. Outsiders need an address too: §24.6.

**Know what your logs contain.** During an incident you need to answer "who was affected and when," and you can only answer it from data you were already collecting. Log security decisions with enough context to investigate, but, as Chapter 12 explains, never the secrets themselves.

**Have a rotation runbook.** List which credentials exist, where they live, and how to rotate each one. The secret classification from §15.2 gives you the starting list.

**Know your notification obligations.** Two EU deadlines catch many mobile teams:

- **GDPR Article 33.** If you process personal data of people in the EU, you must notify your supervisory authority of a personal data breach within **72 hours** of becoming aware of it, where feasible.
- **Cyber Resilience Act (CRA).** This EU law covers commercial digital products, mobile apps included. Since 11 September 2026, you must send an early warning within **24 hours** of learning that attackers are actively exploiting a vulnerability in your product, or that a severe incident affects its security ([European Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)).

Both clocks start before you finish understanding the problem, which is why you find out your obligations now rather than during the incident. Other jurisdictions and sectors set their own deadlines. §30.1 covers who each law applies to.

### 24.3 The sequence

Five steps, in this order. The ordering matters more than the detail.

```mermaid
flowchart TB
    A["<b>1. Contain</b> (minutes)<br/>Revoke the leaked token,<br/>turn the feature off<br/>by remote flag"]
    B["<b>2. Assess</b><br/>Read the server logs:<br/>which users, which app<br/>versions, since when"]
    C["<b>3. Notify</b> (legal deadline)<br/>Tell the regulator<br/>and the affected users"]
    D["<b>4. Fix</b><br/>Patch the server (minutes),<br/>then ship and force<br/>an app update (days)"]
    E["<b>5. Learn</b><br/>Hold a blameless review,<br/>then change the process"]
    A --> B --> C --> D --> E
```

*Figure 38: Incident response in order: contain, assess, notify, fix, learn*

**Contain.** Stop the damage from growing. Revoke the leaked credential, disable the endpoint, or turn off the feature. Resist the urge to investigate first: containment is cheap and reversible; a widening breach is not.

**Assess.** Establish what was accessed, by whom, how many users, and over what window. Treat early numbers with care: the first estimate is usually wrong, and it's the one that ends up in the notification.

**Notify.** Follow your legal obligations (§24.2) and tell your users the truth. Vagueness reads as concealment and costs more trust than the incident did.

**Fix.** Fix server-side first, because it's fast. Then ship the client fix, with a forced update if warranted.

**Learn.** A blameless post-mortem: what happened, why the control that should have caught it didn't, and what changes. The output is a change to your process, not a person to blame. In teams that blame individuals, people stop reporting problems early, and early reports are the thing you can't afford to lose.

### 24.4 The specific mobile cases

Here are the six scenarios you're most likely to meet, and what each one demands.

**A signing key is compromised.** The split-key model decides how bad this is. With Play App Signing, Google holds the app signing key and you hold only an *upload* key. If the upload key is lost or stolen, create a new one and submit an **upload key reset** in the Play Console (**Protected with Play → Play Store protection → Manage Play app signing**). Google keeps signing the APKs it delivers with the app signing key, which was never exposed, so the attacker can't ship updates as you.

If the *app signing key* itself is compromised, Play offers an **app signing key upgrade** (once per year). What enforces the new key depends on the device:

| Device | Who enforces the new key |
|---|---|
| Android 17 (API 37) and later | The platform, through APK Signature Scheme v3.2. It enforces a quantum-ready hybrid key: a classical RSA-4096 key plus a post-quantum ML-DSA-65 key |
| Android 13–16 | The platform, through v3.1. It enforces your latest *classical* key |
| Android 7–12 | Not the platform. Google Play Protect checks that updates carry your latest classical key, unless the user has turned Play Protect off |

After an upgrade you have **two** new certificate fingerprints, classical and post-quantum. Register both wherever you registered the old one: API providers, `assetlinks.json`, and any server-side check of the signing certificate.

On iOS, revoking a compromised distribution certificate does **not** break apps already live on the App Store. [Apple's certificate documentation](https://developer.apple.com/help/account/certificates/certificates-overview) is explicit that existing apps are unaffected, provided your Apple Developer Program membership is still valid. You can't ship new builds with the revoked certificate until you issue a new one. The same page adds two caveats: builds you uploaded but haven't yet submitted for review may be marked Invalid Binary, and for in-house (Enterprise) apps revocation works the other way, because users can no longer run them. On either platform, make the split-key argument before the incident, not during it (§15.6).

**A secret leaked in your app package.** Rotate it immediately and treat it as public: anyone can extract a secret from a shipped binary, as experiment one in §22.3 shows. Then find out why it was in the package, because that's where the real fix lies. The leak is a symptom: someone didn't apply §15.2's classification.

**Your backend's database is open.** Someone tells you that anyone can read your users' records without signing in. This happens when an app talks directly to a cloud database or file store, such as Firebase, and the access rules were left open after development. The project ID ships inside your app, so it hides nothing: Firebase warns that with open rules, anyone who guesses it can [steal, modify, or delete the data](https://firebase.google.com/docs/rules/insecure-rules). Don't spend the first hour rotating the Firebase API key. It [identifies your project and isn't a secret](https://firebase.google.com/support/guides/security-checklist). The access rules are what protects the data.

1. **Close the rules now.** Deploy rules that deny everything (`allow read, write: if false;`), or allow only the record's owner if you have tested rules ready. This needs no app release. Firestore rules can take [up to 10 minutes](https://firebase.google.com/docs/firestore/security/get-started) to reach every active listener. Features that read the database directly will fail until you deploy correct rules. Your own server keeps working, because the server libraries bypass these rules.
2. **Withdraw file links too.** A Firebase Storage download URL doesn't expire, and [anyone who has it can open the file](https://firebase.google.com/docs/storage/admin/start). Closing the rules may not stop links already copied *(reasoned)*, so revoke their tokens for sensitive files.
3. **Find out who read what, and expect a gap.** Google Cloud's logs of data reads, called Data Access audit logs, are [off by default](https://cloud.google.com/logging/docs/audit) for Firestore and Cloud Storage. If yours were off, you can't show that nobody read the data, so treat all of it as exposed *(reasoned)*. If writing was open too, check for changed and planted records. Turn the logs on before the next incident.
4. **Write rules per owner.** "Signed in" is not enough: `if request.auth != null` lets every user read every other user's data. Compare `request.auth.uid` with the record's owner, and test the rules in the [local emulator](https://firebase.google.com/docs/rules/unit-tests) on every change.

App Check (§10.6) makes it harder to call Firebase from outside your app, but it doesn't decide *whose* data a caller may read. The same mistake exists elsewhere under other names: a public Amazon S3 bucket ([Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) overrides it), or a Supabase table without [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).

To check your own project, request a private Firestore document without signing in: `curl "https://firestore.googleapis.com/v1/projects/YOUR_PROJECT_ID/databases/(default)/documents/COLLECTION/DOCUMENT"`. **Pass:** a permission error. **Fail:** the document. Check the project ID first, because a mistyped one also returns a permission error.

**Certificate pinning broke.** Users can't connect. Use your kill switch, a remote config flag that disables pinning without a release. Firebase Remote Config's default minimum fetch interval is 12 hours, so a switch that relies only on the next scheduled fetch is not an incident tool. Use real-time Remote Config (`addOnConfigUpdateListener`) or an equivalent so devices pick up the change in seconds. Three details decide whether that works:

- **Foreground only.** The real-time listener runs only while the app is in the foreground, so backgrounded devices get the change when they next come to the foreground.
- **Activation.** The listener only fetches. Call `activate()` in it, or the new value never takes effect.
- **When the flag is read.** Read it on the *next request*, not only at app launch.

If you have no kill switch, you're shipping an emergency release and waiting for review, which is the outage risk that pinning's critics raise in Chapter 8.

**A vulnerable dependency lands in a shipped version.** Mitigate server-side if you can, ship the update, and consider a forced update if the exploit is remote and unauthenticated. Remember that a store rollout is not instant: an App Store phased release reaches users with automatic updates over seven days (and you can pause it for up to 30 days in total). Anyone can update manually at any time, so motivated users have the fix on day one, but most users do not. So for anything urgent, either turn off phased release or lean on the server-side mitigation until adoption catches up.

**A cloned version of your app appears.** File a store takedown: Apple and Google both run reporting channels for infringing or impersonating apps. Then check whether attestation would have stopped the clone reaching your API in the first place. Often it would: a clone cannot produce a valid Play Integrity or App Attest token for *your* app, so a backend that requires one rejects it regardless of what is on the stores (Chapter 9).

### 24.5 The uncomfortable value of an incident

An incident gives you organizational attention you can't otherwise get. The security work that was deprioritized for two quarters becomes fundable in a week.

Use it well and use it honestly: bring the plan you already wrote, name the controls that would have prevented this specific event, and don't stretch the ask to unrelated wishes. Credibility spent well here lasts for years. Credibility spent on an inflated ask doesn't come back.

### 24.6 How outsiders report a vulnerability to you

A stranger finds that your app accepts any TLS certificate. They want to tell you, not attack you. Your website offers a sales form, a support chatbot, and a store listing with a support address. They try support, get an automated reply, and give up, or publish. §24.7 shows a company where the support system closed exactly such a report.

This section gives you four things: an address, a policy, an owner, and a first reply. Together they take about a day *(estimate)*.

**1. Publish an address: `security.txt`.** This is a small text file at a fixed location, defined by [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116.txt), so people and tools know where to look. Serve it over HTTPS as `text/plain`, at `/.well-known/security.txt`:

```text
Contact: mailto:security@example.com
Contact: https://example.com/security/report
Expires: 2027-11-30T00:00:00Z
Policy: https://example.com/security/policy
Preferred-Languages: en, es
Canonical: https://example.com/.well-known/security.txt
```

`Contact` and `Expires` are required. Use a shared mailbox, not one person's address. Keep `Expires` less than a year ahead, as the RFC recommends, and put the renewal in the team calendar. The file covers only the exact domain that serves it, not its subdomains, so publish it on your main site *and* your API domain. Add the same address to your store listing and your app's About screen.

**2. Publish a one-page policy.** It tells a researcher what they may test and what happens next. The key paragraph is the **safe harbor**: your promise not to take legal action against someone who follows the rules. Without it, a careful person may stay silent. This sample follows the structure of the US cybersecurity agency's [public template](https://www.cisa.gov/vulnerability-disclosure-policy-template). Have a lawyer read your version before you publish it.

```text
Reporting a security problem in Example App

In scope: the Example app for Android and iOS (current store version),
and api.example.com.
Out of scope: our suppliers' systems, denial-of-service tests,
social engineering, and physical attacks.

Rules
- Use your own test accounts.
- If you see another person's data, stop, don't keep it, and tell us.
- Go no further than you need to show that the problem exists.
- Give us 90 days to fix it before you publish. Ask us if you want
  to publish sooner.

Safe harbor
If you follow this policy in good faith, we consider your research
authorized. We won't take or support legal action against you for it.
If someone else does, we'll state that you had our authorization.

What to send: app version, device, steps to reproduce, and impact.
If you think attackers already use it, write URGENT in the subject.
Send it to security@example.com. You may stay anonymous.

What we do: reply within 3 business days, tell you whether we
confirmed the problem, and update you every 2 weeks until it's fixed.
We don't pay rewards. With your permission, we'll credit you.
```

Promise only what you can keep. You also can't authorize tests on systems you don't own, such as your cloud provider's or your payment provider's, so keep them out of scope.

**3. Name an owner and set the times.** **Triage** means deciding whether a report is real and how urgent it is. Name one engineer per week and a deputy. These targets are a starting point *(reasoned)*:

| When | Who | What |
|---|---|---|
| Same day, weekends included | On-call engineer | Read it. Is anyone using this against users now? If so, start §24.3 |
| 3 business days | Triage engineer | Send a personal first reply |
| 5 business days | Triage engineer | Reproduce it, rate it, open a private ticket |
| Every 2 weeks | Triage engineer | Update the reporter until the fix ships |
| When users have the fix | Product owner | Agree the publication date and the credit |

**4. Send a first reply that a person wrote.** It needs no verdict yet:

```text
Thank you for your report. I'm Sam, and I'm handling it as case 2027-014.
I haven't confirmed the problem yet. I'll write again by Thursday.
One question: have you seen signs that anyone is already using this?
```

**That last question protects your legal deadline.** The EU Cyber Resilience Act (CRA) starts a 24-hour clock when you become aware that a vulnerability in your product is *actively exploited*: there is reliable evidence that a malicious actor has used it ([Regulation (EU) 2024/2847](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847), Articles 3 and 14). A researcher's careful test doesn't start it *(reasoned)*. A report that says "I found this in an attack on a customer" may. A mailbox that nobody reads on Saturday can use up the whole period, so record when each report arrived and who read it.

The CRA also makes this section a duty. From 11 December 2027, manufacturers must "put in place and enforce a policy on coordinated vulnerability disclosure" and provide a contact address for reports (Annex I, Part II, points 5 and 6). *Coordinated disclosure* means the finder tells you first, and details become public after you've had time to fix them. §30.1 covers who the CRA applies to.

**Bug bounties come later, if at all.** A bug bounty pays people for valid reports. It brings more testers, and also more duplicate and low-quality reports that someone must answer *(reasoned)*. Start with the unpaid policy above. Consider paying once you meet your reply times and have fixed what your own tests find (Chapter 23).

**How it fails.** Three ways are common *(reasoned)*. The mailbox belongs to someone who has left. The `Expires` date passes, and the RFC tells readers not to use stale data. Or a lawyer sends the first reply as a threat, and the next finder publishes without telling you.

**Verify it**

```bash
curl -si https://example.com/.well-known/security.txt
```

**Pass:** status 200, `Content-Type: text/plain`, at least one `Contact`, and exactly one `Expires` date in the future. **Fail:** anything else, including your site's HTML "not found" page. Then send a test report on a Friday evening from an outside address. **Pass:** a named person has read it the same day.

### 24.7 One real incident, step by step

In December 2012 a security researcher told Fandango, a US movie-ticket company, that its iOS app didn't check TLS certificates. The app sent card numbers and passwords, so an attacker on the same public Wi-Fi could have read them. The message went through the customer service form. It contained the word "password," so the system answered with password-reset instructions and marked the case "resolved."

The case is old, but official documents describe it in detail. The facts below come from two US Federal Trade Commission (FTC) documents, both PDFs: the [complaint](https://www.ftc.gov/system/files/documents/cases/140819fandangocmpt.pdf) and the [final order](https://www.ftc.gov/system/files/documents/cases/140819fandangodo.pdf). The complaint is the regulator's account. Fandango settled and neither admitted nor denied the allegations. What I conclude from them is marked *(reasoned)*.

| Date | What the FTC says happened |
|---|---|
| March 2009 | The iOS app launches. It overrides the iOS default that validates certificates |
| From 2011 | Fandango commissions security audits. They cover only attackers who have the device or the decompiled code, not network traffic |
| December 2012 | The researcher's report is closed as a password reset |
| Later (date not given) | FTC staff contact the company |
| Within three weeks of that contact | Updates restore certificate validation. The complaint dates the end of the flaw to March 2013 |
| 13 August 2014 | The FTC issues its final order |

Now take the five steps from §24.3.

**1. Contain.** The complaint describes no containment before the update. The flaw was in the app, so no server change could make it check certificates. The remaining lever was to stop the sensitive traffic: a remote flag that turns off card entry and login in the app and sends people to the website *(reasoned)*. That flag has to ship before the incident (§24.1).

**2. Assess.** After the FTC's contact, Fandango tested the app and confirmed the flaw. It also found the same flaw in a second ticketing app that it had built and hosted for another company. That is the step to copy: when you confirm a flaw, search every app that shares the code. The complaint says the app had been downloaded more than 18.5 million times. It says attackers *could have* intercepted data, not that anyone did. It also says that neither the user nor the service could feasibly detect such an attack, so server logs wouldn't have answered "who was affected?"

**3. Notify.** Neither document says whether users were told. Under today's EU rules, a flaw with no evidence of exploitation wouldn't start the CRA's 24-hour clock *(reasoned)*. Record that decision and the evidence behind it, because the answer changes the moment evidence appears (§24.6).

**4. Fix.** Both apps went back to the iOS default settings. The FTC says the flaw could have been prevented "at virtually no cost" by using those defaults. The update came within three weeks of the regulator's contact. By the complaint's dates, that was about three months after the researcher's report (December 2012 to March 2013). Installed copies stayed exposed until each user updated, which is why a forced update matters (§24.1) *(reasoned)*.

**5. Learn.** The order requires a documented security program with a named person accountable for it, and an outside assessment every two years for 20 years. The program must cover how the company reviews and responds to vulnerability reports from third parties.

I take three lessons from it *(reasoned)*:

- **A report needs its own route.** The warning arrived, was free, and was correct. A keyword rule closed it. §24.6 is the fix.
- **An audit answers only the question you ask.** The audits looked at the code on the device, not the connection. Ask for both, and read the scope before you read the result.
- **One cheap test would have found it.** Put the proxy from §22.3 (experiment four) in front of your app, but *don't* install its certificate on the device. Every connection must fail.

**Key takeaways**

- You cannot patch mobile fast, so your fastest levers are server-side mitigation and remote kill switches. Build them before you need them.
- Contain first, then assess, notify, fix, and learn. Containment is cheap; a widening breach is not.
- Prepare the four things that hurt to arrange under pressure: who to call, what your logs hold, a rotation runbook, and your notification clocks (GDPR: 72 hours; CRA: 24 hours).
- The split-key signing model and app attestation turn two of the worst incidents (stolen signing key, cloned app) into manageable ones.
- Give outsiders an address (`security.txt`), a one-page policy with a safe harbor, and a person who answers. A report lost in support is a free warning you never received.

**Try it**

1. Write your incident one-pager now: names (not roles) for who disables a feature, who talks to the regulator, and who approves an emergency release.
2. Confirm you have a remote kill switch that takes effect within minutes, not at the next 12-hour config fetch, and test flipping it in staging.
3. Check your Play upload-key reset path and iOS certificate situation before you need them, so key rotation is a runbook step and not a discovery.
4. Send your own support form this message: "Your app accepts invalid certificates, and I can read the password." See who receives it, and when.

---

## Chapter 25: Reference — testing method at a glance

This is the one-page version of Chapters 22 and 23, for the day you sit down to test. Do the steps in order on your own app; each one informs the next.

- [ ] **1. Strings.** Build a release artifact and run `strings` over it. Write down everything sensitive you find, even if you were sure the build was clean.
- [ ] **2. Decompile.** Open it in JADX. Find the API endpoints and one security decision, and estimate how long it would take to change that decision and repackage.
- [ ] **3. Storage.** Install on a rooted device or emulator. Look for plaintext tokens, cached personal data, and log files in app storage.
- [ ] **4. Traffic.** Put a proxy in front of it, with the proxy CA trusted through `base-config`. Can you read the traffic? Do the pinned hosts fail?
- [ ] **5. Hooks.** Attach Frida. Bypass your own root detection, your pinning, and your biometric callback. Note how long each took.
- [ ] **6. Replay.** Send a valid authenticated request from a different device. What stops you?
- [ ] **7. Write it up.** Scope and date, findings with business impact, what held, remediations, residual risk.

| Step | Where it is taught |
|---|---|
| 1. Strings | §22.3, experiment one; Chapter 1's Try it; scan the repository history too (`trufflehog`, GitGuardian): §15.2 |
| 2. Decompile | §22.1 (JADX), §22.3 experiment two; why it matters: Chapter 14 |
| 3. Storage | §22.3 experiment three; what should be there: Chapter 6 |
| 4. Traffic | §22.1 (getting a proxy CA trusted), §22.3 experiment four, §8.10 *Verify it* |
| 5. Hooks | §22.1 (Frida, objection), §22.3 experiment five; biometric binding: Chapter 11 |
| 6. Replay | §12.4 |
| 7. Write it up | §23.3 (rating), §23.4 (the report and a worked finding), §23.5 (tickets and retest) |

**Key takeaways**

- The order matters: each step tells you where to look in the next.
- Every tool in the checklist is free, and each does one job: read the binary, decompile, inspect storage, intercept, hook.
- "What held" and "residual risk" are what make a findings document read like an assessment rather than a tool dump.

**Try it**

1. Run the checklist end to end on your own app, timing how long each bypass takes.
2. Write the findings up with a "what held" section and a residual-risk section, then have a colleague try to reproduce one finding from your steps alone.

---
