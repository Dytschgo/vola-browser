# Vola Browser

**Fly through the web.**

Vola is an open-source browser project for phones and computers. We want pages to open quickly and tabs to use less memory. Deslop hides the parts of a feed you choose to skip. Mitayo remembers where you left off. Both come with the browser, and you decide which sites they can touch.

**Vola** (VOH-lah) is Italian for “Fly!” It comes from [*volare*](https://dictionary.cambridge.org/dictionary/italian-english/volare) in the [imperative](https://www.collinsdictionary.com/conjugation/italian/volare). Use **Vola** on the home screen, **Vola Browser** in listings and `vola-browser` as the project slug.

Local draft · 30 December 2026 · [Product specification and release criteria](spec.md)

## The first demo

Open YouTube on an Android phone. Switch on **Hide Shorts**. Scroll, open a regular video, go back, block a channel by touch and undo it. Close the browser and reopen it. The preference sticks, the video still plays and the signed-in session survives. Switch Deslop off and the original feed returns.

This tests the reason to install Vola. The proof can start in an existing browser. The product should eventually do all of this after **one install**, without developer settings or a second trip to an extension store.

Aim to prove this experience in five working days. Budget roughly **6–10 weeks in total for a private Android alpha** if the initial tests justify a fork. Windows is the desktop reference throughout. iOS gets an early compatibility test because it needs a separate WebKit integration.

## First five engineering days

| Day | Work | Evidence to keep |
| --- | --- | --- |
| 1 | Run Deslop 2.5.0 on Windows with extra video lookups off. Find an Android Brave build that can load a local extension, verify storage and record the browser version and flags. | Baseline video, test results, device and capability notes. |
| 2 | Add a small mobile YouTube test feed with ordinary cards, Shorts, a channel link and a card reused during scrolling. Implement just the Shorts switch. | The same enabled and disabled cases pass on desktop and mobile layouts. |
| 3 | Add touch controls for block and undo. Exercise navigation, backgrounding, restart and disabling the feature. | A screen recording of the first demo on a real phone, with synthetic or redacted data. |
| 4 | Manually test Google sign-in, playback, restart and sign-out with a test account. Compare load time and memory with unmodified Brave. Try the same Shorts rule in a WebKit test host if a Mac and iPhone are available. | A short results sheet distinguishing passed, failed and untested cases. |
| 5 | Review the failures. Compare the effort of enabling the tools in stock Brave with installing a browser that includes them. | A written decision on the next experiment, the Android integration route and any unverified iOS assumptions. |

**If the Android build blocks loading**, spend at most the first day on `brave://flags/#brave-android-extensions`. Continue with mobile fixtures in the desktop tests and estimate a minimal Android build from source. A desktop simulation cannot pass the phone milestone. [Brave's Android issue](https://github.com/brave/brave-browser/issues/59354) describes the flag and its initial limits.

## From demo to release

These are planning allowances for one full-time developer with AI assistance and prepared build machines. They exclude hardware setup, delays getting access, approvals and store review. Re-estimate after the phone test and first clean browser build.

| Milestone | Allowance | Move on when |
| --- | --- | --- |
| **M1 · Phone demo** | 5 days | The first demo works on Android and Windows still passes the same rules. Record any iOS gap. |
| **M2 · Both tools** | 2–3 more weeks | Instagram hides selected feed items without breaking direct links. A full-page Mitayo library restores a local backup, handles missing metadata and retains progress offline. Try both tools with a few users. |
| **M3 · Android alpha** | 3–6 more weeks, conditional | A separately branded, privately signed build installs both tools with no flags. It meets the performance budget and upgrades over an older Vola build without losing settings or history. Rehearse one real upstream security update. |
| **M4 · Windows and iPhone** | Estimate after M3 | Ship a Windows test installer with verified updates. On iPhone, prove sign-in, the same mobile filters and the library in Brave's WebKit app. Validate each independently. |
| **M5 · Public beta** | Per platform | A second upstream update succeeds, the distribution checklist is complete and a maintainer owns the release process. Add macOS and Linux as each passes the same checks. |

**The decision after M2** is whether a fork earns its maintenance cost. If both extensions are available to ordinary phone users, ask five people to install them and find the controls again the following day. Record where they get stuck. If four or more can do both unaided and the browser adds no essential control, keep shipping extensions. If installation requires developer flags or a browser limitation blocks the experience, use that specific failure as the acceptance test for M3. Repeat with the integrated build before widening distribution. A broken site rule alone calls for fixing the extension.

## How Vola can get faster

Measure the browser with both tools off first. Then enable one feature at a time. Start with the work we control.

1. Hide Shorts locally. Count additional requests during a scroll. Aim for zero extra video lookups in this mode.
2. Limit filtering to cards near the screen and avoid scanning the entire feed after each change. Release metadata when a tab closes.
3. Load Mitayo's full library only when opened. A page that needs a watched badge should receive only the matching status.
4. Compare memory, dropped frames and time to playable video again. If the browser itself dominates, profile background services and inactive tabs before changing upstream defaults. Keep a change only when it produces a repeatable gain without breaking playback or tab restoration.

## Keep the fork maintainable

1. Start from a pinned [Brave Core](https://github.com/brave/brave-core) release in a separate project. Build the unmodified target first. Use [Linux for Android builds](https://chromium.googlesource.com/chromium/src/+/main/docs/android_build_instructions.md), Windows for Windows and [macOS with Xcode for iOS](https://github.com/brave/brave-browser/wiki/iOS-Development-Environment).
2. Keep changes to identity, update configuration, packaged tools and their controls easy to review separately. Prefer supported settings for unused features. Remove heavier components only when measurements justify maintaining the change.
3. Track [upstream security releases](https://brave.com/latest/). On a critical fix, pause feature work, update the pinned source, build, test, sign and stage the release. Aim for a verified build or store submission within 24 hours of the upstream fix becoming available. Track store availability separately. If a tool blocks a fix, ship the patched browser with that tool disabled.
4. Stop expanding to new platforms if the team cannot keep existing ones current. If the update rehearsal fails, keep the browser private and continue delivering useful work through the extensions.

## Starting materials

Use these as reproducible starting points. Preserve the standalone extensions and their release channels.

| Source | Verified local revision | Why start here |
| --- | --- | --- |
| Deslop for YouTube 2.5.0 | `feature/fewer-lookups` · `b913595dee34` | The optional video lookup switch helps isolate mobile overhead. Both this build and 2.4.0 on main target only `www.youtube.com`. |
| Deslop for Instagram 1.0.0 | `feature/instagram` · `9d3d59bee7de` | Includes a simulated Instagram feed and a suite that tests whether deliberately broken filters get caught. |
| Mitayo 0.12.0 | `netflix-and-player` · `cf4b918f4620` | Reuse its full-page view, library calculations and backup handling. |

All 24 YouTube package files and all 18 Instagram package files matched those commits after normalizing text line endings. This checks source provenance only. Mobile behavior, build times and performance are still unmeasured.

## Before a public launch

Vola is the chosen project name. [Vola Software](https://volasoftware.com/) and [Vola Wallet](https://chromewebstore.google.com/detail/vola-wallet/bobefjjkdijgecmeclailfmnnoiagidp) already use the word in software. Check similar marks in the [Swiss trade mark register](https://www.ige.ch/en/services/digital-resources/databases-and-directories/swissreg/trade-mark-database) and other target markets, app listings, domains and package IDs before investing in public branding. No name, domain or account has been registered.
