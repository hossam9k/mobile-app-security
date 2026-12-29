<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.png">
  <img src="assets/cover.png" width="100%" alt="Cover of Mobile Application Security, a study book for engineers by Hossam Atef: why each protection works, and when it isn't worth adding. Five layers of a phone app: screens and links, tamper checks, identity, network, and stored data. For Android, iOS, Kotlin Multiplatform, React Native, Flutter and point of sale.">
</picture>

# Mobile Application Security — A Study Book for Engineers

Learn how to secure Android, iOS, Kotlin Multiplatform, React Native, and Flutter apps, including point-of-sale apps, and why each protection works. The book is free, checked against primary sources, and open about what it hasn't tested.

**You don't need a security background.** If you build mobile apps, you can read this. The book explains each term where it first appears, and the [glossary](book/12-verification.md#glossary) has all 325.

**Current to December 2026:** Android 17, iOS 27, and the three OWASP Mobile Application Security (MAS) projects: MASVS v2.1.0 (what must be true), MASWE v1.0.0 (what goes wrong), and MASTG v2.0.0 (how to check).

## Start here

| You want to | Go to | Time |
|---|---|---|
| Learn mobile security from the beginning | [Start here](book/start-here.md), then Parts 0 to 3 in order | About a week of evenings |
| Check your own app now | Run [masaudit](#check-your-app-with-masaudit), then read the sections it links to | Minutes for the scan |
| Add one control, such as pinning or biometrics | That control's chapter. Each stands alone, and most end with code and a **Verify it** test | One chapter |
| Prepare for an interview or a design review | The [cheat sheet](CHEATSHEET.md), then [Part 10](book/10-questions-and-answers.md) | 20 minutes, then as long as you have |
| Audit an app | [Part 8](book/08-practice.md), with the catalogs in [Part 9](book/09-the-catalogues.md) | A working reference |
| Decide whether to fund the work | [Part 11](book/11-making-the-case-and-running-the-programme.md). Its first page is an executive summary | 5 minutes for the summary |

**Read it offline:** the whole book as a [PDF](dist/Mobile-Application-Security.pdf) or [one Markdown file](dist/Mobile-Application-Security-single-file.md), and the [cheat sheet as a PDF](dist/Mobile-Security-Cheat-Sheet.pdf).

---

## What's inside

| Part | What it covers | Words |
|---|---|---|
| [Start here](book/start-here.md) | What you'll learn, how to read the book, and its conventions and confidence markers | 2,000 |
| [0 — Foundations](book/00-foundations.md) | Vocabulary, reading OWASP IDs, the cryptography you need, OAuth and PKCE on mobile, platform guarantees, threat modeling, and asset classification | 11,700 |
| [1 — Understanding the threat](book/01-understanding-the-threat.md) | What an attacker can do, who attacks you and which controls work against whom, the economics, and how the OWASP MAS standard fits together | 5,700 |
| [2 — Data at rest](book/02-data-at-rest.md) | Keystore and Keychain internals, key attestation with server-side verification, choosing storage after `EncryptedSharedPreferences`, the leaks that aren't about encryption, database encryption, and what to do when a key is lost | 15,100 |
| [3 — Data in transit](book/03-data-in-transit.md) | TLS and what's changing (Certificate Transparency, Encrypted Client Hello, and 47-day certificates), the certificate pinning debate, static versus dynamic pinning, tested implementations, and troubleshooting | 14,100 |
| [4 — Proving who is calling](book/04-proving-who-is-calling.md) | Play Integrity, App Attest (client and server), biometrics that a hooking tool can't bypass, passkeys, account recovery, the backend as arbiter, DPoP (proof-of-possession tokens), purchases, and sign-out | 16,800 |
| [5 — Resilience](book/05-resilience.md) | How reverse engineering works, obfuscation and tamper detection, and detection code that reports instead of blocking | 6,500 |
| [6 — The build and release pipeline](book/06-the-build-and-release-pipeline.md) | Why continuous integration (CI) is now the target (tj-actions, TanStack, and more), secrets, workflow hardening, build provenance, signing keys, build configuration, and AI coding agents in your repository | 10,000 |
| [7 — Platform surfaces](book/07-platform-surfaces-and-new-frontiers.md) | WebViews, inter-process communication (IPC) and deep links, fraud on the user's own device, push notifications, permissions and privacy, children's data, input validation, AI features and agents (OWASP Top 10 for LLM Applications 2026), Kotlin Multiplatform, React Native and Flutter, and point-of-sale apps | 30,400 |
| [8 — Practice](book/08-practice.md) | Build a test lab, run an assessment (starting from a masaudit report if you like), write a finding scored with CVSS v4.0, handle an incident, give outsiders a way to report a vulnerability, and work from a one-page checklist | 9,800 |
| [9 — The catalogs](book/09-the-catalogues.md) | All 24 MASVS controls verbatim, all 78 MASWE weaknesses and where the book covers each, the MASTG tests worth knowing, and platform security defaults by version | 6,500 |
| [10 — Questions and answers](book/10-questions-and-answers.md) | 175 questions tagged by difficulty, plus design-review scenarios. Use them to test yourself | 21,100 |
| [11 — Making the case](book/11-making-the-case-and-running-the-programme.md) | Executive summary, business case, regulation (CRA, DORA, NIS2, the AI Act, PSD2, and PCI DSS), a phased plan, owners, and testable success criteria. **Written to stand alone** | 10,900 |
| [12 — Verification](book/12-verification.md) | What was checked and when, every correction, what remains uncertain, 373 sources, and a 325-term glossary | 24,600 |

---

## Check your app with masaudit

The book explains the weaknesses. [masaudit](https://github.com/hossam9k/masaudit), its free companion scanner, looks for them in your code. Run it in your project folder:

```bash
pipx run masaudit .
```

1. **It scans** the source and configuration of an Android, iOS, React Native, Kotlin Multiplatform, or Flutter project, offline.
2. **It scales the advice to your app.** A news app isn't told to do everything a bank must.
3. **It links each finding to the section of this book** that explains the weakness, so you learn the reason along with the fix.

A scanner reads code. It can't see your server, your business logic, or how the app behaves at runtime. [Part 8](book/08-practice.md) shows you how to check those yourself.

---

## Before you trust it

| | |
|---|---|
| **Claims are marked** | Any claim weaker than a primary source carries *(reported)*, *(estimate)*, *(reasoned)*, *(contested)*, or *(illustrative)* inline. An unmarked claim traces to a standards body, vendor documentation, or an official report |
| **Verify it blocks are mostly a test plan** | Each implementation section ends with a **Verify it** block. Most describe documented tool behavior and MASTG procedures and haven't been run. Where one was run, on an emulator or simulator, the chapter says so |
| **Two claims are untested; four have emulator or simulator evidence only** | [VERIFICATION.md](VERIFICATION.md) lists all six. None has been tested on a real phone yet, so your device result would be original research |
| **Errors are recorded, not hidden** | [Part 12](book/12-verification.md) lists every correction, including the ones found late: a deprecated API cited as current, an iOS pinning helper that hashed the wrong bytes, and an earlier "correction" that was itself wrong |
| **Each file says when it was checked** | Every part file carries `last_verified` and `volatility` in its frontmatter |

Full detail: [VERIFICATION.md](VERIFICATION.md).

---

## What makes this different

**It argues both sides where the industry disagrees.** Certificate pinning is the clearest example. Pinning means your app accepts only specific certificates or public keys for a server, not any certificate the device trusts. `MASVS-NETWORK-2` asks for identity pinning of endpoints you control, while OWASP's own [Pinning Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Pinning_Cheat_Sheet.html) says most apps should avoid pinning. Both come from OWASP, and both are current. [Chapter 8](book/03-data-in-transit.md) gives you both arguments and the question that decides it.

**It marks its own confidence.** Every claim that rests on less than a primary source carries a marker, and the untested claims are listed with what it would take to test them.

**It records its own errors.** [Part 12](book/12-verification.md) is the book's audit log. When an entry turns out to be wrong, it stays in the log, annotated as superseded.

**It is checked mechanically.** `scripts/check.py` verifies that every `§` and chapter reference resolves, every diagram carries a numbered caption, every code fence is tagged, Swift parses, and XML is well formed. If you run it locally with actionlint installed, it also lints the workflow YAML; with Node installed and `--mermaid`, it renders every Mermaid diagram. CI runs the reference, caption, fence, Swift, and XML checks on every pull request and every push to `main`. It fails if the single-file Markdown edition or a PDF in `dist/` is out of date.

---

## Corrections welcome, and the most useful ones

**Have a question about something in the book?** [Ask it in Discussions](https://github.com/hossam9k/mobile-app-security/discussions/categories/q-a).

To send a correction, use one of three issue templates, listed from most to least valuable:

1. **[Empirical result](.github/ISSUE_TEMPLATE/empirical-result.md)**: you tested one of the six claims that lack hardware evidence on a real phone. This is the most valuable contribution you can make. The result goes into the chapter with credit.
2. **[Deprecated API cited as current](.github/ISSUE_TEMPLATE/deprecated-api.md)**: MASTG v2.0.0 deprecated every v1 test in June 2026, and MASWE v1.0.0 renumbered every weakness in August 2026, so old IDs still turn up.
3. **[Stale figure](.github/ISSUE_TEMPLATE/stale-figure.md)**: each annual report replaces the last, and standards timelines move forward.

The items that change fastest are the certificate lifetime schedule, Play Integrity verdict behavior, App Attest signals after each WWDC, GitHub Actions security defaults, and MASTG releases. If you send a fix, follow [CONTRIBUTING.md](CONTRIBUTING.md) to build and check the book, and add a line to Part 12 with the date and what changed.

---

## License and attribution

This work is licensed under [Creative Commons Attribution-ShareAlike 4.0](LICENSE).

**Code samples are also MIT-0.** Every code block written for this book is offered under CC BY-SA 4.0 *or* [MIT No Attribution](LICENSE), at your choice, so you can paste a fix into any app, including a closed-source one, with no attribution or ShareAlike duty. The prose, and the OWASP text reproduced in Part 9, stay CC BY-SA.

**Portions adapted from OWASP material**, which is itself licensed CC BY-SA 4.0:

- [OWASP MASVS](https://mas.owasp.org/MASVS/): the 24 control statements and category structure reproduced in Part 9
- [OWASP MASWE](https://mas.owasp.org/MASWE/): the 78 weakness identifiers and titles reproduced in Part 9
- [OWASP MASTG](https://mas.owasp.org/): test, technique, and best-practice identifiers cited throughout

OWASP doesn't certify applications and doesn't endorse this book. The book cites and links platform documentation from Google and Apple but never reproduces it at length.
