---
source: grok
conversation_id: 946a775c-de74-4e6b-862a-67ad48387411
title: "OpenQuiz GitHub Issues Review"
url: https://grok.com/c/946a775c-de74-4e6b-862a-67ad48387411
captured: 2026-12-13
turns: 3
---

# OpenQuiz GitHub Issues Review

- **Source:** [grok](https://grok.com/c/946a775c-de74-4e6b-862a-67ad48387411)
- **Conversation ID:** `946a775c-de74-4e6b-862a-67ad48387411`
- **Started:** 2026-09-29T16:52:56.546Z
- **Captured:** 2026-12-13
- **Turns:** 3

---

**User**

look this repo over and identify short comings and issues with it that can be resolved make one list of all the issues.  lets look over our openquiz repo. https://github.com/stoptalkingishh/openquiz here is the live page https://stoptalkingishh.github.io/openquiz/

---

**User**

look this repo over and identify short comings and issues with it that can be resolved make one list of all the issues.  lets look over our openquiz repo. https://github.com/stoptalkingishh/openquiz here is the live page https://stoptalkingishh.github.io/openquiz/

---

**Grok**

Here is a single consolidated list of shortcomings and resolvable issues in **OpenQuiz** (repo + live app), drawn from the codebase/README, open issues/PRs, the September audit backlog, and the live site.

### Content & data integrity
1. **Network+ final exam count / domain coverage is wrong or incomplete** — official count and objective coverage do not match claimed CompTIA Network+ N10-009 coverage; duplicate or missing blocks reported.
2. **Bundled Network+ exams contain major duplicate question blocks** — same items appear across practice/final sets, inflating “mastery” and polluting spaced-repetition progress.
3. **Vocabulary progress is not scoped per quiz** — progress keys can bleed across quizzes; existing records need migration so the same word in different sets does not share one schedule.
4. **Vocabulary practice questions can reveal their own answers** — clues/options leak the correct term before the user answers.
5. **Test mode does not honor the documented 20-question limit for vocabulary** — sessions can exceed the advertised cap.
6. **Match mode accuracy ignores wrong attempts** — scoring/logging does not count mismatches, so analytics understate difficulty.
7. **Daily activity only counts answers after full session completion** — partial sessions (abandoned mid-quiz) do not contribute to the daily goal / streak / heatmap.
8. **Account backup is incomplete / not fully restorable** — export does not capture everything needed for a clean restore (folders, linked quizzes, some progress/settings).

### Sharing, sync & persistence
9. **Google Drive sync can overwrite or mask newer local quiz edits** — conflict resolution is weak; newer client changes can be lost or hidden.
10. **Shared JSON / Drive publications strip question images** — images are dropped on share; recipients lose illustrated questions.
11. **Selected custom quiz is not reset when the account changes** — after sign-in/out or account switch, UI can still point at the previous user’s quiz id.
12. **Community docs still describe a “public discovery” model that the product does not implement** — marking a quiz for sharing only adds it to *your* list; it is not discoverable by other accounts (README/UI copy mismatch).
13. **Share-link size cap (≈12k chars) and image stripping make large/custom image quizzes awkward** — fallbacks exist but UX around “too large to share” is incomplete.
14. **Google login can still prompt on refresh** (open PR) — auth UX still triggers unnecessary consent/prompts on reload in some paths.

### AI generation
15. **Google-account / Gemini path is not a reliable supported generation path** — without a proper API key, generation fails or is unreliable; docs/UI overpromise “bring your own key” for Gemini.
16. **AI JSON augmentation still has edge-case validation gaps** — malformed or partially valid LLM output can produce bad cards or silent drops (partially improved, still incomplete).

### Accessibility & UI polish
17. **Quizzes-page modals are not proper accessible dialogs** — missing focus trap, `role="dialog"`, Escape handling, and return focus.
18. **PWA icons declare sizes that do not match the actual asset dimensions** — install/manifest warnings and poor install quality on some devices.
19. **Consent banner (Google Analytics) persists across navigation until accepted/declined** — fine functionally, but it covers bottom nav and can feel sticky on first visit.
20. **Keyboard / screen-reader coverage is uneven outside the main study session** — Community, Quizzes, and Profile still have gaps relative to the session a11y work already done.

### Licensing, legal & docs
21. **AGPL vs third-party notice conflicts** — project license (AGPL-3.0-or-later), commercial-use language, and content attribution (SAT / Network+ / Security+) have been inconsistent; consolidation PRs exist but must land cleanly.
22. **README “Community Hub” and “public quizzes” language overstates what is actually shared** — users expect a public catalog; reality is official sets + private share-by-link/Drive.
23. **THIRD-PARTY-NOTICES and Profile/Terms still need one authoritative source of truth** after license cleanup.

### Engineering / release hygiene
24. **Static release tooling is still being hardened** — build/export, cache versioning (`NEXT_PUBLIC_BUILD_VERSION`), and GitHub Pages deploy need tighter guarantees so offline PWA updates are always clean.
25. **localStorage-only guest mode has no hard quota / recovery UX** — large image quizzes or long history can hit quota; QuotaExceeded is partially handled, but user-facing recovery is thin.
26. **No multi-device conflict UI beyond Drive** — pure guest users on two browsers can diverge with no merge story.
27. **Test coverage is present (Vitest) but still thin on Drive, share, and backup restore paths** — high-risk areas remain under-tested.
28. **package name is still `"quiz-app"`** while the product is OpenQuiz — minor but confusing for forks and tooling.
29. **Live multiplayer is only a draft plan** — not a shortcoming of current scope, but documented as future work so expectations stay clear.
30. **Governance / feedback / catalog-review process is still being added** — contributor and content-review paths are incomplete for an open educational repo.

---

**Highest-impact cluster to fix first (from the audit itself):**  
Network+ content duplicates + count accuracy → Drive sync overwrite risk → license/notice consistency → vocabulary answer leaks / progress scoping → backup completeness → modal a11y + PWA icons.

The project is already actively filing and fixing many of these (dozens of issues/PRs from late September 2026). The list above is the unified backlog of remaining, resolvable shortcomings rather than a claim that nothing has been started.

---
