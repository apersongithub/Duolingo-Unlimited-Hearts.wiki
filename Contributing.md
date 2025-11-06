# Contributing to Duolingo Max Extension (Chrome + Firefox)
### Last updated: 11/6/25

Thank you for contributing and yes this guide is made with AI lol. This guide explains the code architecture, the patching pipeline, how “patch modes” work, and step-by-step instructions for adding new patches or new target chunks for both Chrome (MV3) and Firefox (MV2).

Quick links to key files (permalinked to the current commit):
- Chrome
  - Background service worker: [extension/stable/chrome/background.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/background.js)
  - Content script: [extension/stable/chrome/content_script.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/content_script.js)
  - Page hook: [extension/stable/chrome/page_hook.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/page_hook.js)
  - In-page injector module: [extension/stable/chrome/injection.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/injection.js)
  - Patch logic (shared): [extension/stable/chrome/shared/patches.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/patches.js)
  - Default patch config helper: [extension/stable/chrome/shared/defaults.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/defaults.js)
  - Options UI logic: [extension/stable/chrome/options.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/options.js)
  - Popup script: [extension/stable/chrome/popup.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/popup.js)
  - Manifest (MV3): [extension/stable/chrome/manifest.json](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/manifest.json)
- Firefox
  - Background (event page): [extension/stable/firefox/background.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/background.js)
  - Content script: [extension/stable/firefox/content_script.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js)
  - Page hook: [extension/stable/firefox/page_hook.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/page_hook.js)
  - In-page injector: [extension/stable/firefox/injection.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/injection.js)
  - Default patch helper (MV2 global): [extension/stable/firefox/shared/defaults.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/shared/defaults.js)
  - Options UI logic: [extension/stable/firefox/options.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/options.js)
  - Manifest (MV2): [extension/stable/firefox/manifest.json](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/manifest.json)

Also used at runtime:
- Remote config: https://raw.githubusercontent.com/apersongithub/Duolingo-Unlimited-Hearts/refs/heads/main/extension-version.json (key PATCH sets the default patch mode)

Note: Chrome Web Store distribution is not supported (manual install only). Firefox Add-ons is supported (including Android).



## 1) Architecture and responsibilities

High-level flow (life of a Duolingo chunk):
1. page_hook.js intercepts dynamic <script> insertion for “target” chunks and prevents their execution.
   - Chrome hook: [page_hook.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/page_hook.js)
   - Firefox hook: [page_hook.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/page_hook.js)
   - Targeted by RE: app, 7220, 6150, 4370, etc.

2. The hook dispatches a window event: ext-script-blocked with {url}.

3. The content script hears this event and starts the patch pipeline:
   - Injects injection.js (in-page module; executes in the page context).
   - Asks background to fetch the original chunk and apply the proper patch mode.
   - Sends (via postMessage) either:
     - patched code (if background succeeded), or
     - a signal to let injection.js fetch + patch in-page as fallback.

   Chrome content script: [content_script.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/content_script.js)  
   Firefox content script: [content_script.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js)

4. injection.js orchestrates execution order and app readiness:
   - Keeps a queue and a code map.
   - Once the “app” chunk executes, it fires ext-app-ready and flushes the queue.
   - Applies patches by calling applyPatches(url, code) from shared/patches.js.
   - Chrome injector: [injection.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/injection.js)  
     Firefox injector: [injection.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/injection.js)

5. Background applies patches (preferred path):
   - Fetches the original chunk (no-store).
   - Applies mode-aware transformations via shared/patches.js.
   - Caches patched code in storage.local by key: patched:{mode}:{url}.
   - Chrome background: [background.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/background.js)  
     Firefox background: [background.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/background.js)

6. Shared patch logic:
   - URL/name detection (app, 7220, 6150, 4370).
   - Patch mode dispatch 1..9.
   - Transform functions: patchApp, patch7220, patch6150, patch4370, etc.
   - Chrome shared patches: [shared/patches.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/patches.js)

7. Options + remote default:
   - The default patch mode is read from extension-version.json (PATCH).
   - Users can either “sync to remote default” or manually override a selection.
   - Chrome default helper: [shared/defaults.js (MV3)](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/defaults.js)
   - Firefox default helper: [shared/defaults.js (MV2 global)](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/shared/defaults.js)
   - Options logic:
     - Chrome: [options.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/options.js)
     - Firefox: [options.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/options.js)

