# Vola Browser

Local product draft · 30 December 2026 · [Build plan and starting revisions](plan.md)

## Problem Statement

Someone who filters YouTube on a laptop loses those controls when opening the same feed on a phone. They also have to remember what they watched across streaming sites. Installing separate desktop extensions does little for the phone where they spend most of that time. A browser that solves both problems must still sign in reliably, play video and stay current with security fixes.

## Solution

Install Vola once. On YouTube or Instagram, open the site menu to choose what Deslop hides. Open **My shows** from the browser menu to see a local Mitayo library. Both tools explain what they can read and can be switched off separately. These changes apply to websites opened inside Vola. The original mobile apps stay untouched.

## User Stories

| ID | Story | Observable acceptance |
| --- | --- | --- |
| D01 | As a viewer, I want to hide Shorts so that I can browse regular videos. | On mobile and desktop YouTube, Home and subsequent scrolls honor the switch. Ordinary cards, search, playback and Back work. Switching off restores the feed without reinstalling. |
| D02 | As a viewer, I want to block and undo by touch so that I control who appears. | A block survives restart and affects the selected channel only. Undo restores it. A personal block wins over subscription protection. An unknown channel stays visible. |
| D03 | As an Instagram user, I want to filter recommendations so that I can still visit posts deliberately. | On Home and Explore, the selected Reels or AI-label filter applies even as posts recycle. Direct posts and profiles still open. Hiding recommendations leaves an intentionally opened Reels page usable. |
| D04 | As a Mitayo user, I want my existing list on my phone so that I can resume a show. | Restore a version 1 backup after confirming replacement. Show available titles and episode counts offline. Preserve unresolved entries with a clear label. A damaged file leaves the previous library intact. Export and restore preserve progress. |
| D05 | As a browser user, I want to choose site access so that unrelated pages and private sessions stay private. | Before opt-in, neither tool processes site content. A disabled site stops processing after reload. No tool runs on sign-in origins or in private tabs. No viewing data leaves the device during an offline library restore. |
| D06 | As a signed-in viewer, I want familiar account behavior so that I can watch without switching browsers. | With tools both off and on, sign in to YouTube, play, restart, verify the session and sign out. A site requiring the native app is recorded as unsupported. |
| D07 | As a phone owner, I want responsive scrolling and modest RAM use so that I can keep other apps open. | Meet the measured budgets below. If a page changes or metadata fails, keep usable content visible and let the user turn the tool off. |
| D08 | As a browser user, I want timely updates so that my browser stays supported. | A signed upgrade keeps the profile, filters and watch history. A tampered package is rejected. Each release identifies its upstream version, notices and corresponding source. |

## Implementation Decisions

**Direction.** Target an open-source Brave derivative for Android, Windows, macOS, Linux and iOS. Share the behavior of Deslop and Mitayo. [Brave uses Chromium on Android and desktop and WebKit on iOS](https://brave.com/about/). Those platform differences remain. Start with Android and use Windows as the reference. The delivery sequence and thresholds below are proposals.

**Shared logic.** Reuse the JavaScript for filtering, library calculations and backup formats. A site adapter turns visible cards into identifiers and available facts. The rules return show, hide or leave unchanged, with a reason. Before applying a delayed result, check the card still represents the same item. Use one writer for library updates and compute progress from stored facts. A partial history read must never silently lower progress.

**Browser integration.** First test packaged extension behavior in Chromium. Keep data in the current local profile and present Mitayo as a full tab on phones. Make access to the side panel, notifications, alarms and synced settings optional. On iOS, try [bundled WebKit user scripts](https://developer.apple.com/documentation/webkit/wkusercontentcontroller/adduserscript%28_%3A%29) with a narrow, origin-checked connection to local storage. Give pages no general access to browser commands, cookies or the library. Validate the current top-level origin on every request.

**Privacy and performance.** Begin with local rules and explicit per-site opt-in. Process visible or nearby cards, cancel stale work and avoid background polling. Start with YouTube metadata requests and remote lists disabled. For Mitayo, handle missing catalog data offline and suppress external cover requests. Add Rust only if profiling identifies a shared bottleneck worth the extra build work. Preserve upstream process isolation, sandboxing and security checks.

**Sign-in.** Use ordinary top-level website navigation with no tool scripts on identity pages. Test the built browser on each OS. A successful stock Brave login does not establish compatibility in a fork. Any future application OAuth flow must follow [Google's OAuth policies](https://developers.google.com/identity/protocols/oauth2/policies). Never copy cookies from another app.

## Testing Decisions

- **D01–D05** Extend the existing Deslop simulated YouTube and Instagram feeds and Mitayo's logic and browser suites. Cover narrow layouts, recycled cards, unknown markup, offline use, repeated imports and corrupt backups. Use invented data. Verify the extensions still work independently.
- **D05–D07** On real target hardware, check touch, permission revocation, account flows, backgrounding, playback and network traffic. Use a dedicated test account. Record outcomes without tokens, account identifiers or browsing histories.
- **D07** Start with stock Brave and the same build running the prototype. For the alpha compare stock Brave, Vola with both tools off and Vola with them on. Match device, upstream revision, privacy settings and cache state. Alternate five runs per configuration on a fixed feed and an unrelated page. Record median cold start, time to playable video, dropped frames, installed size and whole-browser memory. On Android sum [proportional set size](https://developer.android.com/topic/performance/memory/guide/tools-overview) across browser and child processes after an identical five-tab session.
- **Proposed alpha limits** Allow at most 5% slower startup or higher settled memory on unrelated pages and at most 10% slower playback start or higher memory on the filtered feed. Repeat noisy measurements. Investigate sustained growth over a 20-minute scroll and tab-close cycle.
- **Performance goal** Aim for 10% lower five-tab memory or 10% less time to playable video against stock Brave on the same task. Repeat on a lower-memory and a midrange phone before claiming any gain. Report the trade-off if one metric improves and another regresses. These targets are unmeasured.
- **D08** Test installation alongside Brave, a signed upgrade and rejection of a modified artifact. Rehearse disabling a broken integration while retaining the latest security fixes. Record elapsed time from upstream release through staged delivery.

## Out of Scope

Native app modification, a new browser engine, a general mobile extension store, cloud sync, a mandatory Vola account, live streaming-account imports, automatic account writes and guaranteed DRM playback are outside the first alpha.

## Further Notes

Before public distribution, verify the following for each platform.

- Use original branding, package IDs, profiles, signing keys and update channels. Review [Brave's terms](https://brave.com/terms-of-use/), inventory service endpoints and remove dependencies on credentials or services we lack permission to use.
- Preserve Chromium and third-party credits. Provide recipients with the matching [MPL-covered source](https://github.com/brave/brave-core/blob/master/LICENSE), including modifications and clear instructions for obtaining it. See [Mozilla's distribution guidance](https://www.mozilla.org/en-US/MPL/2.0/FAQ/). Confirm redistribution rights for Mitayo and its assets before publishing.
- Keep [AiSList](https://github.com/Override92/AiSList/blob/main/LICENSE) separate pending attribution and noncommercial-use review. Review [AniList's tracker restrictions](https://github.com/AniList/docs/blob/master/docs/guide/terms-of-use.md) and [TVmaze's attribution and share-alike terms](https://www.tvmaze.com/api) before enabling online metadata. The first demo needs none of these services.
- Check each site's terms, privacy disclosures and store requirements before distribution, including [Apple's browser and third-party service rules, 2.5.6 and 5.2.2](https://developer.apple.com/app-store/review/guidelines/). A successful local test establishes technical feasibility only.
