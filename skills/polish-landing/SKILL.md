---
name: polish-landing
description: Polish a live landing page or web app end to end. Fix visual hierarchy, layout shifts, touch interactions, initial JavaScript and font loading, then show paired captures and production measurements.
disable-model-invocation: true
---

# Polish landing

Run the app, use it yourself in The Browser, and fix what gets in the way. Cover the whole app unless the user names a narrower scope. Keep the product's visual identity and primary actions recognizable.

## 1. Capture the original

Find the production build and serve commands, routes, shared layouts and main journeys. Cross-check the route list against navigation and redirects. Visit every page. For dynamic routes, exercise representative records including long and sparse content. Track each URL, state, viewport and result. Name any missing access or tooling and continue with the checks you can run.

Follow the [measurement protocol](references/measure.md) before editing. Save the original build or a reproducible snapshot including local changes. You'll need it if a later discovery calls for another recording.

**First, show the five biggest hierarchy and density problems.** Rank them by how much they interfere with the user's task and how many screens they affect. For each, link the screenshot, point to the competing elements and describe what should be easier to find or do. If fewer than five are real, say so. Continue into fixes.

## 2. Establish the hierarchy

Name the primary action and reading order on each screen. Define one spacing scale and one type scale from the strongest existing patterns. Write down the values and roles, including responsive steps. Reuse the project's tokens where they fit. Rebuild the affected layouts using only those scales for spacing and type.

Remove redundant taglines, helper text and secondary labels. If removing a sentence makes the next step unclear, improve grouping, alignment, control placement or the action's name. Preserve accessible names, necessary instructions, errors and required disclosures.

Inspect the result at 390 and 1440 CSS pixels and sweep through intermediate widths. Check wrapping, overflow, clipped focus rings, sticky elements, tap targets and the on-screen keyboard. Fix anything that still feels awkward when completing a real task.

## 3. Stop movement at its source

Work through every shift in the log. Follow each moving element back to the event that displaced it. A button can jump because the image above it gained height.

- Give media intrinsic dimensions or an accurate aspect ratio before it loads.
- Match skeletons to the final content's line heights, gaps and responsive geometry. Reserve room for late data and status messages where they appear.
- Use tabular figures for changing numbers. Allow for digit count, signs, separators and currency, then test across a boundary such as 99 to 100.
- Keep the intended target under the pointer through loading, validation and retries. Preserve deliberate transitions and respect reduced motion.

Replay the trigger under the original conditions. Reject fixes that hide overflow, truncate required content or delay the whole screen until data arrives.

## 4. Reduce first-load work

Use the production measurements to rank routes and dependencies by their contribution to initial JS. Trace imports to the feature that needs them. Lazy-load code outside the first paint and prefetch it on hover and keyboard focus. Reuse the same load on activation. Touch and direct navigation must work without prefetch. Check for duplicate downloads, new waterfalls and delays on the first interaction.

Once the UI is stable, take a fresh visual baseline and follow the [font procedure](references/measure.md#fonts). Keep font changes visually identical. Leave font-display and fallback fonts untouched.

## 5. Prove the result

Build production again, run the project's checks and repeat the complete measurement protocol. Compare both widths side by side, fix remaining defects and rerun affected checks. Verify direct loads, client navigation and the main journeys with touch and mouse.

Send one concise report with links to the saved evidence.

- Lead with the ranked findings and their resolution. Include the spacing and type scales.
- For every fix, give the page, trigger, cause, change and verification. Link before and after screenshots **and** before and after videos. Include timestamps for shared clips.
- Show a before/after table by route and width for gzipped initial JS, LCP, CLS and font bytes. Show original, core, extended and combined bytes per font. Include deltas, regressions and explanations for every visible font diff.
- Link the coverage matrix, shift log and pixel diffs. Separate verified results from remaining issues and unmeasured cases.
