# PROGRESS — No Vacancies

## Update (2026-11-28): back to the motel

Trizzy said the Bureau redesign "took the soul out of the app" and that it worked better as a run-down motel like the people would live in. So it's rebuilt as Room 6, keeping every fix from PR #102.

- **The world:** the room itself. A neon sign with a NO that keeps going out, key tags for nav, the house rules screwed to the door with Sydney's ballpoint notes ("Registered: 1. Sleeping here: 4."), the guest register, a CRT for the scene image, the motel notepad for the prose, a pink carbon guest folio that tallies the story threads, and a checkout slip stamped by ending type.
- **Honest score:** 8/10. It feels lived-in again and every line is from canon. It loses points because Builder, Settings and Debug are still the plain dark UI under the sign.
- **Weakest part:** the folio's thread tallies are mostly empty dashes early in a run. That's accurate, but quiet.
- **Gates:** lint, check 0/0, smoke, narrative 119/119, unit 210, demo-reliability E2E 15 (+1 live skipped), flows E2E 6. Two rounds of screenshots at laptop and phone size, 0 console errors and no overflow. Round 1 fixed stretched nav tags on phone, a wrapped folio header, a coffee ring over the letterhead, and blank zero rows. Round 2 was clean.
- **Vercel:** still blocked. Only this project fails ("Resource provisioning failed" before the build starts), while other projects on the same Hobby team deploy fine. I set framework to SvelteKit (it was blank) and the function defaults to standard memory in iad1. Changing the build machine needs a team owner, so the fix is Trizzy switching **Build Machine → Standard** in Project Settings → Build and Deployment.

## Morning report (2026-11-27)

**Status: code done; preview blocked.** Everything is committed on `claude/project-thread-q83f8k` (PR #102, merged to main on 27 Nov). The one Definition-of-Done line that fails is **"deployed to a private preview link that you opened and verified"**. Every Vercel deploy on this project fails with "Resource provisioning failed" before the build starts. That includes a plain redeploy of the current production build, so it is not this branch's code.

- **The world:** Sydney's credit report from the Bureau of Uncredited Labor. Her score is "N/A: not enough credit history in consumer's own name", because every bill she paid got credited to someone else.
- **Preview link:** none working (see Blockers). The branch alias would be `no-vacancies-git-claude-project-thread-q83f8k-phazzies-projects.vercel.app` once Vercel builds again. Previews on this team need a Vercel login, so they stay private.
- **Honest score:** 7/10. The world holds on Home, Play and Ending, and the live balances sidebar makes the story's hidden state visible for the first time. It loses points because Builder, Preferences and Audit Log are only relabeled, not rebuilt, and because nobody has seen it live.
- **Boldest part:** the Drug screen field on the report: "Positive. So is everyone in the room. Hers is the only one that pays rent." This is the line that could embarrass you.
- **Weakest part:** the creator/operator pages (Builder, Preferences, Audit Log). They are the old dark UI under the new masthead.

### Choices I made that you should check
1. **Nav labels:** Home is "Summary", Play is "Statement", Ending is "Final Report", Settings is "Preferences", Debug is "Audit Log". Builder kept its name because it's a creator tool.
2. **Button labels:** "Begin Story" is now "Begin Statement", "Play Again" is "Open a new period", "Share Ending" is "Request a copy (share)", and "Restart Run" is "Void & reopen file".
3. **Bureau Remarks:** the home page lists the first six lines from the story's own voice-ceiling lines in `prompts.ts`. No new invented lines.
4. **Accounts table:** written from story canon ($65 due by 11, $47 on hand, 6:47, Trina's referral money, Dex relaying). The labels "Floor-space dispute" and "Confidences resold" are mine.
5. **Ending statuses:** loop is "Revolving", shift is "Dispute accepted", exit is "Closed by consumer, balance transferred to consumer", and rare is "Acknowledged by co-signer". Each one reuses the ending lines already in the prompt.
6. **Merged:** PR #102 was merged to main on 27 Nov under the merge standard. Production still serves the old build because every Vercel deploy fails (see Blockers).

### Blockers and what's needed
- **Vercel "Resource provisioning failed"** on every deploy (git-triggered, API-created, and a redeploy of production). Open the project in the Vercel dashboard and check for a usage/billing hold or a paused project. I didn't touch billing (that would spend money).
- **XAI_API_KEY:** a real playthrough on a preview needs this key set for Preview in Vercel.

## Definition of Done

| Line | Result |
|------|--------|
| Builds and starts, no console errors | ✅ `npm run build` OK; 0 console errors in a scripted playthrough at both sizes |
| Clicked every main feature | ✅ Home → Begin Statement → 3 responses (click + keys) → Final Report → Open a new period; share fallback; Preferences; Audit Log; Builder login → generate → QA → download (see `tests/e2e/flows/main-flows.spec.js`) |
| Nothing that worked before is broken | ✅ lint, check (0/0), smoke, narrative 119/119, unit 206, demo-reliability E2E 15 (+1 skipped live), flows E2E 4 |
| No placeholders / dead links / "coming soon" | ✅ |
| Screenshots at phone + laptop after last change | ✅ two critique rounds (round 1 fixed invisible section headers, a stamp colliding with the file IDs, and choice key boxes; round 2 changed the score glyph to N/A) |
| Private preview opened and verified | ❌ Vercel provisioning failure (see Blockers) |
| Committed on its own branch | ✅ `claude/project-thread-q83f8k` |
| README: what it is, how to run, what's rough | ✅ |

## Log
- Build fix + shakedown + main-flow E2E suite (see CHANGELOG "Build restore + full shakedown").
- World pitch: (1) Sydney's credit report (picked), (2) the motel's lost-and-found log, (3) a 911 dispatch log where every call is "no incident". The obvious version I rejected was a neon motel-noir hero with Begin Story and three feature cards. I picked the credit report because the story already speaks its language ("respect is still in collections", "a loan with hidden interest", "The Emotional Accountant").
- Review follow-up: fixed four Sourcery/Codex rate-limiter findings (double resolve on handler error, per-request GC scans, image status GETs eating quota, unguarded readiness probe) and reformatted the new test files to the repo's 4-space Prettier config. 210 unit tests pass.
