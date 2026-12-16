# Changelog

Every notable change to this project. Newest first, by merge date (YYYY-MM-DD).

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

Changes since the alpha test on 2026-11-19.

### Added
- Stage 3 alpha deliverables that had never reached main (PR #15, 2026-11-21): README fixes, the real `docs/feedback-log.md` from alpha testing, and backlog items 4h, 4i and 4j.

### Changed
- Item 20: replaced the text in 22 `content_library/` files to match the live HTML tool at tools.werkitgirls.com (PR #16, 2026-11-28). The 14 "using"-mode behavior files now pair a reflection with one concrete, time-bound action, and the 8 archetype identity/strengths files are cut to the live tool's single-sentence wording. Text only — no changes to retrieval, scoring, or file tagging. Also covers item 4j (superpower/growth text too long, found in alpha testing). The gap this fix exposed — nothing detects when the cached content store is stale after a content edit — is logged as backlog item 21 and not built yet.
- Item 4h: moved the Retake button from the top of the results page to the bottom, after the last thing on the page (the action-plan status line, or the retrieval-error message if personalized content failed to load) (PR #15, 2026-11-21). There is still exactly one Retake button, and it resets the quiz the same way as before. From alpha feedback: both testers struggled to find the top button (feedback log comments #1 and #4).

## [0.1.0] - 2026-11-19

Alpha — the version classmates tested in Stage 3.

### Added
- Item 4g (amendment): the action-plan block now has a header ("Your action plan — pick one and start"), an instruction line above the options, and a status line below them that changes from "Pick 1 to commit to" to "You've got your move. Now go do it." once a choice is made (PR #14, 2026-11-15).
- Item 4g: a one-line tagline under each style's name, and a raw overall score (e.g. "46 / 60") on the result screen, using the existing score_assessment "overall" field (PR #13, 2026-11-11).
- Item 4e: the result screen now shows real, personalized content from the content library instead of the "coming soon" placeholder (PR #12, 2026-11-10). The 40 content-library files are vendored into this repo so it's self-contained, and the vector store builds automatically the first time it's needed, with no manual setup step. Once built, the screen shows the winning style's philosophy, identity, and strengths text, plus 3 ranked next-step behaviors presented as a choice to pick from. Falls back gracefully if the content library can't load or build — the quiz still works and shows the style/tier result, personalization just isn't available that run — including on native Windows, where an import-time failure is now caught instead of crashing the whole app. Two existing tests (#18a, #2a) had outdated assertions updated to match this change.
- Item 4a: retrieves the right philosophy, archetype, and behavior chunks for a user's score result from the #2b content-library store — philosophy_blend always, both archetype chunks for the winning style, and 3 behavior chunks filtered by style and tier-derived mode then ranked by the user's full score pattern (PR #11, 2026-11-09). Built through the full routine with 6 review findings fixed along the way (a broken .gitignore pattern that could have let local tooling files get committed, a store-version consistency gap where a rebuild mid-request could mix chunks from two different published versions, raw exceptions escaping instead of QueryError for store/model failures, a personalization test that only ran against the real library, a tie-break test that passed even with the tie-break logic removed, and error-handling tests that only covered failures before the store opens, not after).
- Item 2b: the new four-layer content library (philosophy, archetype, behavior — 40 files in knowledge_base/, now content_library/ since item 4e) is chunked and embedded into its own vector store, separate from item 2's action_items store (PR #10, 2026-11-07). Built through the full routine with 7 review findings fixed along the way (fixed a filename-parsing bug that broke real behavior files, closed a destination-collision risk that could have let a build overwrite or delete an unrelated store like action_items, closed a gap in the atomic store swap where a reader could briefly see no store at all, enforced the spec's exact taxonomy instead of deriving valid values from input, closed a symlink swap-in window between the file check and the read, converted raw type errors on malformed input into clear BuildError messages, and hardened store-opening to raise a clear error instead of silently creating a directory or leaking an internal exception).
- Item 3: similarity search against the embedded content narrows results to a user's winning style/tier bucket before ranking by their full four-style score pattern, returning exactly 3 chunks each with a source ID (PR #9, 2026-11-06). Built through the full routine with 6 review findings fixed along the way (range-checked style totals to prevent a crash, stopped echoing attacker-supplied key names into error messages, named the received type for an invalid style/tier value, removed an unauthorized n_results parameter, strengthened tests to prove exact nearest-match ordering and tie-break correctness, and isolated per-total phrase sensitivity), plus one known limitation documented (tests skip without the real content library, same tradeoff item 2 already shipped with).
- Item 2a: the quiz screen now shows a title and subtitle, a progress indicator tracking how many of the 15 questions are answered, and labeled result text ("Your networking style: ___" / "Your tier: ___") with a fixed "coming soon" line below it (PR #8, 2026-10-31). Built through the full routine with 4 review findings fixed along the way (progress tested question-by-question instead of in batches, a check added for silent app errors, the result screen checked for exactly the three expected lines with nothing left over, and a flawed self-comparing test rewritten to use two genuinely different results).
- Item 2: the 60 action items are chunked and embedded into a local vector store (Chroma) (PR #2, 2026-10-30). Built through the full routine with 5 review findings fixed along the way (atomic store replacement so a failed rebuild can't corrupt the previous store, strict typed parsing that rejects hostile/malformed input, rejection of unexpected styles/tiers, alphabetical tie-breaking for equal-distance query results).
- Item 18a: a Streamlit quiz screen (app.py) where users answer all 15 networking-style questions and see their style and tier (PRs #6 and #7, 2026-10-26). Submit stays disabled until every question is answered, and Retake fully resets the page back to a blank state. PR #7 added review-round fixes that PR #6 missed.
- Quiz questions and answer choices documented in `docs/quiz-questions.md`, for item 18a (PR #5, 2026-10-24).
- CLAUDE.md rules for which AI tool does what in this repo (PR #4, 2026-10-24).
- Item 18b: the scorer now rejects invalid input with a clear error (PR #3, 2026-10-24). It accepts only exactly 15 whole numbers from 1 to 4, and every error names the type received but never the value. Valid input is scored exactly as before.
- Item 1: scoring port to Python with 41 passing tests, built through the full routine (PR #1, 2026-10-14).

### Changed
- Item 4g (amendment): the three action-plan option cards now match tools.werkitgirls.com — visible spacing between cards and a full-card highlight on selection, not just the radio dot (PR #14, 2026-11-15). A review caught that the first CSS-scoping approach (a marker div plus an adjacent-sibling selector) would not match in the rendered page, so it uses `st.container(key=...)`'s documented CSS hook instead; a second review added test coverage for render order and for all three behavior options. A follow-up browser check found the full-card highlight still wasn't showing — the selected option's label sits inside an extra wrapper div and carries `data-selected="true"` rather than a `:checked` state — so the CSS was corrected to match on that attribute and the one test that checked for `:checked` was updated. Confirmed visually in the browser afterward.
- Item 4g: the winning style's identity and strengths now show side by side, and the networking-philosophy text moved from the result screen to the intro screen, shown once before the quiz starts (PR #13, 2026-11-11).

### Fixed
- Item 4g: the behavior-choice radio had a pre-selected default option; it now requires an explicit choice, same as the main quiz questions (PR #13, 2026-11-11).

### Removed
- Item 4g: the tier label is gone from the result screen, replaced by the raw overall score (PR #13, 2026-11-11). Tier is still computed internally and still used by retrieve_for_score to pick building-vs-using content.
- Item 4g: the duplicate display of the 3 behavior suggestions, which showed both as a paragraph block and again as the radio's option labels; now shown once, as the radio options only (PR #13, 2026-11-11).

### Known issues
- The only Retake button was at the top of a long results page, and both alpha testers struggled to find it. Fixed after alpha (item 4h, PR #15).
- The networking style name is too small to spot right away on the results screen. Both testers said so. Logged as backlog item 4i, not yet fixed.
- The superpower and growth-opportunity text was too long to read closely. Fixed after alpha (item 4j, folded into item 20, PR #16).