8. Userscripts and UI helpers:
   - For certain modes (4,5,8,9), content scripts inject a bootstrap userscript file, not code-mutations.
   - “Super banner” helper injected for UX.
   - See Chrome content_script.js mapping at lines 81–88.



## 2) Patch modes overview (1..9)

Defined and dispatched in: [shared/patches.js → applyPatches](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/patches.js#L20-L66)

- Mode 1 (baseline):
  - app.js → patchApp: injects “gold_subscription”, sets hasPlus, normalizes speech recognition.
  - 7220 → patch7220: unlock/badge toggles.
  - 6150 → patch6150: rewrite onButtonClick to navigate to /mistakes-review (optionally remove disabled).
  - 4370 → patch4370: rewrite onButtonClick to navigate to /practice-hub/words/practice (optionally remove disabled).
- Mode 2:
  - app.js only → patch2: gating tweaks (schools/free array logic).
- Mode 3:
  - app.js only → patchCode3: ensures "free" is included in a specific includes(...) usage.
- Modes 4, 5, 8, 9 (userscript ports):
  - No code mutation in applyPatches. The content script injects a userscript bootstrap file:
    - 4 → userscripts/patch4.js
    - 5 → userscripts/patch5.js
    - 8 → userscripts/patch6.js
    - 9 → userscripts/patch7.js
- Mode 6 (Premium variant):
  - Like Mode 1 but injects “premium_subscription” (see patchAppPremium).
- Mode 7 (Immersive variant):
  - Like Mode 1 but injects “immersive_subscription” (see patchAppImmersive).

Chunk identifiers currently handled inside patches:
- app.js (APP_RE)
- 7220, 6150, 4370 variants (CHUNK_XXXX_RE)
All chunk patterns are matched by filename only (final path segment).



## 3) Adding or changing patches

Decide what you’re changing:
- New transformation to an existing chunk and mode? Update the existing patch function (e.g., patchApp or patch7220).
- New target chunk (e.g., a new numeric bundle)? Add a new CHUNK_XXXX_RE, a new patch function, wire it in applyPatches, and teach the hook and content script to intercept it.
- New patch mode (a new “mode number”)? Add a mode case, update options UIs, and (if userscript) add assets + manifest entries.

A) Add a new target chunk (example: “9999*.js”)

1) Declare a regex and a patch function in shared/patches.js:
- Add at top:
  - const CHUNK_9999_RE = /^9999[^/]*\.js(\?.*|)?$/i;
- Add a function:
  - export function patch9999(code) { /* safe textual transforms */ return code; }

2) Wire it into applyPatches for the modes that should affect it:
- For example, mirror what Mode 1 does for 7220/6150/4370 and add:
  - if (CHUNK_9999_RE.test(name)) code = patch9999(code);

