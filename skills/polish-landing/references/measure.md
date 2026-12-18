# Measurement protocol

## Comparable runs

Serve a production build. Record the revision, build command, browser version, viewport height, device scale factor, locale, test data and throttle settings. Hold them constant across comparisons. Keep captures and logs in a durable local artifact directory outside tracked source. Use safe test data.

- Load every page at 390 px with touch emulation and 1440 px with a mouse. Use throttled 3G at both widths. Disable cache, clear warm service worker caches in the test profile and verify actual network transfers. Keep any authentication needed for the test.
- Sweep across breakpoints, including just above and below each. Try a narrow phone, tablet and touch at wider widths. Tap, scroll, type, dismiss the keyboard and navigate back. Check keyboard navigation too.
- Screenshot every page at both target widths before and after. Give each fix an ID. Under that ID save a screenshot pair at the affected state and a video pair from before the trigger through settlement. Match framing, timing and input. For a transient jump, extract the relevant stills from the recordings.
- Use The Browser for the walkthrough. If instrumentation needs a separate browser harness, match the settings and identify which tool produced each result. A resized window alone doesn't exercise touch.

## Shifts

Start a performance trace before navigation. Collect buffered layout-shift entries in every new document, including entries with recent input. Save time, score, input flag, affected nodes and previous/current rectangles. Correlate with the filmstrip, network completions, font readiness and interactions. Inspect recordings for movement the API misses.

Watch through late responses. Approach controls while the page is settling, then activate them. Replay the main flows through loading, success, empty and error states. Include live number changes and client-side route changes. Log the trigger and root cause of each jump, including those excluded from CLS. Report standard CLS separately using the browser's session windows and input exclusions.

## Production metrics

Run at least three cold navigations per route and width per build. Report median LCP and CLS, sample count and variability. Wait for the final LCP candidate before interacting. Identify its element and resource. Collect timed runs separately from video recording and the interaction pass.

Use build manifests, bundle analysis and the network trace to identify shared chunks, route chunks and large packages. Sum each distinct script needed for the initial render once per page, including shared code. Gzip the decoded production assets with identical settings for both builds. Account for inline JS separately. Keep speculative requests separate and check the network log for work merely shifted later.

## Fonts

1. **Inventory before any edits.** Record original file bytes per face and actual cold font response body bytes per page. Map requests to CSS declarations and rendered fonts. Count duplicate transfers. Repeat after UI edits so copy changes can be distinguished from font savings.
2. **Prove coverage.** Inspect rendered text, translations, generated content, form states, symbols and dynamic data. Check computed styles, keyframes, variable axes, named instances and OpenType settings against the font tables. Include implicit features such as shaping, kerning and ligatures. Preserve supported input beyond the observed sample, including combining marks. Check the license permits subsetting.
3. **Subset each face.** Use the project's font tools or fontTools to retain required glyphs, shaping dependencies, features, weights and axis ranges. Put common first-view characters in a small core and remaining supported characters in an extended file. Derive matching, disjoint CSS unicode-range declarations from the coverage sets. Keep family names, metrics, style and weight mappings, font-display and fallback stacks unchanged. If safe coverage or permission is uncertain, keep the original and report the constraint.
4. **Verify requests.** Preload only core files needed on that page with matching URLs, MIME types and CORS mode. Confirm each downloads once. Test a core-only page, then introduce an extended character. Verify the extended file loads on demand and the intended face renders. Check all supported scripts, tabular figures and feature variants.
5. **Pixel-diff every page at both widths.** Compare against the immediately preceding build with only the font changes applied to the candidate. Freeze time, data and animations identically. Wait for fonts and layout to settle. Save both images and a diff, inspect every changed region and explain each visible difference. Check loading films too. Fix or revert font changes that alter appearance, then measure again.
