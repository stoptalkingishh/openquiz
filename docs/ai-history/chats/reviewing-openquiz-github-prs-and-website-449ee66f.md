---
source: grok
conversation_id: 449ee66f-1c3f-43b7-be12-a6d87116b2b1
title: "Reviewing OpenQuiz GitHub PRs and Website"
url: https://grok.com/c/449ee66f-1c3f-43b7-be12-a6d87116b2b1
captured: 2026-12-13
turns: 10
---

# Reviewing OpenQuiz GitHub PRs and Website

- **Source:** [grok](https://grok.com/c/449ee66f-1c3f-43b7-be12-a6d87116b2b1)
- **Conversation ID:** `449ee66f-1c3f-43b7-be12-a6d87116b2b1`
- **Started:** 2026-09-18T23:25:10.294Z
- **Captured:** 2026-12-13
- **Turns:** 10

---

**User**

lets look over this repo https://github.com/stoptalkingishh/openquiz/pulls
and here is the website this is hosting it at the moment. https://stoptalkingishh.github.io/openquiz/

---

**Grok**

**Overview of the repo and live site**

### Repo: [stoptalkingishh/openquiz](https://github.com/stoptalkingishh/openquiz)

This is a **fork/adaptation** of the open-source OpenQuiz project (originally by yerdaulet-damir). It’s positioned as a free, open-source Quizlet/Anki alternative focused on SAT vocab, language learning, and test prep.

**Key characteristics:**
- **Fully static** Next.js 14 App Router app (`output: 'export'`) — deploys cleanly to GitHub Pages with zero server.
- Tech: TypeScript, Tailwind, Framer Motion, localStorage (guest mode) + optional Google Drive sync via OAuth (`drive.file` scope).
- Features: Learn / Drill / Exam / Mistakes modes, Match game, Test mode, spaced repetition, TTS read-aloud, custom quiz creation (paste LLM JSON or manual builder), folders, sharing (JSON path or embedded in URL), images, etc.
- License: MIT.
- ~22 commits, 0 stars, 1 fork. Actively maintained by the owner (`stoptalkingishh`).

**Pull requests status**  
There are **no open PRs**. All recent activity has been merged:

| PR | Title | Merged | Focus |
|----|-------|--------|-------|
| #6 | Harden persistence, share links, and import correctness | Sep 18, 2026 | QuotaExceeded handling, id dedupe on import, tabnabbing (`noopener,noreferrer`), recall answer display, theme boot guard, 500 KB image cap |
| #5 | Fix remaining review findings… | Sep 18, 2026 | User-scoped progress + migration, data-race serialization, createCustomQuiz fix, true/false parsing, stale-closure fixes, exhaustive-deps lint cleanup |
| #4 | chore(deps): upgrade Next 14.0.0 → 14.2.35 + postcss | Sep 18, 2026 | Security bumps (SSRF/cache-poisoning/DoS + postcss path-traversal/XSS). Audit went from 16 vulns → 1 (remaining needs Next 15) |
| #2 | Refine TTS… | Aug 22, 2026 | Keep speech playing after menu close, split question/answer narration, better voice + state handling |
| #1 | (session tools) | Aug 21, 2026 | TTS, prev/next, answer review, Google search in sessions |

There was also a closed #3 (external patch attempt). Recent commits show a heavy “review findings” pass — data races, auth/sync correctness, session edge cases, XSS hardening (KaTeX trust disabled), etc. The owner is clearly doing careful self-review and hardening.

### Live site: [stoptalkingishh.github.io/openquiz](https://stoptalkingishh.github.io/openquiz/)

The site is **up and looking polished**. Clean light UI with:

- Top nav: Home / Quizzes / Library / Profile + streak/XP indicators
- Daily goal progress bar + “Sprint” countdown
- Six mode cards: **Learn**, **Drill**, **Exam**, **Mistakes**, **Test**, **Match**
- “Today’s Focus” word chips (contend, dogmatic, ambiguous…)
- Bottom mobile-style nav

It currently runs in guest mode (localStorage). Google sign-in + Drive sync is optional and only activates if the owner has set the two `NEXT_PUBLIC_GOOGLE_*` secrets in Actions.

**Notable strengths**
- Solid static-export + GitHub Pages workflow
- Thoughtful local-first design with optional cloud
- Recent security/dependency and correctness hardening
- Good UX for a personal/education project (modes, stats, TTS, share links)

**Possible areas to poke at if you want to dig deeper**
- Whether Google OAuth secrets are actually configured on the live deploy
- Behavior of share links with large custom quizzes / images
- Multi-user localStorage edge cases (the recent PRs addressed several of these)
- Accessibility / keyboard support in the session UIs
- Any remaining Next 14 advisories that only affect non-static paths

Want me to dive into a specific part next — code structure, a particular mode, the deploy workflow, the Google Drive integration, or try exercising the live app more thoroughly?

---

**User**

lets go ahead and get a hand off doc of new PRs that need to be  made and addressed to make the page better. lets do a deep dive in what can be done and fixed. Lets also see what features we are missing that similar big web pages have that we lack for study and quizzing.

---

**Grok**

**OpenQuiz Handoff Document — Improvement PRs & Feature Roadmap**  
*Date: September 18, 2026*  
*Repo: https://github.com/stoptalkingishh/openquiz*  
*Live: https://stoptalkingishh.github.io/openquiz/*

This document is a prioritized handoff of **new PRs that should be opened**, bugs/edge cases still worth fixing, and **missing features** relative to Quizlet, Anki, Knowt, and similar study platforms. It is based on a deep review of the current codebase (`app/lib/session.ts`, `db.ts`, components, recent merged PRs #1–#6), the live static site, and competitive feature analysis.

---

### 1. Current State Snapshot

**Strengths (already solid)**
- Fully static Next.js 14 export → zero-server GitHub Pages deploy.
- Local-first (localStorage) + optional Google Drive sync (`drive.file` scope).
- Multiple study modes: Learn, Drill, Exam, Mistakes, Test, Match.
- Basic SRS (strength + nextDue intervals: 10m / 8h / 2d / 5d).
- Custom quiz creation (LLM JSON paste + manual builder for MC / T-F / flashcard / simulation).
- TTS, session tools (prev/next, review, Google search), folders, share links.
- Recent hardening (PRs #4–#6): Next 14.2.35 security, data races, user-scoped progress, QuotaExceeded, id dedupe, KaTeX trust off, tabnabbing.

**Tech debt / constraints**
- No real FSRS/SM-2 scheduler (simple strength formula).
- No offline service worker / PWA.
- No mobile native apps (responsive web only).
- No community content discovery beyond static official sets + local public flag.
- Share URLs can bloat with embedded custom quizzes + images (500 KB cap helps but is still fragile).
- Google OAuth secrets may not be configured on the live deploy (guest mode only).

---

### 2. Recommended New PRs (Prioritized)

#### Priority 1 — Correctness, Reliability & UX Polish (ship soon)

| PR Title (suggested) | Scope | Why | Effort |
|----------------------|-------|-----|--------|
| **Improve SRS scheduling to FSRS-lite or SM-2** | Replace the simple `strength += 0.15 / -= 0.2` + fixed intervals in `session.ts` with a proper spaced-repetition algorithm (at least SM-2 or a simplified FSRS). Expose “Again / Hard / Good / Easy” ratings in Learn mode. Persist interval history. | Competitors (Anki, Knowt, modern Quizlet Plus) win on retention. Current algorithm is too aggressive/early for long-term vocab. | Medium |
| **PWA + offline support** | Add `next-pwa` or manual service worker, cache official sets + shell, make localStorage the offline source of truth. Manifest + install prompt. | Quizlet/Anki/Knowt all advertise offline study. Static site is already perfect for this. | Medium |
| **Export / Import (Anki .apkg, CSV, JSON, Quizlet text)** | Full round-trip: export progress + quizzes as JSON/CSV; import Anki decks (via existing community tools or simple text), Quizlet delimited text, and the existing LLM JSON. | Data ownership & migration are table stakes for serious users. | Medium |
| **Share link robustness** | Compress or store large custom quizzes in Drive (or a short-lived pastebin-style static file) instead of embedding everything in the URL. Keep the current embed path for small sets. | Large share URLs break, hit browser limits, and look ugly. | Medium |
| **Accessibility & keyboard pass** | Full keyboard navigation in sessions, ARIA labels, focus management, reduced-motion support, high-contrast theme. Screen-reader testing on QuestionCard / SessionMenu. | Education tools must be accessible; currently light on a11y. | Small–Medium |
| **Empty states & first-run experience** | Better empty Library / Quizzes screens, onboarding tooltip or short tour, “Import sample SAT set” button, clearer guest vs signed-in messaging. | Live site still feels sparse for new users. | Small |

#### Priority 2 — Feature Parity with Big Players

| PR Title | Scope | Competitive gap | Effort |
|----------|-------|-----------------|--------|
| **Write / Spell / Typed-answer modes** | Add a free-response “Write” mode (type the definition or the word) and optional spell-check mode. Score with fuzzy matching. | Quizlet classic modes; Anki cloze + typing. Current app is mostly multiple-choice + recall. | Medium |
| **Better adaptive Learn path** | Use progress + recent mistakes to generate a daily “Study path” (already partially present in home “Today’s Focus”). Surface “X cards due today” and one-click start. | Quizlet Learn + Spaced Repetition; Anki due queue. | Small–Medium |
| **Progress analytics dashboard** | Heatmap of study days, retention curve, weakest words, session history, predicted mastery date. Profile page is currently thin. | All major apps have this. | Medium |
| **Image occlusion / diagram labeling** | Support for image cards with clickable regions or drag-label (especially useful for Security+ diagrams and anatomy). | Quizlet Plus, Anki image occlusion. | Large |
| **Cloze deletion support** | Native `{{c1::word}}` style cloze in both vocab and generic questions. | Anki core feature. | Medium |
| **Audio / pronunciation polish** | Prefer better voices, allow custom audio upload per card, auto-pronounce on flip, support for non-English TTS. | Quizlet language support is strong. | Small–Medium |
| **Folders + tags + search improvements** | Nested folders, tags on quizzes/words, full-text search across Library + Quizzes, filter by status/strength. | Quizlet organization. | Medium |

#### Priority 3 — Growth & Differentiation

| PR Title | Scope | Notes |
|----------|-------|-------|
| **Community / public sets browser** | Static or Drive-backed public set gallery with search, categories, “fork this set”. | Quizlet’s biggest moat is the library. Even a small curated + user-uploaded catalog helps. |
| **AI generation in-app (optional)** | Client-side or proxy LLM call (user provides key) to turn notes/PDF text into the existing JSON schema. Or keep the “paste JSON” flow but add a one-click prompt copy. | Quizlet Magic Notes / Knowt AI are now expected. Stay local-first. |
| **Study with friends / shared progress** | Simple shareable live session or “study group” via Drive folder sharing. | Quizlet Live / Study with Friends. Lower priority for solo-first product. |
| **Dark mode refinements + themes** | Current light UI is clean; add true dark theme persistence, optional cosmic/starfield (README mentions it). | Polish. |
| **Mobile bottom-sheet session UI** | Improve touch targets, swipe gestures for next/prev, larger answer buttons. | Responsive but can feel desktop-first. |

#### Priority 4 — Hardening & Housekeeping (quick wins)

- Guard against empty official sets / missing `ru` fields more aggressively in UI.
- Rate-limit or debounce rapid answer submissions that still race the write queue.
- Add basic unit tests for `buildSession`, `updateProgress`, `normalizeImportedQuizItems`.
- Document the exact JSON schemas (vocab + question) more prominently in README and in-app.
- Confirm / document whether Google Client ID + API key secrets are set for the live deploy.
- Consider migrating the remaining Next 14 advisory by planning a careful Next 15 + React 19 upgrade later (static export path is mostly safe today).

---

### 3. Feature Gap Analysis vs Major Competitors (2026)

| Capability | OpenQuiz (today) | Quizlet | Anki | Knowt / similar free alternatives |
|------------|------------------|---------|------|-----------------------------------|
| Real spaced repetition (FSRS/SM-2) | Basic strength | Limited / paid | Best-in-class | Yes (varies) |
| Offline / PWA | No | Partial (apps) | Full | Partial |
| Write / typed answer mode | No | Yes | Yes | Yes |
| Community library | Official sets only | Massive | Strong shared decks | Growing |
| AI card generation | External LLM + paste | Paid Magic Notes | Add-ons | Free tier common |
| Image occlusion / diagrams | Images only | Paid | Excellent | Limited |
| Cloze deletion | Partial (sentence blank) | Limited | Core | Limited |
| Progress analytics | Basic | Good | Excellent | Good |
| Mobile apps | Responsive web | Native | Native | Native |
| Export (Anki/CSV) | Limited | Limited | Excellent | Yes |
| Collaboration / Live | None | Strong | Weak | Weak |
| Open source + local-first | Yes (core strength) | No | Yes | Mixed |

**OpenQuiz’s unique advantages to lean into**
- 100 % free, open-source, static, no ads, no paywall.
- Google Drive as personal cloud (no third-party backend).
- Extremely easy LLM → JSON → full suite of modes.
- Already has Security+ content + SAT vocab side-by-side.

---

### 4. Suggested PR Sequencing (next 4–6 weeks)

1. **Week 1**: SRS upgrade + empty-state / first-run polish + a11y keyboard pass.  
2. **Week 2**: PWA/offline + export/import (JSON/CSV first, Anki later).  
3. **Week 3**: Write mode + better daily due queue + progress dashboard.  
4. **Week 4+**: Share-link compression, cloze support, community browser, optional client-side AI helper.

---

### 5. How to Use This Handoff

- Open issues or draft PRs from the tables above; reference this doc.
- For each PR, keep the existing verification style: `npm run build` (16 static pages) + `npm run lint` clean.
- Prefer small, reviewable PRs (the recent #4–#6 style worked well).
- Preserve the local-first + static-export constraint — do not introduce a required backend.

If you want, I can next:
- Draft the exact GitHub issue / PR description for any of the Priority 1 items,
- Sketch the new SRS algorithm in code,
- Or produce a more detailed technical design for PWA + offline or the Write mode.

Just say which one to start with.

---

**User**

lets look it over again the newest version is up.

---

**Grok**

**Updated review — newest version (as of ~Sep 19, 2026)**

There’s been a lot of movement since the last look. The live site and a large feature branch now include most of the Priority 1–2 items from the earlier handoff.

### Current state

| Area | Status |
|------|--------|
| **Live site** (`stoptalkingishh.github.io/openquiz`) | Updated — shows **Write** mode + **Community** nav |
| **`main` branch** | Still at the earlier hardening work (PR #6 merge). ~22 commits |
| **`feat/polish-a11y` branch** | Far ahead (~65 commits). This is where the new features live |
| **Open PRs** | None |

The live GitHub Pages deploy appears to be serving a build that already includes several of the new features (Write + Community), even though `main` itself has not fully caught up yet.

---

### What’s new (mostly on `feat/polish-a11y`)

These map almost 1:1 to the previous recommendations:

| Feature | PR / Commit theme | Notes |
|---------|-------------------|-------|
| **SM-2-lite SRS** | `#7` / `feat/srs-sm2` | Replaces the old strength formula with difficulty ratings (Again/Hard/Good/Easy style). Tests updated. |
| **Write mode** (typed answers) | `#8` / `feat/write-mode` | New home card + session route. |
| **Import / Export** (JSON, CSV) | `#9` / `feat/import-export` | Progress + quizzes. |
| **Progress analytics** | `#11` / `feat/analytics` | Dashboard work. |
| **PWA + offline** | `#12` / `feat/pwa-offline` | Service worker / offline support. |
| **Share-link robustness** | `#13` / `feat/share-robustness` | Strip images, guard oversize payloads. |
| **Cloze deletion** | `#14` / `feat/cloze` | Native cloze support. |
| **Folders + tags + search** | `#15` / `feat/folders-tags-search` | Organization improvements. |
| **Community browser** | `#16` / `feat/community-browser` | Live Community page with official sets + filters (SAT / Security+ / Community). |
| **In-app AI generation** (BYOK) | `#17` / `feat/ai-generation` | Bring-your-own-key generation. |
| **Vitest + unit tests** | `#18` / `chore/tests` | Core tests for session/SRS etc. |
| **A11y polish** | `feat/polish-a11y` itself | Keyboard nav, first-run hint, reduced motion, ARIA labels. |

New top-level routes/structure visible:
- `app/community/`
- Write mode on the home screen
- Vitest in `package.json` (`"test": "vitest run"`)

---

### Live site observations

- **Home**: 7 mode cards now — Learn, Drill, Exam, Mistakes, Test, **Write**, Match.
- **Nav**: Home · Quizzes · **Community** · Library · Profile (top + bottom).
- **Community page**: Search + category chips (All / SAT Vocabulary / CompTIA Security+ / Community). Official sets shown with “Study” buttons and source notes (e.g. MIT-licensed Security+ content).
- Daily goal / Sprint / Today’s Focus still present.
- Guest mode still the default experience.

---

### What’s still open / next gaps

Most of the earlier Priority 1–2 list has been implemented on the feature branch. Remaining higher-value items:

1. **Merge `feat/polish-a11y` → `main`** and ensure the GitHub Pages workflow deploys the full set cleanly.
2. **Image occlusion / diagram labeling** — still missing (useful for Security+ diagrams).
3. **True Anki `.apkg` import** — current export is JSON/CSV; full Anki package support would be a nice power-user addition.
4. **Spell mode** (or stricter typed scoring) as a sibling to Write.
5. **Deeper analytics** (retention curves, predicted mastery, study heatmap) if the current dashboard is still thin.
6. **Mobile gesture polish** (swipe next/prev, larger touch targets in sessions).
7. **Confirm Google Drive secrets** are set on the production deploy so signed-in sync actually works.
8. **README refresh** — the root README still describes the older 4-mode feature set and doesn’t mention Write, Community, PWA, SM-2, AI generation, etc.

---

### Suggested immediate actions

1. Open a PR from `feat/polish-a11y` → `main` (or fast-forward) and verify the static export + Pages deploy.
2. Smoke-test on the live site after merge:
   - Write mode end-to-end
   - Community search/filters
   - Offline / PWA install
   - Import/export round-trip
   - SRS rating flow (Again/Hard/Good/Easy)
3. Update the README to match the new feature set.
4. Decide whether image occlusion or Anki import is the next big feature.

The project has moved very quickly from “solid base + hardening” to “near feature parity with the free tiers of Quizlet/Knowt-style apps,” while staying fully static and local-first. Nice progress.

Want a deeper dive into any specific new piece (SRS implementation, Write mode, Community, PWA, AI generation, or the remaining gaps)?

---

**User**

I have made multiple iterative fixes and advancements. check the newest version and let me know know what can be fixed and what other big features can be added that are similar to quizlet and the like.

---

**Grok**

**Newest version review (Sep 19, 2026)**

`main` has absorbed the big feature wave (PRs #7–#18 + #10 polish). The live site reflects most of it. Here’s the current picture and what’s still worth fixing / adding.

---

### What’s live and working well

| Area | Status on live site |
|------|---------------------|
| Study modes | Learn, Drill, Exam, Mistakes, Test, **Write**, Match |
| Navigation | Home · Quizzes · **Community** · Library · Profile |
| Community | Search + category filters (SAT / Security+ / Community); official sets with Study buttons |
| Profile / Analytics | Guest card, Day Streak, Answers Today, Sessions / Accuracy / Weak Words, 90-day activity heatmap, Weakest Words, Export |
| Quizzes page | Search (name/description/tags), Folders, Select / Start / Test / Match |
| Home | “Daily Answer Goal”, lifetime mastered, Today’s answers, Today’s Focus chips |
| Other claimed merges | PWA/offline, import/export (JSON/CSV), cloze, share robustness, AI generation (BYOK), folders/tags, a11y polish, Vitest |

The product has moved from “solid base” to something that feels competitive with free tiers of Quizlet/Knowt-style apps while staying static + local-first.

---

### Things that still need fixing / polishing

1. **README is outdated**  
   Still lists only 4 modes and the old SRS description. Doesn’t mention Write, Community, PWA, SM-2, AI generation, analytics, import/export, cloze, etc. Highest-ROI doc fix.

2. **SRS implementation consistency**  
   Commits claim SM-2-lite with difficulty ratings, but the core `updateProgress` path still looks like the older strength formula in places. Worth verifying end-to-end:
   - Are Again / Hard / Good / Easy ratings actually shown in Learn?
   - Are intervals and `nextDue` computed with the new algorithm everywhere (including Write / Test / Mistakes)?
   - Do unit tests still match the live algorithm?

3. **Google Drive secrets on production**  
   Guest mode works; signed-in sync only works if the two `NEXT_PUBLIC_GOOGLE_*` secrets are set in Actions. Confirm and document.

4. **Empty / first-run states**  
   Profile and Library still feel sparse for brand-new users (“No weak words yet”). A short onboarding or “Import sample set” CTA would help.

5. **Share + large payloads**  
   Robustness work landed, but edge cases (very large custom quizzes + images, very long share URLs) are worth a focused QA pass.

6. **Mobile session UX**  
   Touch targets, swipe next/prev, and answer-button size in Write / Learn still feel desktop-first.

7. **Tree / deploy hygiene**  
   Some GitHub tree views and raw files briefly lagged the commit history. After the next push, confirm the Pages deploy is fully in sync with `main`.

8. **Accessibility follow-through**  
   Keyboard nav and ARIA were added; a quick screen-reader + reduced-motion pass on QuestionCard / SessionMenu / Write input would close the loop.

---

### Big features still missing vs Quizlet / Anki / Knowt (good next targets)

These are the highest-impact gaps that similar products use to differentiate:

| Priority | Feature | Why it matters | Rough effort |
|----------|---------|----------------|--------------|
| **P0** | **Image occlusion / diagram labeling** | Security+ and STEM sets need it; Anki/Quizlet Plus have it | Large |
| **P0** | **True Anki `.apkg` import** (and better export) | Power users migrate decks; current JSON/CSV is good but incomplete | Medium–Large |
| **P1** | **Spell mode** (or stricter typed scoring in Write) | Classic Quizlet mode; forces active production | Medium |
| **P1** | **Audio / Podcast-style review** | Quizlet’s 2026 “Podcasts” + lecture recording trend; turn a set into spoken review | Medium |
| **P1** | **Deeper adaptive Learn path** | “X cards due today” + one-click start that only shows overdue/weak items; closer to real Anki queue | Small–Medium |
| **P2** | **Live / Study-with-friends** (even a simple shared progress or race mode) | Quizlet Live / Study With Friends; high engagement | Large |
| **P2** | **In-app conversational tutor (Socratic, BYOK)** | Replacement for discontinued Q-Chat; stay local-first with user API key | Large |
| **P2** | **Charms-style mini-game or extra game modes** | Extra retention + streak fuel beyond Match | Medium |
| **P3** | **PDF / notes → cards** (client-side or BYOK) | Magic Notes / Knowt-style; you already have AI generation — extend it to file drop | Medium |
| **P3** | **Starfield / true dark theme polish** | README still advertises “cosmic UI”; make it consistently available | Small |

---

### Suggested next 2–3 PRs

1. **Docs + consistency**  
   - Refresh README to the real feature set  
   - Verify SM-2-lite is the single source of truth for progress updates and ratings UI  
   - Confirm Google secrets + PWA install prompt on the live deploy  

2. **Image occlusion (or Anki import)**  
   Pick one power-user differentiator and ship it cleanly.

3. **Spell mode + tighter Write scoring**  
   Completes the classic Quizlet mode set and strengthens active recall.

---

### Bottom line

You’ve closed most of the earlier Priority 1–2 list. The live product now has Write, Community, analytics, folders/tags, import/export, PWA, cloze, and more. The remaining work is:

- Polish and correctness (README, SRS consistency, mobile/a11y, Drive secrets)
- One or two “big” differentiators that Quizlet/Anki users still miss (image occlusion, real Anki import, audio review, or a lightweight tutor)

If you want, I can next:
- Draft a concrete PR description for the README + SRS audit, or  
- Sketch the data model / UX for image occlusion or Anki `.apkg` import, or  
- Do a focused live-site QA pass on Write / Community / Profile analytics.  

Just say which direction you prefer.

---

**User**

lets review the latest sate of the project and lets make a new hand off also look at the PRs in the repo. verify the readme and the other documentation.

---

**Grok**

**OpenQuiz Handoff — Latest State (Sep 22, 2026)**

**Repo:** https://github.com/stoptalkingishh/openquiz  
**Live:** https://stoptalkingishh.github.io/openquiz/  
**Branch:** `main` (~115 commits)  
**Open PRs:** none (all recent work merged)

---

### 1. Project snapshot

OpenQuiz is now a mature, fully static, offline-capable PWA: Next.js **15.5.24**, TypeScript, Tailwind, Framer Motion, Vitest, AGPL-3.0-or-later.

| Area | Status |
|------|--------|
| Study modes | Learn, Drill, Exam, Mistakes, Test, **Write**, Match |
| SRS | SM-2-lite with **Again / Hard / Good / Easy** |
| Content | SAT vocab + **Security+ SY0-701** + **Network+ N10-009** |
| Org | Folders, tags, searchable Library + Community |
| AI | BYOK (OpenAI-compatible) + **Gemini via Google OAuth** (no key) + multi-quiz planning, PDF upload, revision/augmentation |
| Sharing | URL embed (capped) + **Google Drive publications** + Picker + “My sharing list” |
| Analytics | Daily goal, streak, accuracy, weak words, 90-day heatmap |
| Storage | Guest localStorage + optional Drive sync (`drive.file`) |
| PWA | Service worker, offline shell + official data |
| Legal | Terms, Privacy pages; AGPL + commercial option |

Live home still shows the full mode grid, Community (with Network+ filter + Drive open buttons), Profile analytics, etc.

---

### 2. PR history (recent, all merged)

No open PRs. Recent closed/merged activity on `main`:

| PR | Theme |
|----|--------|
| **#40** | AI JSON quiz augmentation |
| **#39** | Google Analytics tracking |
| **#38** | Quiz sharing workflow + Drive publications / live linked quizzes |
| **#36** | AI study-plan field labels |
| **#35** | PDF upload worker config |
| **#34** | AI quiz revision (retain sources, multi-quiz from course material, combined tests) |
| **#33 / #30 / #28 / #27** | Gemini reliability, OAuth scope, Google-account fallback |
| **#32 / #31** | Custom quiz edit on cards + research search |
| **#29** | AI provider/model reset + copy |
| **#26** | Terms, privacy, commercial licensing notices |
| **#25** | CompTIA Network+ N10-009 content |
| **#24 / #23 / #21** | SRS migration, a11y, review fixes |
| **#22** | **README rewrite** (now matches product) |
| **#20 / #19** | Live regressions, session/sync/offline hardening |
| **#7–#18 + #10** | Earlier wave: SM-2, Write, PWA, Community, import/export, cloze, analytics, folders/tags, AI BYOK, tests, polish |

Earlier foundation: static export, Drive sync, Security+, Match/Test, TTS, etc.

---

### 3. Documentation verification

#### README (`README.md`) — **good / largely current**

- Matches live feature set: 6 modes + Match, SM-2-lite ratings, analytics, Community, cloze, import/export, AI BYOK, PWA, Drive sync.
- Documents Network+ + Security+ content.
- Detailed Drive sharing / Picker / publication model.
- Badges: Next.js 15, AGPL-3.0-or-later, GitHub Pages.
- Live URL present.

**Minor gaps / nits to fix in a small docs PR:**

1. **Gemini OAuth path** — README still centers “bring your own key” / OpenAI-compatible; Gemini-via-Google-account (no API key) is a major recent feature and should be called out explicitly under AI generation.
2. **PDF → quiz** — `pdfjs-dist` is in dependencies and PDF worker fixes landed; README does not clearly document “upload PDF / notes → AI quiz.”
3. **Multi-quiz AI planning / combined tests / revision** — recent (#34, #40); only partly reflected.
4. **Google Analytics** (#39) — optional; mention if baked into the public deploy (privacy implications).
5. **Badge vs package** — badge says Next.js 15; `package.json` is `15.5.24` — fine, just keep in sync.
6. **License section** — confirm README states AGPL-3.0-or-later + commercial option as clearly as `LICENSE` / legal PR.

#### Other docs / legal

| File / route | Status |
|--------------|--------|
| `LICENSE` | Full AGPL-3.0 text (switched from MIT) |
| `app/terms`, `app/privacy` | Present (from legal PR #26) |
| `THIRD-PARTY-NOTICES.md` | Present |
| `package.json` `"license"` | `"AGPL-3.0-or-later"` — consistent |
| In-app Community copy | Clear that “sharing list” ≠ public discovery; Drive open buttons |

**Recommendation:** One short **docs polish PR** that adds Gemini OAuth, PDF upload, multi-quiz AI, and GA notes so README stays the single source of truth.

---

### 4. What’s solid vs still worth fixing

**Solid**
- Feature surface is competitive with free Quizlet/Knowt-style tools while staying static + local-first.
- README is no longer the outdated “4 modes” version.
- Sharing model is carefully scoped (private folder vs publication files, Picker, no permission changes by the app).
- SRS, Write, Community, Network+/Security+, PWA, and AI paths have gone through multiple fix passes.

**Fix / polish candidates**

| Priority | Item |
|----------|------|
| P0 | README updates (Gemini, PDF, multi-quiz AI, GA) |
| P0 | Confirm production secrets: `NEXT_PUBLIC_GOOGLE_CLIENT_ID`, `API_KEY`, optional `APP_ID`, and whether GA measurement ID is intentional |
| P1 | End-to-end QA: Drive publish → second account Picker → study linked quiz; Gemini OAuth generate; PDF → quiz |
| P1 | Mobile session UX (Write input, answer targets, swipe) |
| P1 | Empty states / first-run (Profile, Library, no quizzes) |
| P2 | Image occlusion / diagram labeling (still the biggest content gap for Security+/Network+) |
| P2 | Anki `.apkg` import (power-user migration) |
| P2 | Spell mode or stricter Write scoring |
| P3 | Audio/podcast-style review; deeper “due today” queue UI |

---

### 5. Suggested next handoff work (new PRs)

1. **`docs/readme-ai-and-sharing`**  
   - Document Gemini OAuth (no key), PDF upload, multi-quiz plan/revision, combined tests, GA if enabled.  
   - Double-check license + commercial option wording.

2. **`qa/drive-gemini-pdf`** (or issues + fixes)  
   - Cross-account Drive share/Picker  
   - Gemini generate + fallback  
   - PDF worker on all browsers  
   - SRS rating path in Learn + simulation questions  

3. **`feat/image-occlusion`** (or Anki import)  
   - Highest remaining feature parity gap vs Anki/Quizlet Plus for cert content.

4. **`fix/mobile-session-ux`**  
   - Touch targets, Write keyboard, reduced-motion already started — finish on real devices.

---

### 6. Quick reference

| Item | Value |
|------|--------|
| Framework | Next.js 15.5.24, static export |
| License | AGPL-3.0-or-later (+ commercial option) |
| Tests | `vitest run` |
| Lint | `eslint . --cache=false` |
| Live | https://stoptalkingishh.github.io/openquiz/ |
| Open PRs | None |

---

**Bottom line:** The project has moved from “feature wave in progress” to “feature-complete core + iterative AI/sharing polish.” Documentation (especially README) is largely aligned; the main doc gap is newer AI paths (Gemini, PDF, multi-quiz). No open PRs. Highest-value next steps are a small docs PR, production secrets/QA pass on Drive + Gemini + PDF, then one big differentiator (image occlusion or Anki import).

I can draft the exact README diff for the docs PR, or a focused QA checklist for Drive/Gemini/PDF, if you want to go straight into implementation next.

---