3) Teach interception layers to recognize the new chunk:
- Update the CHUNK_REGEX in both content scripts:
  - Chrome: [content_script.js line 2](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/content_script.js#L2)
  - Firefox: [content_script.js line 3](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js#L3)
  - Add “|9999” to the grouped alternation.

- Update the page hooks’ RE similarly:
  - Chrome: [page_hook.js line 6](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/page_hook.js#L6)
  - Firefox: [page_hook.js line 6](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/page_hook.js#L6)

4) Test on both browsers (see checklist below).

B) Add a new patch mode (example: Mode 10)
1) Implement its behavior in applyPatches:
- shared/patches.js → add case 10 and decide which chunks to patch and how.

2) If it’s a userscript mode:
- Add userscripts/patchN.js.
- Ensure it’s declared in manifests’ web_accessible_resources:
  - Chrome MV3: [manifest.json → web_accessible_resources.resources](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/manifest.json#L51-L67)
  - Firefox MV2: [manifest.json → web_accessible_resources array](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/manifest.json#L54-L68)

- Map the mode in the content script injection logic:
  - Chrome mapping: [content_script.js lines 81–88](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/content_script.js#L81-L88)
  - Firefox mapping: [content_script.js lines 60–67](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js#L60-L67)

3) Update both Options UIs to expose the new mode:
- Chrome: options.html (radio button) and [options.js (setRadioMode/readSelectedPatch)](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/options.js#L19-L29) + [L61-L69](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/options.js#L61-L69)
- Firefox: options.html (radio) and [options.js (setRadioChecked/readSelectedPatch)](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/options.js#L13-L18) + [L47-L53](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/options.js#L47-L53)

4) Consider remote default behavior:
- The default patch mode is controlled by extension-version.json → PATCH key.
- If you add Mode 10, it can become the default by setting PATCH: 10.

C) Add transformations to an existing patch function
- Prefer robust patterns:
  - Use clear anchors, avoid over-greedy “.*” in regex.
  - When possible, detect structure with helper functions (see replaceOnButtonClick, identBefore, matchBrace).
- Verify transformations are idempotent (re-running shouldn’t keep mutating).



## 4) Patching patterns and helpers

See: [shared/patches.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/patches.js)

- URL classification
  - isAppUrl(url): checks filename starts with app.
- Mode selection
  - setPatchMode(n), getPatchMode()
- Transform primitives
  - patchApp / patchAppPremium / patchAppImmersive: inject inventory subscription item and set user.hasPlus.
  - patch7220: toggles flags such as isDisabled/showSuperBadge and flips hasPlus logic in UI.
  - replaceOnButtonClick(code, targetRoute, { removeDisabled }): walks minified object literals, rewrites onButtonClick to a push(targetRoute), and optionally removes disabled properties nearby.
  - Helpers: identBefore, matchBrace, removeDisabled.

Tips for safe transforms:
- Always scope replacements to a nearby stable token (e.g., property names, small literal strings) rather than huge blocks.
- Use reluctant matches and explicit character classes wherever possible.
- After replacement, clean double commas or dangling commas (see trailing .replace(/,\s*,/g, ',') usage).
- Keep transforms small and test them against multiple chunk versions.



## 5) Interception details and ordering

- page_hook.js monkey-patches Element.prototype.appendChild/insertBefore to detect and “block” target script nodes before the browser executes them, then dispatches ext-script-blocked.
- content_script.js:
  - Maintains a Set of processed URLs.
  - Computes the selected patch mode early (from chrome.storage.sync and remote default rules).
    - Chrome: [getSettingsPatchMode](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/content_script.js#L40-L71)
    - Firefox: [finalizeModeAndFlush/getSettingsPatchMode](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js#L23-L51)
  - Injects injection.js (type=module) and page_hook.js (plain).
  - Posts:
    - { source: 'ext-injector-enqueue', url, patchMode }
    - Sends patched code via { source: 'ext-injector', url, patchedCode } or asks the page to fetch/patch.

- injection.js:
  - On message ext-injector: store code in codeMap, then execute in correct order; the “app” chunk sets appReady and triggers a flush.
  - Fallback path: if background didn’t send patched code, fetch original code in-page and run applyPatches there.



## 6) Settings, remote default, and storage

- Remote default source:
  - Chrome MV3 import function: [shared/defaults.js (fetchDefaultPatch)](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/shared/defaults.js#L7-L18)
  - Firefox MV2 exposes fetchDefaultPatch on globalThis: [shared/defaults.js](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/shared/defaults.js)

- Options UIs:
  - Chrome keys: syncDefaultPatch (boolean), userOverridePatch (boolean)
  - Firefox keys: syncDefaultPatch (boolean), userOverridden (boolean)
  - Semantics are equivalent even if key names differ.

- Clearing site localStorage from options:
  - Chrome broadcasts a token via chrome.storage.sync:
    - Key: __ext_clear_localstorage_token__ (content scripts watch and localStorage.clear()).
    - See: [chrome/options.js L171–187 + L276–284](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/chrome/options.js#L171-L187)
  - Firefox uses storage.local with key __ext_clear_ls__ and a nonce:
    - See: [firefox/content_script.js L391–419 and onChanged handler L346–367](https://github.com/apersongithub/Duolingo-Unlimited-Hearts/blob/8f0dcb688633702f9817f9e68f8615f95df549b3/extension/stable/firefox/content_script.js#L391-L419)



## 7) Cross-browser differences (MV3 vs MV2)

- Background:
  - Chrome runs a service worker (module). No DOM access; keep code ESM-friendly.
  - Firefox runs a non-persistent event page with scripts array (classic scripts).
- Default patch helper:
  - Chrome imports function symbols.
  - Firefox attaches helpers to globalThis (so both content/background/options can call fetchDefaultPatch()).
- Manifests:
  - Chrome needs host_permissions separate from permissions, and MV3-style web_accessible_resources objects.
  - Firefox has MV2 permissions and a flat web_accessible_resources array.
- Asset paths:
  - Chrome uses leading-slash icon paths in manifest; Firefox uses relative paths.



## 8) Development setup

- Chrome/Chromium
  - chrome://extensions → Developer mode → Load unpacked → extension/stable/chrome
- Firefox
  - about:debugging#/runtime/this-firefox → Load Temporary Add-on → select extension/stable/firefox/manifest.json
  - Or web-ext run from extension/stable/firefox

No build steps; everything loads directly from source.



## 9) Testing checklist

General
- Visit duolingo.com / duolingo.cn; ensure chunks are intercepted and replaced with patched versions.
- Check console (page + background) for errors.
- Verify UI changes appear for the selected mode.

Mode-specific spot checks
- Mode 1/6/7: user.hasPlus true, inventory subscription injected (gold/premium/immersive), speech recognition gate relaxed.
- 7220: toggles like isDisabled, showSuperBadge, and hasPlus gating flips.
- 6150/4370: onButtonClick routes rewritten, disabled property removed where applicable.
- Modes 4/5/8/9: userscript bootstrap injected (open DevTools Elements > <script src="...userscripts/patchX.js"> appears).

Persistence/sync
- Toggle “Sync to default” in options; ensure selection follows extension-version.json PATCH when enabled, and respects manual overrides when disabled.
- Test localStorage clear buttons/flows.

Firefox-specific
- webRequestBlocking behavior doesn’t degrade page performance.
- Remote default change overlay appears only when syncing and not overridden.

Chrome-specific
- Background service worker remains responsive; no MV2-only APIs used.



## 10) Submitting changes

- Keep patches small and well-documented in code comments (what the regex targets and why).
- Update both Chrome and Firefox where applicable (regex lists, manifests, options UIs).
- Bump version in both manifests if behavior changes or new features were added.
- In your PR, include:
  - Summary of what changed and why.
  - Which modes and chunks were affected.
  - Manual test notes for Chrome + Firefox.



## 11) Troubleshooting

- “Script executed before patching”: ensure page_hook RE and content_script CHUNK_REGEX include the new chunk ID, and that injection.js loads before any enqueue/patch posts.
- “Patched code not applied”: check background logs (FETCH_AND_PATCH), and the storage.local cache key.
- “MV3 import error”: verify Chrome background is ESM-safe and paths are correct.
- “Firefox fetchDefaultPatch undefined”: ensure firefox/shared/defaults.js is loaded (it’s listed before background/content in MV2 manifests).



## 12) Example: adding a new chunk 9999 with a simple flag flip

1) In shared/patches.js:
```js
// Near other CHUNK_*_RE
const CHUNK_9999_RE = /^9999[^/]*\.js(\?.*|)?$/i;

export function patch9999(code) {
  // Example: flip a boolean gate
  return code.replace(/someFlag:\s*!0/g, 'someFlag: false');
}
```

Wire into modes (e.g., Mode 1/6/7):
```js
case 1: {
  if (APP_RE.test(name)) code = patchApp(code);
  if (CHUNK_7220_RE.test(name)) code = patch7220(code);
  if (CHUNK_6150_RE.test(name)) code = patch6150(code);
  if (CHUNK_4370_RE.test(name)) code = patch4370(code);
  if (CHUNK_9999_RE.test(name)) code = patch9999(code);
  return code;
}
```

2) Update intercept regexes:
- content_script.js (Chrome + Firefox): add 9999 inside CHUNK_REGEX’ group.
- page_hook.js (Chrome + Firefox): add 9999 inside RE’s group.

3) Load in both browsers and verify in DevTools Network that:
- 9999*.js requests are blocked by the hook, fetched by background, patched, then executed via blob/script.

That’s it—thanks for contributing!