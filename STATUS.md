# STATUS — what shipped, where, and what's open

The log. CLAUDE.md holds the rules; this file records each release. **A new entry goes on top every time a packet (or a request Joel ships without one) reaches staging or production**, with:
- date;
- packet ID;
- where it went;
- branch;
- commit;
- cache version;
- what was built;
- what deviated from the packet;
- open items.

Newest first. Entries from Oct 6 to Oct 9, 2026 and the "Earlier releases" section were written afterwards from git history.

---

## Now and next (updated 2026-12-03 · production v383)

**Live now**
- The site, v383, served by Cloudflare Pages. `www.` sends visitors to the bare domain with a 301, keeping the query
  string (Dec 1).
- The iPhone / iPad app: 1.0 on the App Store since Nov 19. 1.0.1 (build 38000, the iPhone portrait lock) was approved
  Dec 1 and releases automatically. Its log is in the knuckleball-app repo's STATUS.md.
- The landing page has the App Store badge (v381).

**Waiting on Joel**
- **The two-phone C1 check:** shared charting on two phones, one calling and one charting outcomes (C1 Stages B and C,
  v375-v379). It has only been checked in the browser.
- **Google Search Console:** the "Page with redirect" validation started Dec 1 (7 pages). Forward the result email.
  Planned redirects (http, `/index.html`, `/login`) may stay listed; that's fine.
- **Once 1.0.1 is on his phone:** on an iPhone the app stays upright; on an iPad it still turns. The App Store page shows
  the V1 screenshots and the Header and Search Results artwork.
- **App Store privacy label and Play Data safety:** add "Date of birth" (F2 Stage 3).
- **The opening film** in the store app on an iPhone and an iPad, signed out (F2 Stage H).
- **Head coaches confirm their team's level** (the card on Home). Reader versions and the rest card depend on it.
- **operator.html:** open it once and see the Facilities list (R7 Stage B).
- **F1-C2's privacy sentence** (DRAFT in `privacy.html` on its branch) needs approval.
- **Test emails to `nate+…@knuckleballonline.com` bounce.** Either turn on Subaddressing in Cloudflare Email Routing and
  take `nate+chaoscoach@` / `nate+chaosparent@` off Resend's suppression list, or use Gmail plus addresses.
- **Earlier phone checks still listed:** nobody has written down that these were done.
  - The iPhone airplane-mode check on Cloudflare Pages.
  - The History feed and the bar on the phone.
  - U15 on the phone.
  - Change Email retry.
  - Safari Share → Print on a report (SR1 Stage G).
  - The three report emails in Gmail and Apple Mail (SR1 Stage F, acceptance 21).
- **Staging test data:** decide when to remove it.
  - Logins: `feed-coach-*` / `feed-pitcher-*`, `u15-*`.
  - The DS1 demo when the demo ends (teardown, or change the shared password).

**On hold (Joel)**
- **Android:** Play upload of 1.0.1 (versionCode 38000), the store art upload, App content forms and App access.
  Joel is skipping Android for now (Dec 1).

**Next up, in order**
1. **Phase 5: finish the hosting move.** Cloudflare serves the domain, but these are still to do:
   - GitHub Pages is still published (status "built"), so unpublish it;
   - the repo is still public: make it private (the Pro plan);
   - then confirm Protect-Main and a Cloudflare deploy;
   - remove CNAME and update DEPLOY.md, CLAUDE.md and README.
2. **F1-C2 (coach roster threads):** parked on `f1c2-roster-threads` (local only). The staging DB migration is applied.
   Still to do:
   - rebase onto today's main (v382; the next cache is v383);
   - finish the browser walkthrough and get the privacy text approved;
   - backup, the production migration, merge.
3. **A player's report contacts on phones:** the contacts panel is reachable only on iPad / computer since N1 Stage B.
   Suggested: Report contacts in Pitcher settings.
4. **Voice in the Play Store Android app:** needs a native text-to-speech plugin in the app shell, which is a new
   dependency. Not started.
5. **Old writes to remove:** once cached apps (v336 and earlier) have updated, a migration removes the direct
   `pitch_types` write and `coach_set_pitch_types` (U15 decision 2).
6. **Fix a staging test:** `supabase/tests/live_game_r3b.sql` needs new fixture pitchers, because one it uses left the
   team on staging.

---

## 2026-12-03 · Coach roster and Home, birthday required, level spacing (no packet; Joel's request) · **production** (PR #174, merge `31a355c`), branch `ui-small-dec3`, cache `kb-shell-v383`

- **Built:**
  - **Roster:** a full-width **+ Add Pitcher** under the list (`rosterAddPitcherBtn`). A facility side opens the Join
    Codes sheet; a team's head coach goes to the pitcher invite link in Account. Hidden for assistants and archived
    teams.
  - **Facility roster:** the top button reads **+ Add Pitcher** (was Join Codes); same sheet.
  - **Coach Home:** Recent sessions above Needs your attention (phones; wide: Recent top-left, Attention under it).
  - **Create Your Child's Profile:** no "I don't know"; the birthday is required for coaches too (CLAUDE.md updated).
  - **Level:** a little space between the choices.
- **Checked** on local staging in headless Chrome (phone 440px, iPad 1376px; the DS1 demo coach and pitcher; nothing
  saved).
- **Deviations:** none. The Roster's quiet birthday prompt for coach-added players keeps its own "I don't know" (not
  asked).
- **Open:**
  - Joel: a look on the phone.
  - T1 (the first-time tutorial) is a draft, PR #175, for Joel to try on staging.

---

## 2026-12-01 · www → bare domain redirect (Joel, Cloudflare dashboard) · **production**, no code change

- **Done by Joel in Cloudflare** (Rules → Redirect Rule "www to root"): host `www.knuckleballonline.com` → 301 to
  `concat("https://knuckleballonline.com", http.request.uri.path)`, query string preserved. Before, www served the
  whole site at 200 (a duplicate of the bare domain).
- **Checked (curl):** `https://www.…/` → `https://knuckleballonline.com/`; `…/report.html?r=…` and `…/join.html?c=…&x=1`
  keep their query; `http://www.…/help?a=b` → `https://knuckleballonline.com/help?a=b` in one hop; the bare domain's
  pages (/, /login, /bullpen-tracker, /report, /sw.js) still 200. The first save dropped the query string ("Preserve
  query string" unticked); fixed the same day.
- Closes the optional item in the Search Console entry below.

---

## 2026-12-01 · Search Console "Page with redirect" (Joel) · **production** (PR #170, merge `3e28d9e`), branch `seo-canonical-urls`, cache `kb-shell-v382`

- **Google's email (Dec 1):** "New reason preventing your pages from being indexed: Page with redirect."
- **Cause:** Cloudflare Pages (now serving the site) redirects every `.html` address to the same address without it
  (`/help.html` → `/help`, 308). `sitemap.xml` and the canonical tags on help / privacy / terms still named the `.html`
  addresses.
- **Fix:** the sitemap and the three canonical tags name `/help`, `/privacy`, `/terms`. Head tag only on privacy.html /
  terms.html: no policy text changed. `sw.js` → v382 (the pages are precached).
- **Checked:** the three addresses return 200 with no redirect; the site build on a clean copy (122 files). **On
  production (Dec 1, Joel):** merged; the live sitemap and tags are the new ones, `kb-shell-v382`.
- **Normal, left as is:** `http://` → `https://` (301) shows under the same reason.
- **Open:**
  - Joel: Search Console → Sitemaps → resubmit; Pages → "Page with redirect" → Validate fix.
  - Optional: a Cloudflare redirect rule `www.knuckleballonline.com` → `knuckleballonline.com`. www serves the
    site at 200 today; the canonical tags already point Google at the bare domain.

---

## 2026-12-01 · App Store badge on the landing page (Joel) · **production** (PR #168, merge `4ef8d2f`), branch `landing-app-store-badge`, cache `kb-shell-v381`

- **Why:** the iPhone / iPad app (1.0, build 34101) has been live on the App Store since Nov 19
  (https://apps.apple.com/app/knuckleball/id6833655625); the site didn't link to it.
- **Built:** Apple's black "Download on the App Store" badge, unaltered and self-hosted (`media/app-store-badge.svg`,
  from developer.apple.com), under the hero's buttons and under the closing band's "Start charting free", 48px tall.
  It links to the App Store page. `scripts/build-site.sh` lists it. The iPhone app never shows the landing page (only
  its opening film), so the badge isn't seen in the app.
- **Checked:** headless Chrome at 390 × 844 and 1440 × 900 (both badges 144 × 48, nothing overlapping); the site
  build on a clean copy (122 files); the pre-push checks. **On production (Dec 1, Joel):** merged; the live site
  serves `kb-shell-v381`, the badge file and both badges.
- No database, function or report change.
- **App side, same days (app repo STATUS.md):** 1.0.1 (build 38000: iPhone portrait lock, V1 screenshots, the new
  Header and Search Results artwork) was submitted to App Review on Nov 30.

---

## 2026-11-25 · Ball-in-play shading on iPad Safari (Joel) · **production** (PR #166), branch `g5-shade-ipad`, cache `kb-shell-v380`

- **Joel's screenshots (iPad Safari):** the Outfield and Foul shading stopped at the sides of the field's box square
  instead of covering all that ground. Chrome draws the shade past the drawing's box (`overflow:visible`); iPad Safari
  clips an svg to its own box.
- **Fix:** the field drawing's box (`.v1-field .g5-field`) now covers three squares each way (viewBox
  `-500 -500 1500 1500`, same coordinates), so nothing relies on overflow; the stage still clips it. Bases and runner
  marks sit where they did.
- **Checked:** headless Chrome at 390, 1200 and 1600 wide, with the svg forced to clip to its box as Safari does: IF,
  OF and Foul cover all of their ground to the stage's edges and bottom. Not checked on a real iPad (Joel's check).
- No database or report change. **On production (Nov 25, Joel):** merged.

---

## 2026-11-25 · RP1 "The Play" (field places by name in game reports) · **production** (PR #164, merge `318e7a1`; function v55), branch `rp1-the-play`

- **Packet:** `plans/rp1-the-play.md` (verbatim). Joel's answers: yes to 1, 3, 4, 5, 6. Decision 2 was replaced: the
  charter's own Infield / Outfield / Foul answer decides; the fielder never does, except on box 24 (the packet's rule).
- **Built (`send-session-report`, no database change):**
  - "By field box" is now **The Play**: one row per play sentence (how it was hit + what + where), most frequent first.
    The names and rules are `playPlace` / `playSentence` in `diamond.ts`.
  - The at-bat log names the place in place of "box N"; the spray caption says "on the field".
  - Boxes 5–9 say "over the fence" only for a home run, otherwise "deep …" (decision 5). No contact stored: the sentence
    starts with the result (decision 6).
  - A box with foul ground (3, 11, 15, 17, 23) and no IF / OF saved is a foul out ("in foul ground down the third-base
    line" etc.: wording added for those five boxes).
  - Every sentence for every box, and what production's 920 balls in play would read: `plans/rp1-sentences.md`.
- **Checked:** `scripts/rp1-check.ts` (233 of 233: every sentence, both sports, every level; nothing outside The Play,
  the at-bat endings and the caption changed; the same versions carry it). `scripts/c1a-report-check.ts`: pens
  identical; its 27 game cases differ only in those three places. Three sent staging game reports hash the same after
  the deploy. End to end on staging: a two-play test game charted in the app, its report made by the deployed function:
  "Flyball out in the Right-field corner", "Shallow SS groundball out", at-bat log "Out · F9 · Fly · in the
  Right-field corner".
- **Left on staging:** that test game (b709c0bd) and two one-pitch games from interrupted test runs (47581dd4,
  af88049d) on a facility team; the demo logins aren't allowed to delete them.
- **On production (Nov 25, Joel):** merged and `send-session-report` deployed (v55). Three production game reports sent
  before the change hash the same after the deploy. No app cache bump (no app file changed).

---

## 2026-11-25 · C1: the Outcome device's pitch buttons don't blink (Joel) · **production** (PR #162), branch `c1-no-type-blink`, cache `kb-shell-v379`

- In a shared session the pitch type is the caller's, so only the Intent side's pitch buttons blink for "Select Pitch
  Type" (`v1TypeStep` is false on the Outcome device while someone holds Intent). Checked with two devices: caller
  blinking, Outcome device not. No database change; merge only.

---

## 2026-11-25 · C1 edits 2 (Joel's notes) · **production** (PR #160, merge `7114dc3`), branch `c1-edits-2`, cache `kb-shell-v378`

- **New batter:** the caller picks the side again on the dark flashing side columns (the Outcome & Response device
  clears it).
- **The caller waits for the result:** "Awaiting Pitch Outcome", until the other device taps K, ꓘ, B, F or IP (sent at
  that tap). Then "Tap Next Pitch", even while the play is still being charted.
- **The turn's button:** Confirm Pitch / Next Pitch get the batter button's dark underline when it's their turn.
- **One yellow bubble** for every next step on the caller's screen. A stray tap pops it out. "Tap Next Pitch first" is
  gone from under the buttons, so the Live line and the buttons move up.
- **No pitch is removed;** Back reads "‹ Undo Selection".
- **The Outcome device:** pitch type and Windup / Set lock while a call is in, and open again for the next pitch.
- **Checked:** two devices on staging (`plans/c1b-evidence.md`'s harness). No database change.
- **On production (Nov 25, Joel):** merged (no database change).

---

## 2026-11-25 · C1 edits (Joel's notes after Stage C) · **production** (PR #158, merge `ec39866`), branch `c1-edits`, cache `kb-shell-v377`

- **Back on the Outcome device (shared session):** before this change, a game's Back could undo pitches already charted
  with the caller. Now it stays inside the pitch being charted ("A pitch charted with the caller stays as it is"), and
  recorded pitches have no edit or ✕.
- **The Outcome device's screen:** "Awaiting Pitch Intent" until the call arrives, then "Intent logged, Select Pitch
  Outcome". The board blinks slowly; there's no target dot or anything else showing where it was called.
- **The caller's game screen:** inning, outs, count, runs and pitch count from the Outcome & Response device. Needs
  migration `20261202000000_c1d_live_scoreboard` (`live_set_state` keeps them). The caller's batter side now reaches the
  other device at once.
- **More Plays:** a full-width row beside ‹ Back (it had shrunk to one box after the contact step).
- **The IF / OF / FOUL / over-the-fence shading** covers all of that ground on the drawn field, phone and wide.
- **iPad / computer scoreboard:** one even row (Runners was lower than the rest), plus a total **Pitches** count.
- **On production (Nov 25, Joel):** backup `~/knuckleball-backups/2026-11-25-0919-*`; the migration (`live_set_state` keeps
  the scoreboard; policies 32 / 12); merged.

---

## 2026-11-25 · C1 deviations approved (no packet; Joel) · docs only

- **Joel approved the C1 deviations:**
  - WP / PB on the pitch stays on the runner diamond (not More Plays);
  - obstruction and runner's interference are between-pitch runner reasons, not ball-in-play markers;
  - before compiling, a shared session's piece shows in History, "Shared · waiting for the other device", with no
    report.
- Recorded in `plans/c1a-evidence.md` and `plans/c1c-evidence.md`. Still open: Joel's two-phone check and the iPhone
  voice / More Plays checks.

---

## 2026-11-25 · C1 Stage C (putting shared sessions together) · **production** (PR #155, merge `a03d212`), branch `c1-stage-c`, cache `kb-shell-v376`

- **One combined session:** when every piece of a shared session is saved, the server builds one combined session,
  pitch by pitch. The call comes from the Intent piece; everything else from the Outcome piece.
  - History shows it once, "Charted on two devices", with one report.
  - The pieces stay unchanged but hidden; they have no stats, leaderboard row or baseline.
- **The save screen** in a shared session shows what that charter recorded (part, pitches, matched, left empty). No
  Send or View.
- **Three hours:** pg_cron `c1-compile-stale` (every 15 min) closes and compiles a session left open three hours,
  filling an unsaved part from what reached the server.
- **Also (Joel, mid-build):** the parts question is two Yes / No rows like the other start questions.
- **Staging database:** `20261201000000_c1c_compile`. It also compiled the 8 Stage B test sessions, with no errors.
  Policies 32 / 12.
- **Evidence:** `plans/c1c-evidence.md` (Done when 15–19 PASS; 16 by the database test). Older stale tests are listed
  there; none is caused by C1.
- **Deviation:** before compiling, a piece shows in History, marked "Shared · waiting for the other device", with no
  report.
- **On production (Nov 24, Joel):** backup `~/knuckleball-backups/2026-11-24-2257-*`; the migration (299 stats rows
  identical, policies 32 / 12, `c1-compile-stale` scheduled); merged. **C1 is complete.**

---

## 2026-11-25 · C1 Stage B (shared charting between two devices) · **production** (PR #153, merge `4ff4eef`), branch `c1-stage-b`, cache `kb-shell-v375`

- **When a session is live:** it was started with one part and a signal. Anyone who can chart that pitcher sees it:
  - the Home notice;
  - a red Live mark on Chart;
  - "In Progress — Chart Now" on the card.

  The first to tap takes the open part.
- **In step:** the two devices chart the same server-numbered pitches.
  - The Outcome device waits for each call, takes its pitch type, and after 4 s can "Chart without it".
  - The caller has "No pitch", and Back locks once the other device records the pitch.
  - In a game, the batter side and at-bat follow across both devices.
- **No signal:** taps queue and are matched by time when it's back. The deliberate unmatched tap stays empty.
- **Staging database:**
  - `20261130000000_c1b_live_sessions`: three live tables with no grant and no policy, reached only through functions.
  - `20261130000001_c1b_piece_columns`: `sessions.live_session_id` / `live_part`, `pitches.live_seq`, saved by
    `sync_session`.
  - Policies 32 / 12.
- **Evidence:** `plans/c1b-evidence.md` (Done when 9–14 PASS; 14 by the database test).
- **Open:**
  - the "Keep calling for <name>?" prompt is checked only in the database;
  - Stage C compiles the pieces (until then they show as two sessions).
- **On production (Nov 24, Joel):** backup `~/knuckleball-backups/2026-11-24-2243-*`; both migrations (policies 32 / 12, no
  grants on the live tables, `sync_session` unchanged in shape); merged.

---

## 2026-11-25 · C1 Stage A (charting in parts, alone; More Plays) · **production** (PR #151, merge `439cec2`), branch `c1-stage-a`, cache `kb-shell-v374`

- **Joel's answers** to the report (`plans/c1-preconditions.md`): yes to all, except Relative Accuracy is now bullpen-only
  (Live Games never ask or score it).
- **App:** the parts question first (Intent; Outcome / Outcome & Response); Intent-only screens for pens and games
  (Confirm Pitch, Next Pitch, Back; the call on Confirm); Outcome-only pens; More Plays; every reader handles empty
  parts ("—", never 0); a killed tab comes back at the same step.
- **Staging database:** migration `20261129000000_c1a_charting_parts`:
  - `sessions.charted_intent` / `charted_outcome`;
  - nullable locations, target / location pairs;
  - `pitches.play_flags`;
  - `sync_session`;
  - stats v3 (`located`, `scored`), every existing stats row byte-identical;
  - leaderboard and baselines use full sessions only.
- **Staging functions:** `send-session-report` and `rerender-reports` (partial reports; full reports byte-identical).
- **Evidence:** `plans/c1a-evidence.md` (Done when 1–8 PASS).
- **Deviations:** WP / PB on the pitch stays on the runner diamond (not More Plays); obstruction / runner's
  interference are between-pitch runner reasons; see the evidence file.
- **On production (Nov 24, Joel):** backup `~/knuckleball-backups/2026-11-24-2207-*`; the migration (298 stats rows byte-identical
  after the v3 recompute, policies 32 / 12; 107 of 141 games marked charted without Intent); `send-session-report` v54,
  `rerender-reports` v5; merged.
- **Production order (as run):**
  1. backup;
  2. `db push`;
  3. deploy `send-session-report` and `rerender-reports` (they read the new columns);
  4. merge (History asks for `charted_intent`).

---

## 2026-11-24 · "No tag" renamed "Feel Good" (no packet; Joel) · **staging** (PR #149), branch `feel-good-tag`, cache `kb-shell-v373`

- **Label only:** the fourth choice under "What's this pen for?" on a bullpen's start screen reads **Feel Good**.
  - It's still the default every time, and still saves the pen with no purpose (null).
  - Still no pill while charting and no chip in History.
  - No change to the database, `sync_session`, History or the report.
- **Also renamed** in the tracker's comments, CLAUDE.md (Session tags) and `supabase/tests/sr1a_session_tags.sql`'s comments. No help page named it.
- **Staging check (local staging site, a staging test pitcher, phone width):**
  - the choices read Command · Velocity · Short pen · Feel Good, with Feel Good selected and "Compared with all your
    pens.";
  - "No tag" appears nowhere;
  - Start bullpen gives `purpose: null` and no tag pill.
  - `sr1a_session_tags.sql` on staging: hard fails 0 (none → null, policies 32 → 32).
- **Deviations / open:** none.

---

## 2026-11-20 · F2 shipped (Stages H, 2, 1, 4, 3) · **production** · cache `kb-shell-v372`

- **Merged in order** by Joel: #143 (H), #144 (2), #145 (1), #146 (4), #147 (3).
- **Production database:**
  - a backup before each migration: `~/knuckleball-backups/2026-11-20-1632-*`, `-1635-*`, `-1638-*`;
  - then each migration alone, before its merge: `20261126000000_f2s1_session_assignments`, `20261127000000_f2s4_camps`,
    `20261128000000_f2s3_birthdays`;
  - checks after each: policies 32 / storage 12, no client grants on the new tables, `sync_session(p_session, p_pitches,
    p_events)` unchanged; the September 1 job `f2-level-switch` scheduled; the level table's edges as Joel set them.
- **Edge Function:** `export-account` deployed to production (v5, `birthdays.csv`).
- **Joel's decisions (Nov 20):**
  - P1-10's "no date of birth" reversed;
  - the birthday wording approved, with `TERMS_VERSION` 2026-11-20, so every login agrees once;
  - the facility sentence for Stages 1/4 approved (a quiet update);
  - contradictions matter only under 18;
  - levels on Sept 1: 12 or under LL, 13–17 HS, 18+ College;
  - Android's film ignored for now.
- **Open:**
  - App Store privacy label and Play Data safety: add "Date of birth" (Joel).
  - The film on an iPhone and an iPad, signed out (Joel).
  - `live_game_r3b.sql` fails on staging from fixture drift (a fixed pitcher left the team); not caused by F2.
  - The guardian approval email still says "Because they told us they're 13 to 17" (left as it is; true either way).

---

## 2026-11-20 · F2 Stage 3 (birthdays, September 1 level move) · **production** (PR #147, merge `9ad1934`), branch `f2-stage3`, cache `kb-shell-v372`

- **Joel's answers (Nov 20):** P1-10's "no date of birth" reversed; the policy wording approved and `TERMS_VERSION`
  bumped to 2026-11-20 (everyone agrees once; cache `kb-shell-v372`); contradictions only matter under 18 (kept as
  built); levels on Sept 1: 12 or under LL, 13–17 HS, 18+ College; Android's film ignored for now; the facility
  sentence for Stages 1/4 approved and on privacy.html (Stage 1's PR).
- **Migration** `20261128000000_f2s3_birthdays` and `export-account` on staging.
  - Birthdays live in `profile_birthdays` (no grant, no policy), read only by the pitcher and their parents.
  - The September 1 job moves levels up silently.
- **App:**
  - Birthday on the pitcher sign-up pages (it drives the existing age paths) and on Create Your Child's Profile (a
    coach may say "I don't know").
  - Asked once for existing profiles; a quiet Roster line for coach-added players.
- **Deviation:** a contradicting under-18 birthday isn't saved (operator list, "Contact us"), rather than re-running the
  sign-up rules on the account (Joel: only under 18 matters).
- **Evidence:** Done when 17–24 PASS (`plans/f2s3-evidence.md`).

---

## 2026-11-20 · F2 Stage 4 (Temporary Team/Camp Roster) · **production** (PR #146, merge `885e940`), branch `f2-stage4`, cache `kb-shell-v370`

- **Migration** `20261127000000_f2s4_camps` on staging:
  - `camp_rosters` / `camp_roster_pitchers` (no grant, no policy);
  - `sessions.camp_id` and `camp_name` (locked once saved);
  - create / update / end, the manager's and the coach's lists;
  - `sync_session` takes a camp on its Eastern days.
- **App:**
  - More → Create Temporary Team/Camp Roster (manager).
  - The camp under its coach's Roster (chartable on its days), and at the bottom of the manager's Roster (expandable;
    Edit, End early).
  - History shows the camp chip.
- **Production order:** db push **before** the merge. History asks for `camp_name`, so the app needs the column first.
- **Evidence:** `plans/f2s4-evidence.md` (Done when 13–16: PASS).

---

## 2026-11-20 · F2 Stage 1 (one-session assignments) · **production** (PR #145, merge `e51c94d`), branch `f2-stage1`, cache `kb-shell-v369`

- **Migration** `20261126000000_f2s1_session_assignments` on staging (dry run first, rollback written first):
  - `session_assignments` (no grant, no policy);
  - search, side coaches, assign, cancel, `my_assignments`;
  - `sync_session` accepts and releases an assignment, and answers `already_saved` to a session's own charter.
- **App:** Search facility gets "In the facility" results → Assign for a session (Yourself or a coach). There's also
  Manage → Assign for a session, "Assigned for a session" at the top of the Roster, and charting from the narrow read.
  The recap after an assigned save shows only Done; Discard cancels. History says "Charted by a coach".
- **Checks:** policies 32 / 12, unchanged. The F1-A matrix denies the new table to all 58 staging logins. Evidence:
  `plans/f2s1-evidence.md` (Done when 6–12: PASS).
- **DRAFT policy sentence** for the facility pages is in the evidence and the PR, for Joel. Not on any page.
- **Open:**
  - `supabase/tests/live_game_r3b.sql` needs new fixture pitchers: one of its hard-coded staging pitchers left the
    team. Unrelated.
  - **Production (Joel):** backup, db push, merge.

---

## 2026-11-20 · F2 Stage 2 (roster top row: Search facility, Join Codes, Assign Pitchers) · **production** (PR #144, merge `b86600e`), branch `f2-stage2`, cache `kb-shell-v368`

- **The facility roster's top row:**
  - Search facility on the left; it filters the roster this login already sees, and every section opens while
    searching.
  - **Join Codes** on the right opens a sheet with Show my join code and (manager) All join codes.
  - **Assign Pitchers** (manager): under Join Codes on phones, beside it from 501 px. Over 860 the row spans both
    columns.
- **Assign mode:** tapping a pitcher opens a sheet of the side's coaches (the current one marked). Confirm moves them
  through Manage's path (`facAct` move / add). A pitcher in two groups is asked which coach they move from. Manage's
  "Choose a coach…" stays.
- **No database.** Evidence: `plans/f2s2-evidence.md`.

---

## 2026-11-20 · F2 Stage H (housekeeping: opening film, Create Your Child's Profile, Pitcher Name / Parent Name) · **production** (PR #143, merge `b5ad6f1`), branch `f2-report`, cache `kb-shell-v367`

- **Packet:** `plans/f2-facility-assignments-birthdays-camps.md` (Joel, Nov 20; saved verbatim). Report:
  `plans/f2-preconditions.md`. Joel: "keep going and don't stop to ask", so the build uses the report's defaults.
- **The film:**
  - **Cause:** Nov 18's mid-film parts waited for metadata iOS never loads before `play()`, so most launches showed dark,
    then sign-in.
  - **New rule:** signed out, every launch plays the first 5 s, then the logo and sign-in. No signal, no film.
    `kb:introSeen` retired.
  - The fix is in `index.html`; there's no app build.
- **The label:** "Create Your Child's Profile" everywhere: the app, the join pages' under-13 messages, Help.
- **Sign-up:** with Pitcher chosen, Pitcher Name then Parent Name (required for 13–17) on login.html, join.html and
  accept-invite.html. Kept in the auth sign-up metadata (`parent_name`). Under 13 carries the parent's name over.
- **Evidence:** `plans/f2h-evidence.md`.
- **Open (Joel):** the film on an iPhone and an iPad build, signed out.

---

## 2026-11-19 · Report dates in Eastern time (no packet; Joel's request) · **production** (PR #141, merge `99861e1`), branch `fix-report-dates-eastern`, no cache bump (no `.html` changed)

- **The bug (found in Stage G):** the report header date, "generated" and the plain email's subject were formatted on
  the server with no time zone, so in UTC. A session charted after about 7–8 pm Eastern read as the next day. This
  predates SR1.
- **Fix:** they use `TZ` (`America/New_York`), as the rest of the report already did (window captions, rest dates, the
  Stage F email subjects). Changed: `penDate` / `gameDate`, both "generated" lines, and the plain email's date in
  `index.ts`.
- **Proof (staging, function deployed):** a pen started 2026-11-20 00:58 UTC (7:58 pm Eastern, Nov 19) stored a report
  reading "Nov 19, 2026" in the header and print titles, "generated November 19, 2026", and the email subject "· Nov 19".
  The earlier staging pen (00:27 UTC) rebuilt with the fix reads Nov 19 where its stored report says Nov 20.
- **Reports already sent keep their date** (nothing is re-rendered).
- **Live Nov 19 (Joel):** `send-session-report` deployed to production (version 53, the same bundle as staging's
  version 88), then merged.

---

## 2026-11-19 · SR1 Stage G (print) · **production** (PR #139, merge `a279436`), branch `sr1g-print`, no cache bump (no `.html` changed)

- **Live Nov 19 (Joel):** `send-session-report` deployed to production (version 52, the same bundle as staging's
  version 87), then merged. **SR1 is complete (Stages A–G).**

- **Built:** a report made from now on prints every tab of the version on screen, one tab per page, Summary first.
  - The tab row and the window switch are hidden in print; the window chosen on screen is the one printed.
  - Pages 2 onward start with a print-only title ("COMMAND · name · Bullpen · date · compared with 3 months").
  - Each panel carries the versions whose tabs use it, so a player's or parent's link prints only their pages.
  - No card, tile row, chart, table row or at-bat line splits across pages.
  - The rules live in the stored file (`SR1_CSS` `@media print`, `panel()` in `sr1.ts`).
  - `send-session-report` is on staging (version 87).
- **Checked:**
  - Chrome PDFs of every version of a demo pen and game, plus a real staging pen through report.html.
  - On screen nothing changed: 108 tab and window views identical to main at 390.
  - History's drawn report hides the print titles.
  - Older reports are untouched and still print one tab.
  - Evidence: `plans/sr1g-evidence.md`.
- **Deviations:** none from the packet. Long tabs (a game's Batters and Every pitch, a busy Command) run to more than
  one page each, as the preconditions allowed.
- **Found, not changed:** report header dates are formatted in UTC (since before SR1), so a session charted after
  about 7–8 pm Eastern shows the next day. A separate small fix.
- **Open:**
  - Joel: Safari on iPhone (Share → Print) on a staging pen and game report.
  - Production: deploy `send-session-report`, then merge.

---

## 2026-11-19 · Phone pen: say why a tap does nothing (no packet; a facility's report) · **production** (PR #137, merge `e927fc9`), branch `fix-phone-edit-hint`, cache `kb-shell-v366`

- **Live Nov 19 (Joel):** merged; v366 on knuckleballonline.com and knuckleball.pages.dev, the fix in the served tracker.

- **Reported (Joel, with a screen recording):** a new softball facility's coach charted 1 pitch on an iPhone; every
  tap after that did nothing.
- **Cause:** the recording shows the pitch's **edit** row open under Recent pitches (off screen, below the chart).
  While a pitch is being edited the chart refuses taps (`handleZoneTap`: "Finish editing that pitch first"), but on
  phones the bullpen never showed the hint (`renderPhoneHint` returns '' since Oct 19), so nothing said why.
  "Select a pitch type first" was invisible on phones the same way.
- **Fix:** the phone bullpen shows the hint on its own line under the prompt (`.ph-tap-hint`), so "Now tap where it
  actually landed" stays. The edit refusal now says "Finish editing that pitch first: Save or Cancel under Recent
  pitches"; Save and Cancel clear it. iPad / laptop and Live Game unchanged.
- **Proof (staging, 440 wide):** 1 pitch → edit open → two taps refused, the line shown, still 1 pitch → Cancel →
  the line gone → two taps chart pitch 2.
- **Her data:** nothing is lost. The 1-pitch pen is a draft on her phone; production has no saved session for her
  facility.
- **Open:** tell her to tap **Cancel** (or Save) under Recent pitches, then keep charting.

---

## 2026-11-19 · Three fixes (no packet; Joel's request) · **production** (PR #135, merge `170104e`), branch `fix-three-nov19`, cache `kb-shell-v365`

- **Live Nov 19 (Joel):** `send-verification-email` deployed to production (version 7, the same bundle as staging).
  Merged.

- **Verify email colours (Joel: "baseball is using the softball colors and softball the baseball colors"):**
  - **Cause:** `send-verification-email` took any profile on the login with a sport, in no order, so a login holding
    both sports (every facility, anyone who added a sport) could get either. A brand-new signup's email went out
    before its profile existed, so it always got baseball.
  - **Fix:** the page asking now sends its sport (signup's pick, the app's current sport, the join link's team sport).
    Otherwise the function uses the login's primary profile, then its oldest profile with a sport.
  - **Proof:** on staging, the U15 softball head coach's login (primary softball, also a baseball profile) got
    baseball from the old query.
  - `send-verification-email` deployed to staging.
- **Team names on "Which team is this for?":** the tray now takes the row, and each button takes its own width.
  - A 25-character name ("Mountain View Raiders 14U") fits at 390 with room.
  - Two teams plus Independent wrap to a second row, with nothing cut off (measured).
- **No pitches yet on the charting screen:** the "Add pitches" button is gone (the "+" is right there). The line reads
  "No pitches yet. Tap + to add them and start charting." Checked on a player with no pitches.
- **Open:** Joel to tap Resend on the verify banner once in each sport and check the colours.

---

## 2026-11-19 · SR1 Stage F (email per recipient and the parent contact) · **production** (PR #133, merge `650523f`), branch `sr1f-email-parent`, cache `kb-shell-v364`

- **Live Nov 19 (Joel):** `send-session-report` deployed to production (version 51, the same bundle as staging).
  Merged (the Parent or guardian contact, v364). New reports send each recipient their version; older reports keep the
  plain email.

- **Packet:** `plans/sr1-session-reports.md` Stage F; decisions in `plans/sr1f-preconditions.md` (Joel: yes to all;
  test inboxes nate+chaos…@knuckleballonline.com). Evidence: `plans/sr1f-evidence.md` (+ `plans/sr1f-evidence/`).
- **Function (staging only):** `send-session-report`.
  - One message per recipient (cap 4), each with its slot's version and `&v=` link.
  - Each new report freezes its versions' emails in a comment.
  - `_shared/email.ts` gains an optional summary block.
- **App:** "Parent or guardian" in the contacts panel (not for college-only players); the sends include it.
- **Checked:**
  - Acceptance 1–4 and 20 PASS: one real send to Joel's three addresses gave three messages (coach / player / parent
    versions); the parent field saves; a college-only player isn't offered it.
  - Old reports keep the plain email.
- **Open:**
  - Acceptance 21: Joel screenshots the three emails in Gmail (web, iPhone) and Apple Mail.
  - Found: the contacts panel isn't reachable on phones (since N1 Stage B). Suggested fix: Report contacts in Pitcher
    settings.

---

## 2026-11-19 · SR1 Stage E (reader versions) · **production** (PR #131, merge `006ee9d`), branch `sr1e-reader-versions`, cache `kb-shell-v363`

- **Live Nov 19 (Joel):** `send-session-report` deployed to production (version 50, the same bundle as staging). Merged
  (report.html's `&v=` and History's viewer versions with v363). New reports carry their level's versions; reports
  made before stay as they were.

- **Packet:** `plans/sr1-session-reports.md` Stage E; decisions in `plans/sr1e-preconditions.md` (Joel: yes to all).
  Evidence: `plans/sr1e-evidence.md` (+ `plans/sr1e-evidence/`).
- **Function (staging only):** `send-session-report`. Each new report carries its level's player (and, for little
  league, parent) Summary and tab set beside the coach version (`data-kr-versions`).
- **Pages:** report.html reads `&v=` (CSP hash recomputed); History shows each viewer their version.
- **Checked:**
  - Acceptance 1–4, 18 and 19 PASS:
    - every version's tabs match decision 10;
    - no velocity in the little league player version's shown text;
    - a college or high school `v=parent` shows the coach version;
    - in History, a pitcher sees player, a parent and a linked guardian see parent, a coach sees coach.
  - Sizes: pen up to 140 KB and game up to 352 KB (little league, three versions), from 111 / 305 KB.
  - Old reports hash the same.
- **Staging test data:** Little Leaguer set to Little League with a pitch mix and one pen. The test parent's email was
  marked verified in staging.
- **Open:** none. Next: Stage F (email per recipient and the parent contact).

---

## 2026-11-19 · SR1 Stage D (workload, rest and team settings) · **production** (PR #129, merge `049e2dc`), branch `sr1d-workload`, cache `kb-shell-v362`

- **Live Nov 19 (Joel):**
  - Backup `2026-11-19-1352`.
  - Before `db push`, production's `set_team_level` matched the rollback's copy (`3cf009fa…`). `db push` ran only
    `20261125000000_sr1d_workload`. After it, the four functions match staging, and policies stay 32 / 12.
  - `send-session-report` deployed (version 49, the same bundle as staging).
  - Merged.

- **Packet:** `plans/sr1-session-reports.md` Stage D; decisions in `plans/sr1d-preconditions.md` (Joel: softball left
  alone, the rest as recommended). Evidence: `plans/sr1d-evidence.md` (+ `plans/sr1d-evidence/`).
- **Database (staging only):** migration `20261125000000_sr1d_workload`.
  - Columns: `teams.pitch_smart_age`, `teams.level_confirmed_at`, `profiles.pitch_smart_age`.
  - Functions: `set_team_level` stamps the confirmation; new `set_team_age_group`, `sr1_session_age`,
    `session_workload`.
  - Policies 32 / 12.
- **Function (staging only):** `send-session-report`: the rest card (games) and the 7-day card (every report),
  baseball only.
- **App:**
  - the age group in Account → Team and in Pitcher settings (baseball);
  - "Confirm your team's level" on the head coach's Home;
  - teams and profile reads carry the new columns.
- **Checked:**
  - Acceptance 1–4 and 15–17 PASS: `sr1d_workload.sql` 0 fails; `scripts/sr1d-check.ts` 0 fails.
  - Save / Not now / reload in the app, as a baseball head, a softball head and a pitcher.
  - Stored reports' cards correct; old reports hash the same.
- **Deviation:** the 7-day sentence says "in this pen / game", not "today" (a report is read later).
- **Open:** head coaches confirm their level (the card on Home). Next: Stage E (reader versions), once they have.

---

## 2026-11-19 · SR1 Stage C (the answer-first report, coach version) · **staging**, branch `sr1c-report-tabs`, no cache change (no page changed)

- **Packet:** `plans/sr1-session-reports.md` Stage C; decisions in `plans/sr1c-preconditions.md` (Joel: Q1 the
  fastball = 4SFB / 2SFB / FB, Q2–9 yes). Evidence: `plans/sr1c-evidence.md` (+ `plans/sr1c-evidence/`, each picture
  beside the built screen).
- **Function (staging only):** `send-session-report`.
  - New `sr1.ts`: the comparison read, the rules, the tabs, tiles and cards.
  - `template.ts` and `template_game.ts` rebuilt as tabs.
  - `REPORT_VARS` gains seven tokens.
  - `index.ts` and `from_rows.ts` read the comparison through their own client.
- **Built:**
  - Pen: Summary · Command · Velocity & workload · Trends.
  - Game: Summary · Location · Batters · Pitch types · Trends · Every pitch.
  - Summary: headline sentence, window switch, four tiles against Stage B's baselines, What stood out.
  - New: where misses went, times through the order, after the first pitch, two of the first three, fastball by
    pitch order, by inning.
  - Footer and runner lines with no gendered pronoun.
- **Checked:**
  - Acceptance 1–4 and 10–14 PASS:
    - tabs and windows in report.html (820) and History's shadow root (390);
    - two new reports in the no-shadow fallback with no cross-talk;
    - tiles equal `session_baselines()`;
    - What stood out cases;
    - 0 gendered words in a softball and a baseball stored file.
  - Sizes: demo pen 112.5 → 111.2 KB, game 298.2 → 305.5 KB.
  - The reports sent before SR1 hash the same.
- **Deviations:** see `plans/sr1c-evidence.md`, mainly:
  - every old section kept in its tab in its current style;
  - Trends velocity is the all-pitch average (no per-type history);
  - Trends and the ranking skip pens under 10 pitches;
  - the Pitches change is grey;
  - print shows the open tab until Stage G.
- **Production (Joel):**
  1. `supabase functions deploy send-session-report --project-ref fkgccjhuimkkbupbanxp`.
  2. Merge.
- **Open:** none. Next: Stage D (workload, rest and team settings).

---

## 2026-11-19 · SR1 Stage B (history baselines) · **staging**, branch `sr1b-baselines`, no cache change (no page changed)

- **Packet:** `plans/sr1-session-reports.md` Stage B; decisions in `plans/sr1b-preconditions.md` (Joel: yes to all).
  Evidence: `plans/sr1b-evidence.md`.
- **Database (staging only):** migration `20261124000000_sr1b_baselines`: `session_baselines(session)` (SECURITY
  INVOKER) and `sr1_session_level(session)`. No table, column or policy change; policies 32 / 12.
- **Built:** the baselines Stage C's report will show.
  - Windows: 1 / 3 / 12 months, this season, a year ago.
  - Averages from 3 sessions, ranges from 5, per pitch type too.
  - Only sessions with 10+ pitches count, and a tagged pen counts only same-tag pens.
  - Nothing on screen changes yet.
- **Checked:**
  - `supabase/tests/sr1b_baselines.sql`: 0 fails.
  - `scripts/sr1b-compare.js`: 1,796 checks over four demo pitchers (60 pens, 32 games), 0 differences against
    sums made by hand from the pitches.
- **Production (Joel):**
  1. Backup.
  2. `supabase db push --project-ref fkgccjhuimkkbupbanxp` (only `20261124000000`).
  3. Merge (nothing to deploy for the site).
- **Open:** after production, run `scripts/sr1b-compare.js` against production for two real pitchers (read-only).

---

## 2026-11-19 · SR1 Stage A (session tags) · **production** (PR #123, merge `cc9e8f4`), branch `sr1a-session-tags`, cache `kb-shell-v361`

- **Live Nov 19 (Joel):**
  - Backup `2026-11-19-1246`.
  - Before `db push`, production's `sync_session` / `finalize_session_stats` / `sessions_h1_lock` matched the
    rollback's copies by checksum. `db push` ran only `20261123000000_sr1a_session_tags`.
  - After: production's functions match staging's, policies stay 32 / 12, `session_stats_failures` 0.
  - `send-session-report` deployed (version 47, the same bundle hash as staging).
  - Merged. No production report was made as a test (it would write a real report file).

- **Packet:** `plans/sr1-session-reports.md` Stage A; decisions in `plans/sr1a-preconditions.md` (Joel: yes to all).
  Evidence: `plans/sr1a-evidence.md` (+ `plans/sr1a-evidence/`).
- **Database (staging only):**
  - Migration `20261123000000_sr1a_session_tags`: `sessions.purpose` with a check (bullpens only, the list),
    `session_stats.purpose`, and `sync_session` / `sessions_h1_lock` / `finalize_session_stats` taking it.
  - Policies 32 / 12, unchanged. `supabase/tests/sr1a_session_tags.sql`: 0 fails.
  - The migration and rollback were dry-run together first (rolled back; the functions came back to their checksums).
- **Function (staging only):** `send-session-report` reads `purpose` from the session row for the pen header.
- **Built:**
  - "What's this pen for?" on a bullpen's start screen: Command · Velocity · Short pen · No tag (default No tag).
  - A tag pill while charting.
  - The tag in the outbox, the sync, History's card (pending too) and the report header.
- **Checked:**
  - Acceptance checks 1-6 PASS. That includes an offline save that synced with its tag.
  - Reports sent before Stage A hash the same.
  - Untagged pens and games render byte-identical with old and new code.
- **Deviation:** the four choices sit in two rows of two (one row didn't fit at 390).
- **Open:** Joel to see the start question once on his iPhone. Next: Stage B (history baselines), preconditions first.

---

## 2026-11-19 · R7 Stage C (one login, several roles) · **production** (PR #120, merge `c7ab201`), branch `r7c-roles`, cache `kb-shell-v360`

- **Live Nov 19 (Joel):**
  - Backup `2026-11-19-0956`.
  - `db push` ran only `20261122000000_r7c_roles`. Before it, production's six functions matched the rollback's copies;
    after it, production matches staging. Policies stay 32 / 12.
  - The live v359 site's old-style join calls still resolve.
  - `facility-invites` deployed.
  - Merged; knuckleballonline.com and knuckleball.pages.dev serve `kb-shell-v360`. **R7 is complete.**

- **Packet:** `plans/r7-one-login.md` Stage C; decisions in `plans/r7-preconditions.md` items 4, 6 and 8 (Joel: yes to
  all). Evidence: `plans/r7c-evidence.md` (+ `plans/r7c-evidence/`).
- **Database (staging only):**
  - Migration `20261122000000_r7c_roles`:
    - `profiles.created_via` / `opens_profile` / `opens_team`;
    - `r7_add_role_profile`;
    - `p_add_role` on `join_team_via_invite` / `join_group_via_token` / `join_team_as_coach`;
    - any adult login for `accept_player_link`, `f1_make_facility` and `facility_email_status`;
    - `my_roles()`, `set_opening_role()`.
  - Policies 32 / 12, unchanged.
  - The rollback was run on staging and the migration re-applied.
  - `facility-invites` redeployed to staging.
- **Built:**
  - "Pitch for <team> too?" and "Coach <team> too?" on the join pages; any adult may follow a player.
  - The role switcher (More on phones, a Role select in the side menu).
  - Account → Your roles with "Open this first" (every device).
  - Account → Hand off the facility.
  - More → + Start a facility.
- **Checked:**
  - Done when 10-16 PASS.
  - The union-only matrix shows 0 differences; the F1-A read matrix is identical before and after.
  - Two old tests (`r4_rls_matrix`, `p2_rls_matrix`) fail the same way without Stage C (they predate F1-G).
- **Tests changed:**
  - `f1g_acceptance` drops the "a pitcher / coach can't be a guardian" cases (now allowed on purpose).
  - `f1a_rls_matrix` leaves R7's new columns out of its fingerprint.
- **Open:** none from Stage C. Still open from Stage B: Joel to open operator.html once.

---

## 2026-11-19 · R7 Stage B (facility self-serve) · **production** (PR #117, merge `4666698`), branch `r7b-facility-self-serve`, cache `kb-shell-v359`

- **Live Nov 19 (Joel):**
  - Backup `2026-11-19-0918`.
  - `db push` ran only `20261121000000_r7b_facility_self_serve`. Production's functions match staging's checksums;
    the 4 existing facilities are `operator_link`; policies stay 32 / 12.
  - `facility-notify` (v1) and `facility-invites` (v2) deployed; both refuse an unsigned request (401).
  - Merged; knuckleballonline.com and knuckleball.pages.dev serve `kb-shell-v359` with the Facility form.

- **Packet:** `plans/r7-one-login.md` Stage B; decisions in `plans/r7-preconditions.md` item 5 (Joel: yes to all).
  Evidence: `plans/r7b-evidence.md` (+ `plans/r7b-evidence/`).
- **Database (staging only):**
  - Migration `20261121000000_r7b_facility_self_serve`:
    - `organizations.created_via` / `notified_at`;
    - `f1_make_facility` (shared by `create_facility` and the new `create_facility_self`);
    - the verify-gate trigger on `pitcher_teams` / `team_coaches`;
    - `my_facility_needs_verify`;
    - the daily cap (`facility_self_serve_day`, 20) and the `facility_notify` limit kind.
  - Policies 32 / storage 12, unchanged.
  - The test passes with 0 hard fails, and every facility test gives the same result before and after.
  - The rollback was run on staging and the migration re-applied.
- **Functions (staging):** new `facility-notify` (one email to the operator per self-serve facility); `facility-invites`
  gains the Facilities list.
- **Built:**
  - New account → Facility makes the facility on the spot.
  - An unverified self-serve manager can't add coaches or pitchers (banner, notes, "Not open yet" on the join pages).
  - operator.html lists every facility with how it was made.
  - The landing page's facility line now links to the form.
- **Checked:** Done when 8 and 9 PASS. The Facilities list hasn't been run under the operator login; Joel to open it
  once.
- **Slip (no harm):** the first dry runs went to production (bare `--linked`). All were rolled back, and production was
  checked unchanged; details in the evidence. A memory rule now requires `--project-ref` for staging.
- **Open:**
  - Joel to open operator.html once and see the Facilities list.
  - Then Stage C.

---

## 2026-11-19 · R7 Stage A (one sign-in, one New account form) · **production** (PR #115, merge `651b9ec`), branch `r7-one-login`, cache `kb-shell-v358`

- **Live Nov 19:** merged by Joel. GitHub Pages built `651b9ec`. knuckleballonline.com and knuckleball.pages.dev serve `kb-shell-v358`, the new `login.html` and the forwarding `signin.html` / sign-up pages. No database change. App Store build 34101 was already approved, so nothing was in review.

- **Packet:** `plans/r7-one-login.md` (Joel, Nov 19, saved verbatim). Report and Joel's answers (all 8 as recommended):
  `plans/r7-preconditions.md`. Evidence: `plans/r7a-evidence.md` (+ `plans/r7a-evidence/`).
- **Built:**
  - **`login.html` is the one sign-in:** email and password, no sport screen, no role cards, no card refusals.
  - **New account (`#new`) is one form:** name, email, password, the sport cards, then Pitcher · Parent · Coach ·
    Facility (today's cards, smaller), then the P1-10 age and terms questions for that type, then Create account.
    - Under 13 turns it into a Parent account.
    - Facility keeps the contact line until Stage B.
  - **Old addresses kept as forwards:** `signin.html` and the pitcher / coach / parent sign-up pages. `?next=` brings
    a join-link visitor back to the link.
  - **In the app:**
    - "Which pitcher?" for a parent with two or more players on a fresh sign-in.
    - The pitcher's level is asked in the setup popup.
    - The add-player screen takes the under-13 name.
  - **Copy:** Help, the landing page's links and splash, the operator page.
  - **Store:** knuckleball-app PR #12 rewrites the review notes (34101 was approved Nov 19 with text that named no
    card).
- **Checked:** Done when 1-7 PASS, on staging at 390, 820 and 1280.
- **Deviations:**
  - The level moved to the setup popup.
  - The Play sign-in screenshot needs retaking.
  - Test accounts on staging (`@example.com`).
- **Open:**
  - Merge knuckleball-app PR #12 (review notes) before the next submission.
  - Stage B shipped the same day (entry above); Stage C next.

---

## 2026-11-18 · Live Game: a ball in play's buttons centred under home plate (no packet; Joel's request) · **staging** (local staging site), branch `play-buttons-centered`, cache `kb-shell-v357`

- **Joel, Nov 18:** "when a ball is put in play, move the outcome buttons like O, H, etc... and all subsequent buttons of
  that flow centered beneath home plate. the back button should stay aligned underneath those buttons to the left hand
  side and underneath the furthest button to the left".
- **Built (`g5PlayBelow`, `.g5-shift`):**
  - Each in-play row has its buttons in order, at their usual size: FC / E / H / O, the hit (1B / 2B / 3B / HR), the
    batter's base, contact, location, and the runner question.
  - The row keeps the chart's five-box grid and is shifted by half of each box it doesn't use, so the group is centred
    under home plate.
  - The ‹ Back row is the same grid with the same shift: Back starts under the leftmost button, and Next (runners
    question) ends under the rightmost.
  - A five-button row needs no shift.
- **Checked at 390, 440, 820 and 1280:**
  - FC E H O, 1B 2B 3B HR, Bu GB LD FB and IF OF FOUL: each group's centre equals home plate's centre (box 15) to 0.1 px,
    and Back's left edge equals the leftmost button's.
  - Button size unchanged (64.4 px on phones).
  - Runner question (ADV TO 2B / 3B / HOME / OUT): centred; Back 86.7 = the group's left; Next ends at 353.3 = the
    group's right.
- **Open:** Joel's merge.

---

## 2026-11-18 · The store app's opening film: whole film first, then a random part (no packet; Joel's request) · **production** (live Nov 18), branch `landing-video-clips`, PR #111 merged (`74bf573`), no cache change (the landing page isn't in the service worker)

- **Joel, Nov 18:**
  - The first time the app is opened, the whole intro film plays.
  - After that, one of three parts at random:
    - the current opening;
    - the catcher's mitt with the middle-school batter, then the middle-school boy and girl;
    - the adult guy and girl, then their strikeout pitches.
  - Signed in, skip the film.
- **Built (`index.html`, the iOS app's `kb-app-splash` script):**
  - First time on a device, the whole 14.8 s film. `kb:introSeen` is set only once it has played to its end, so a
    first open with no signal shows the whole film next time.
  - Then a random part: 0-3.5 s, 5.0-8.25 s or 8.3-14.25 s. The cut points were read frame by frame (0.1 s) and are the
    same in the wide and the 4:5 films. A part stops on its own last frame, then the usual fade, logo and "Which sport?".
  - The later parts start on the brand dark rather than the opening's poster.
  - Signed in: unchanged; the head script already goes straight to the app.
  - The store app loads the live page, so no new build is needed.
- **Checked** (headless Chrome with a stand-in for the iOS app's bridge, signed out):
  - The first open played 0 → 14.8 s and set the flag.
  - Six later opens picked 8.3 → 14.2, 8.3 → 14.2, 5.0 → 8.2, 8.3 → 14.2, 5.0 → 8.2 and 5.0 → 8.2. Forced to part 1: 0 → 3.47 (twice).
  - An iPad plays the wide film.
  - Signed in, the page went straight to the app with no film.
- **Production:** Joel merged PR #111. The live landing page had the new script about 45 seconds later; the store app
  picks it up on its next signed-out open.
- **Open:** none.

---

## 2026-11-18 · Charting: the infield grass's top point rounded (no packet; Joel's request) · **production** (v356 live Nov 18), branch `infield-round`, PR #109 merged (`e290ec1`), cache `kb-shell-v356`

- **Joel, Nov 18:** "the grass of the infield has almost a pentagon look to it when in the catchers view. round out the
  top point underneath 2B just a hair".
- **Built:** in both catcher's-view scenes (phone and wide; `V1_SCENE['catcher-*']`), the infield grass's top corner under
  2B is a quadratic curve. It starts 15% along each top edge, so the peak drops about 2 board pixels. The rest of the
  shape is unchanged. Softball's infield is dirt, so no difference shows there.
- **Checked:** on staging at 440 and 1280, before / after crops under second base.
- **Production:** Joel merged PR #109; the live `sw.js` showed `kb-shell-v356` about a minute later.
- **Open:** none.

---

## 2026-11-18 · Live Game: black batter-side columns, PU folded into FB, larger base labels (no packet; Joel's request) · **production** (v355 live Nov 18), branch `fly-pop-merge`, PR #107 merged (`4423182`), cache `kb-shell-v355`

- **Joel, Nov 18:** "change the blinking side bars that determine batter side from yellow to a transparent black. make FB
  and PU the same thing...get rid of PU and anything it can do that FB cannot, should be an option for FB now". Then:
  1B / 2B / 3B larger, and a runner's base a slightly translucent white rather than full white.
- **Built:**
  - **Select Batter Side:** the outside columns pulse in see-through black. It's the same overlay and rhythm; the pulse
    sets how see-through it is, and reduced motion holds it at 0.3.
  - **Contact:** Bu · GB · LD · FB. PU is gone.
    - The one thing PU could do and FB couldn't, IF, is now open to FB (`g5LocationCells`, `g5Zone`).
    - A fly ball fielded in the infield is not a sacrifice fly, exactly as a pop-up wasn't. `gameSacrifice` takes the
      field, in the play and in the at-bat editor.
    - The editor offers Pop up only for a pitch that already is one.
    - Games charted before keep `pop` and still show "pop-up" in History and reports. No database change.
  - **The runners screen:** a base with a runner is `rgba(255,255,255,0.78)` instead of `#fff`. Its label is 20px on
    phones (was 14), and on iPad / laptop 0.3 of a box (was 0.22).
- **Checked (staging, 440 and 1280):**
  - the columns compute to black and pulse;
  - the contact row reads "Bu GB LD FB";
  - after FB the location row offers IF / OF / FOUL, IF lights the infield boxes (15, 17, 18, 22, 23, 24, 25), and a tap
    there goes on to "Who fielded it?" with field IF;
  - `gameSacrifice`: fly + IF → none; fly + OF → SF; fly caught foul → SF; line drive → SF (unchanged);
  - two runners on: translucent white bases, labels 20px (phone) and 26px (1280).
- **Production:** Joel merged PR #107; the live `sw.js` showed `kb-shell-v355` about 45 seconds later.
- **Open:** none.

---

## 2026-11-18 · V1 Part B (the guided Live Game flow) · **production** (v354 live Nov 18), branch `v1-guided-flow`, PR #104 merged (`dbab1de`), cache `kb-shell-v354`

- **Packet** `plans/v1-field-art-and-guided-flow.md`, Part B. Decisions `plans/v1-preconditions.md` (Joel: yes to all).
  Evidence `plans/v1b-evidence.md`.
- **Built (Live Game only):**
  - The RHB / LHB button is gone. One centred prompt says what to tap next:
    - Select Batter Side: the outside columns pulse; a tap puts the batter on that side;
    - Select Pitch Type: the choices pulse faintly while none is chosen;
    - Select Pitch Intent (Intent on);
    - Select Pitch Outcome.
  - The side is kept per at-bat in the draft, so every new batter is asked and Back restores the previous one.
  - The pitch type stays selected and is kept in the draft. It clears on a pitching change.
  - A wrong side is fixed by tapping the batter or More → Change batter side; that batter's pitches follow, rescored.
  - Q7: the hand-off carries the side mid at-bat. Q8: a third out on the bases resets the count to 0-0.
  - Reduced motion: steady tints.
- **Checked:** Done when 6-12 PASS. The same game charted on main and on this branch saves identical pitches and
  `session_stats`.
- **Deviations:**
  - Back across an at-bat forgets later batters' sides.
  - A started game resumes before its first pitch.
  - Fixing a side is off mid-play.
  - Four test games on staging (two by mistake under the baseball test coach's pitcher).
- **Production:** Joel merged PR #104 after Part A. The live `sw.js` showed `kb-shell-v354` about 45 seconds later, and the live
  tracker has the new prompts. No database change.
- **Open:** the four staging test games, to delete or keep (Joel's call).

---

## 2026-11-18 · V1 Part A (field art on the charting screens) · **production** (v353 live Nov 18), branch `v1-field-art`, PR #103 merged (`063bcdc`), build fix PR #105, cache `kb-shell-v353`

- **Packet** `plans/v1-field-art-and-guided-flow.md` (Joel, Nov 18). Reference bundle `plans/v1-field-art/` (14 boards, 14
  pictures, 2 chalk textures). Report and Joel's "yes to all": `plans/v1-preconditions.md`. Evidence: `plans/v1a-evidence.md`
  (+ `plans/v1a-evidence/`). The G6 plan Joel supplied is now `plans/g6-live-game-gaps.md`.
- **Built:**
  - **Every charting chart and the ball-in-play field** sit on the boards' drawn ballpark: one stage per chart (`v1Stage`,
    `V1_SCENE` generated from the boards). That covers bullpen and Live Game, both sports, both views, phone (≤500px,
    440 boards) and wider (740 boards).
    - The chalk is the photo texture (`assets/field/`, precached).
    - The batter is the solid silhouette scaled to the strike zone.
    - Colours come from new `--field-*` tokens.
  - **The field** keeps G5's 25 boxes and handlers on its own square. Only its live layers stay in `g5FieldSvg`. The flip
    turns the whole stage.
  - **Joel's approved layout changes:**
    - Phones: edge to edge; the view button in the Windup / Set slot until the first pitch; "+" last in the strip.
    - Wide: Delivery above Pitch type; "+" in the Pitch type box; Recent pitches in a right column.
    - 501–860px keeps its stacked controls with the wide scene.
  - **CLAUDE.md:** a V1 section, and the G5 rule updated. The app's field may look different from the report's; the
    box layout and tap meaning stay identical.
- **Checked:**
  - 14 boards against staging.
  - Before / after at 390, 440, 820 and 1280, both sports, both views and sides, the field and a bullpen (96 screenshots).
  - The same fixed field taps give the same boxes before and after, at three sizes.
  - Offline draws the scenes and textures.
  - Render cost within noise at 6x CPU slowdown; +29 KB tracker, +105.5 KB textures (cached once).
- **Deviations** (in the evidence file):
  - The app's own log rows sit in the right column, not the boards' table.
  - The app's target / flash styles are kept.
  - Live chrome colours.
  - Self-hosted fonts.
  - At 1280 × 800 the rows under the chart sit just below the fold.
- **Production:** Joel merged PR #103. The Cloudflare Pages build then stopped at its own check, "sw.js precaches files the
  build doesn't copy": the two chalk textures were in `sw.js` but not in `scripts/build-site.sh`'s allowlist. The site
  stayed on v352, so nothing broke.
  - PR #105 added the two files to the allowlist. It was checked locally (the build copies 121 files with them, and fails
    without).
  - After Joel merged #105, v353 went live about 45 seconds later, with both textures served as images (61,576 and 43,971
    bytes).
- **Lesson:** a new file the site serves must be added to `scripts/build-site.sh` in the same PR, with the build run
  before the PR.
- **Open:** none for Part A.

---

## 2026-11-17 · One name per person, and the Account page reordered (no packet; Joel's request) · **production** (v352 live Nov 17), branch `one-name`, PR #101 merged (`f5b1f82`), cache `kb-shell-v352`

- **No packet:** Joel asked why More listed his name three times. He asked for one name with a Baseball | Softball
  choice ("yes, build it"), plus four changes in the same section.
- **Built:**
  - **One name:** More (phones) and Account's Profiles group (iPads and computers) show the login's name once. The
    login's own sport profiles become one Baseball | Softball switch (`ownSportProfiles`, `renderSportSwitch`, built on
    `segTray`), shown only when there are two. With one sport it's "+ Add <sport>" as before. Players and linked players
    keep their own rows.
  - **Change name** on your own sport profile saves to all of your own sport profiles in one update (`.in('id', …)`).
    A player's name stays its own. Before this, each sport profile could hold a different name. Production and staging
    had none that differed (checked Nov 17), so no data change.
  - **"Add a player" is now "Create Child's Profile"** everywhere: More, Account, the old account menu, the add screen's
    title, Getting started, `help.html`, and the "under 13" notes on the sign-up and join pages.
  - **Account order (coach):** Team / Facility look, Join codes and invite links, Name, the team admin (name, level,
    staff, hand-off, Create a team), Archive / Delete this team, Your data (Download), Email, Password, then Danger
    (Delete my account stays at the very bottom, as N1 Stage B decided). A pitcher's Account group is Your data,
    Email, Password, Danger.
- **Checked on staging** (390 / 440 and 1180):
  - the U15 Softball coach, with a baseball profile added for the test: one name row and the switch;
  - Change name renamed both profiles, then was set back;
  - the coach's and the pitcher's section order;
  - the parent's More unchanged;
  - no console errors.
- **Deviations:** none. A coach's rename of a rostered pitcher (`coach_set_full_name`) still renames only that sport's
  profile.
- **Staging data left:** the U15 Softball coach now also has a baseball profile with no team.
- **Production:** Joel merged PR #101 on Nov 17; the live `sw.js` shows `kb-shell-v352`. No database change.
- **Open:** none.

---

## 2026-11-17 · N1 Stage G2 (a team's logo and colors) · **production** (DB + app, v351 live Nov 17), branch `n1g2-team-colors`, PR #99 merged (`86f3b08`), cache `kb-shell-v351`

- **No packet:** Joel, "yes, let head coaches do it also", then "yes to all" on `plans/n1g2-preconditions.md`.
  Evidence `plans/n1g2-evidence.md`.
- **Database (staging only so far):**
  - migration `20261120000000_n1g2_team_branding`: 4 `teams` columns (no grant), `is_team_reader`, `my_brandings`,
    `set_team_branding`, the private `team-logos` bucket and its 4 storage policies;
  - public policies stay 32, storage 12;
  - test 0 fails;
  - the rollback was run on staging and re-applied.
- **Built:** Account → Team look for a normal team's head coach (Stage G's editor). The look shows for the team's
  coaches, pitchers and families. Privacy line "Team and facility details" (approved by Joel Nov 17, quiet update;
  `TERMS_VERSION` unchanged).
- **Production, Joel, in this order:**
  1. a backup;
  2. `supabase db push --project-ref fkgccjhuimkkbupbanxp --dry-run` (should list only
     `20261120000000_n1g2_team_branding`);
  3. the push;
  4. merge.

  Done Nov 17:
  - backup `2026-11-17-1007`;
  - the dry run listed only the migration;
  - Joel pushed it. Checks: 4 `teams` columns, no client SELECT (only the table-wide REFERENCES every column has), the
    3 functions run only for signed-in users, the private bucket with the 256 KB limit, 12 storage policies, 32 public,
    and the migration list matches the repo;
  - Joel merged PR #99; v351 is live with the privacy line;
  - `schema.sql` regenerated.
- **Staging:** the U15 team was put back to Knuckleball's look.

## 2026-11-17 · History reports start closed (no packet; Joel's request) · **production** (v350 live Nov 17), branch `history-collapsed`, PR #98 merged (`b428265`), cache `kb-shell-v350`

- **Joel, Nov 17:** "I want them all collapsed first and then you tap to expand."
- **Built:**
  - Every History bar starts closed; a tap (click / Enter) opens its report (`state.openSessions` replaces
    `collapsedSessions`). Opened ones stay open for that page load.
  - Arriving at one session opens just that one:
    - the recap's View report / Send report, Home's Open report and the notes, a pitcher's page's Recent sessions
      (`openSessionInHistory`);
    - a coach's Home → Recent sessions, which now opens that session rather than only the pitcher's History
      (`openPitcherSession`).
  - A report is now fetched (and, for a session from Nov 5 on, made) when its bar is opened, not when it scrolls into
    view.
- **Checked on staging** (iPhone):
  - coach 1, Caleb's History: 16 bars, 0 open; a tap opened one with its report, a second tap closed it;
  - coach Home → Recent sessions (Caleb, 19 pitches): History with only that session open, at the top of the screen,
    report drawn;
  - pitcher Home → Open report: only that session open.
- No database change.

## 2026-11-17 · N1 Stage G (facility name, logo and colors) · **production** (DB + app, v349 live Nov 17), branch `n1g-facility-colors`, PR #96 merged (`fa39086`), cache `kb-shell-v349`

- **Packet:** `plans/n1-navigation-and-home.md` Stage G. Preconditions `plans/n1g-preconditions.md`: Joel, "yes to all,
  build it" (Q1-Q5, the migration and storage rules, the privacy sentence). Evidence `plans/n1g-evidence.md`.
- **Database (staging only so far):**
  - migration `20261119000000_n1g_facility_branding`: 4 columns on `organizations`, 4 functions, the private
    `facility-logos` bucket and its 4 storage policies;
  - `public` policies stay 32;
  - test 0 fails;
  - the rollback was run on staging and re-applied. It can't delete the bucket (Supabase refuses storage deletes from
    SQL), so the bucket stays, unreadable.
- **Built:**
  - the manager's Account → Facility look (logo upload, two colors, live preview, contrast refusal, Use Knuckleball
    colors, Remove logo);
  - facility tokens on both sides;
  - logo, name and "Powered by Knuckleball" in the menu and phone header;
  - pre-paint and offline from the device copy;
  - the privacy "Facility details" line (approved by Joel Nov 17 as a quiet update; `TERMS_VERSION` unchanged).
- **Found and fixed:**
  - offline starts lost the look (the device copy wasn't read);
  - the logo crowded the 820px rail;
  - the rollback's storage deletes.
- **Production, Joel, in this order:**
  1. a backup;
  2. `supabase db push --project-ref fkgccjhuimkkbupbanxp --dry-run` (should list only
     `20261119000000_n1g_facility_branding`);
  3. the push;
  4. merge.

  Done Nov 17:
  - backup `2026-11-17-0908`;
  - the dry run listed only the migration;
  - Joel pushed it. Checks: 8 organization columns, no client grant, the 4 functions run only for signed-in users, the
    private bucket with the 256 KB limit, 8 storage policies, 32 public, and the migration list matches the repo;
  - Joel merged PR #96; v349 is live with the privacy line;
  - `schema.sql` regenerated.

  **N1 is complete (Stages A-G).**
- **Staging:** the DS1 facility was put back to Knuckleball's look (no logo, no colors).

## 2026-11-17 · N1 Stage F (pitcher card, milestones) · **production** (v348 live Nov 17), branch `n1f-card-milestones`, PR #95 merged (`b7e26a7`), cache `kb-shell-v348`

- **Packet:** `plans/n1-navigation-and-home.md` Stage F with J2. Preconditions `plans/n1f-preconditions.md`: Joel agreed
  to Q1-Q6, **and replaced the milestone list** (no pitch-count milestones). Evidence `plans/n1f-evidence.md`.
- **Built:**
  - The pitcher card on the pitcher's page and the pitcher's own Account.
  - Share as a hand-drawn PNG: the web share sheet or a download; in the store apps, press and hold.
  - Joel's milestones (sessions, bullpens, live games, strikeouts, every new top velo, the run at 4 / 8 / 12 / 26 / 52
    weeks).
  - A 7-day Home banner, plus the run card and Recent under the card.
- **Also in this PR:** STATUS marks Stage E as on production; `supabase/schema/schema.sql` was regenerated after Stage E's
  migration.
- **Deviations:**
  - no "ON PLAN";
  - the run card and Recent sit on the pitcher's page and Account, not Home;
  - the store-app share is press-and-hold (no new build).
- **Open:**
  - A teen's own sign-in and a linked guardian weren't tested live; the rules are in `canShareCard`.
  - The headless tab froze once while signing in after a reload, and the freeze didn't come back. Watch for it on a
    device.
  - Joel's phone and iPad check after merge.

## 2026-11-17 · N1 Stage E (zone pictures, recap, notes) · **production** (DB + app, v347 live Nov 17), branch `n1e-zone-recap`, PR #94 merged (`143a868`), cache `kb-shell-v347`

- **Packet:** `plans/n1-navigation-and-home.md` Stage E with J1. Preconditions `plans/n1e-preconditions.md`: Joel, "YES TO
  ALL" (Q1-Q4, the migration, the Help wording). Evidence `plans/n1e-evidence.md`.
- **Database (staging only so far):**
  - migration `20261118000000_n1e_facility_notes`: notes on facility sessions by the pitcher's group coach or the
    manager;
  - rollback `supabase/rollback/20261118000000_n1e_facility_notes_down.sql` (production's exact text);
  - test `supabase/tests/n1e_facility_notes.sql`: before, 2 expected refusals; after, 0 fails;
  - no policy change (32).
- **Built:**
  - a zone picture on every History bar;
  - the recap after every save (not Save and switch), with the callout and Send / View / Done;
  - "Note to the pitcher" on the recap for coaches, queued on the device until its session syncs;
  - facility notes shown in History;
  - Help coach step 6 "Leave a note" (Joel's OK, a quiet Help change).
- **Deviations:**
  - History bars stay open (Q1);
  - the recap plot uses History's cell style;
  - the recap's count-up got a fallback, since it could stall when animation pauses.
- **Production, Joel, in this order:**
  1. a backup;
  2. `supabase db push --project-ref fkgccjhuimkkbupbanxp --dry-run` (should list only
     `20261118000000_n1e_facility_notes`);
  3. the push;
  4. merge.

  Done Nov 17: backup `2026-11-17-0012`; the dry run listed only the migration; Joel pushed it (function checked,
  32 policies, the migration list matches the repo); Joel merged PR #94; v347 is live. `schema.sql` was regenerated in the
  Stage F PR.
- **Staging test data:** pens and a game for Andre Boateng and Noah Lindqvist, a pen for the U15 pitcher, and 3 test
  notes.

## 2026-11-17 · N1 Stage D (Get started card) · **production** (v346 live Nov 17), branch `n1d-getting-started`, PR #93 merged (`7e253ba`; it also carried PR #92), cache `kb-shell-v346`

- **Packet:** `plans/n1-navigation-and-home.md` Stage D. Preconditions `plans/n1d-preconditions.md`: Joel, "yes to all,
  build it". Evidence `plans/n1d-evidence.md`.
- **Built:**
  - The "Get started" card at the top of Home, with one data list of steps per role (`GS_STEPS`: coach, owner, pitcher,
    parent; none for view-only family).
  - Steps tick from data the app already has, or from a device mark where it can't tell (a link shared, a report
    read, Team settings opened).
  - Hide; "You're all set" once, then the card leaves Home; More → Getting started shows "n of N" and brings it back.
  - Retired the every-visit "Finish setting up your profile" banner.
  - No coach Welcome popup on facility sides (they join by QR code).
- **Deviations:**
  - The coach's step 1 can't use `teams.level` (every team gets one at creation), so it's done when Team settings is
    opened from the step or the team has sessions.
  - Parent list is 3 steps (Q3).
- **Open:**
  - "Send your first report" was not ticked for real: Resend refuses example.com addresses. Joel: OK to use Resend's test
    sink `delivered@resend.dev` for that one check?
  - Correction: Stage B's removal email to example.com was likewise never delivered (attempted, refused).
- **Staging test data:**
  - new coach `n1d-coach-…@example.com` ("N1D Test Team");
  - a one-pitch game for the U15 pitcher;
  - a pen, throws and pitch mix for `feed-pitcher`;
  - U15 pitcher's contacts.

## 2026-11-17 · N1 Stage C (Home dashboards) · **production** (v345 live Nov 17), branch `n1c-home`, PR #91 merged (`b35c789`; it also carried PR #90), cache `kb-shell-v345`

- **Packet:** `plans/n1-navigation-and-home.md` Stage C. Preconditions `plans/n1c-preconditions.md`: Joel, "yes to all,
  build it". Evidence `plans/n1c-evidence.md`.
- **Built:** Home per role, replacing the four squares:
  - the weekly line score (a real table; `pitch_count`, the roster's own number; outbox sessions count);
  - pitcher: Chart today, the coach's note, Last session;
  - parent: the sentence, note, Latest report, Earlier; view-only family the same without Chart;
  - coach: Active / Sessions / Pitches, Start a session, the roster line score, Needs your attention (new, idle 5+
    days, never charted, unread chat), Recent sessions;
  - facility manager: plus By coach.

  The coach's data is one `session_stats` read under its existing rule, kept offline ("As of …"). **No database
  change.**
- **Deviations:**
  - the Home plot is History's own (with its plate);
  - the setup reminder banner still shows above Home (Stage D decides);
  - the manager's title uses the facility's name (Q8).
- **Open:**
  - the parent's note card wasn't seen end to end (U15 Kid has no team; the read rule allows it);
  - Joel's phone and iPad check after merge.
- **Staging test data:**
  - a pen and one test note for "U15 Softball Pitcher";
  - a pen for Andre Boateng;
  - `u15-sbpitch-03123297@example.com` has the throwaway password.

## 2026-11-17 · N1 Stage B (menu, roster page, Manage, No coach yet) · **production** (DB + app, v344 live Nov 17), branch `n1b-sidebar-roster`, PR #89 merged (`6ca2a75`), cache `kb-shell-v344`

- **Packet:** `plans/n1-navigation-and-home.md` Stage B. Preconditions `plans/n1b-preconditions.md`: Joel, "yes to all"
  (Q1-Q8, the migration, the policy sentences). Evidence `plans/n1b-evidence.md`.
- **Database (staging only so far):**
  - migration `20261117000000_n1b_remove_from_group`: removing a pitcher's last coach group keeps them on the facility,
    under No coach yet;
  - rollback `supabase/rollback/20261117000000_n1b_remove_from_group_down.sql`;
  - new test `supabase/tests/n1b_remove_from_group.sql` (0 fails); `f1a_acceptance` and `f1c1_chat_acceptance` pass,
    with their notes updated;
  - no RLS change; 32 policies.
- **Built:**
  - iPads and computers: a menu down the left (72px icon rail from 501 to 860px). No bar and no tab row there.
  - Phones: a plain header (wordmark, Chat, avatar) instead of the old sidebar block.
  - No menu or header while charting.
  - The roster is a page; a row opens the pitcher's page (recent sessions, Pitcher settings, Manage, with
    confirmations).
  - The pitcher chip on Chart, Sessions and Trends.
  - Coaches and groups (manager).
  - Account: Delete my account in its own Danger group; on iPads and computers Account also has the profile switcher
    and Sign out.
  - Switching team keeps the view.
  - Policy sentences: "Profile → Your data" becomes "Account" in `privacy.html` (3 places), `terms.html`,
    `delete-account.html` and the in-app terms notice, plus Help's #data step. Joel approved this as a quiet update:
    `TERMS_VERSION` and the Version line are unchanged.
- **Deviations:**
  - The remove sheet uses they / them (the picture says him / his).
  - The menu keeps The spot mark beside the wordmark.
  - Home stays the four squares until Stage C.
- **Production (Nov 17):**
  1. backup `~/knuckleball-backups/2026-11-16-2313-{schema,data}.sql`;
  2. the dry run listed only `20261117000000_n1b_remove_from_group`;
  3. Joel sent `supabase db push --project-ref fkgccjhuimkkbupbanxp`: applied. Function checked (SECURITY DEFINER,
     EXECUTE for authenticated only, no `pitcher_teams` write), 32 policies, the migration list matches the repo;
  4. Joel merged PR #89; v344 is live (the menu code and the new privacy wording confirmed on knuckleballonline.com);
  5. `supabase/schema/schema.sql` regenerated. It also picks up U15's `set_pitch_arsenal`, which wasn't added to the
     file on Nov 6.
- **Open:**
  - Joel's iPhone / iPad checks after merge: the rail on an iPad held upright, and the menu when it's turned sideways.
  - App Store review notes: the delete path is now "Account → Delete my account (at the bottom)", to update when
    submitting.
- **Staging test data:**
  - one 3-pitch bullpen for Andre Boateng (Nov 17);
  - `feed-pitcher-1793899731@example.com` has the throwaway password, and was joined to and removed from the demo
    facility (one removal email attempted to that example.com address; Resend refuses example.com, so none was delivered).

## 2026-11-16 · N1 Stage A (names and the phone menu) · **production** (v343 live Nov 17), branch `n1a-names-phone-menu`, PR #87 merged (`7ec3dbd`), cache `kb-shell-v343`

- **Packet:** `plans/n1-navigation-and-home.md` Stage A. Preconditions `plans/n1a-preconditions.md`; Joel took every
  recommendation (Q1-Q8). Evidence `plans/n1a-evidence.md`.
- **Built:**
  - one `PLACE` labels object;
  - the bar Home · Chart · History · (Roster) · More, with a More screen;
  - Chat as a top-right icon (no Chat on the bar or tabs, no coming-soon page);
  - Sign out asks first, and says how many sessions haven't synced;
  - Account / Pitcher settings headings;
  - the Chart chooser as cards with the last session;
  - computers' tabs renamed;
  - Help: always a Back link, opened inside the store apps (the 17 pages' native link handlers no longer send `help`
    to the Safari sheet), the new names, and the stale "Add a note" step removed.
  - CLAUDE.md's navigation rules rewritten as built.
- **Deviations from the packet:**
  - check 7 leaves "Charting perspective" (charting screen) and sentences that use "charting" as a word;
  - More shows one row per profile instead of the picture's "Sport · Switch" (Q3);
  - the chooser keeps the app's "What will we be charting today?";
  - the pitcher chip waits for Stage B.
- **Open:**
  - **Policy text, Joel's approval needed before production:** `privacy.html` (3 places), `terms.html`,
    `delete-account.html` and the in-app terms notice say "Profile → Your data". The page is now Account, opened from
    More. Proposed: "More → Account → Your data" (Stage B moves Delete my account again, so this may be done once, in
    Stage B, instead).
  - Store-app checks on Joel's iPhone now that v343 is live: Help opens in the app with its Back link; the Chat icon
    (facility logins); device check 18 (open the app twice: the new bar shows with no App Store update).
  - Policy wording "Profile → Your data": Joel didn't pick before merging, so it waits for Stage B (the recommendation).
  - App Store screenshots and the review-note paths get redone once N1 is on production (submission held, Joel
    Nov 16).
  - F1-C2 now needs v344.
- **Staging test data:**
  - two 3-pitch bullpens for Andre Boateng (DS1, Nov 17 UTC);
  - a throwaway password on `feed-coach-1793899731`, `u15-parent-03123297` and `u15-sbcoach-03123297`
    `@example.com`;
  - the view-only family login `n1a-family-1794886284@example.com` (follows "U15 Kid").

## 2026-11-13 · no packet (W1 App Store: no placeholders in the app; privacy host line) · **production on merge**, branch `w1-native-placeholders`
- **Asked by:** Joel ("yes, start both"; privacy wording "I approve", Nov 13). Operator `Nathan <joelhauserman@gmail.com>`.
  **Cache:** v342.
- **Built:** inside the store apps (`isNativeApp()`), a player, parent or teen outside a facility gets no Chat button
  (`dockKeys()`; the "Chat is coming soon" page was a placeholder, Apple 2.1). Website and facility members unchanged;
  coaches already had none. `privacy.html` "Where it lives": Cloudflare (Cloudflare Pages) serves the site; the GitHub
  Pages line is gone. Quiet update: `TERMS_VERSION` and the Version line unchanged.
- **Deviations:** the landing page's Pricing needed nothing: inside the iPhone app it never shows (film, then "Which
  sport?"), and its "Price not set" cards were already hidden.
- **Checked:** `dockKeys()` run for app / web x facility / none x coach / player / view-only (only app + no facility +
  player changes); privacy and tracker load on the local staging site with no console errors.
- **Open:** after merge, confirm v342 on the live site and in the TestFlight app (a player login with no facility: bar =
  Charts · Analysis). F1-C2 now needs v343.

---

## 2026-11-13 · DS1 demo facility seed · **staging and production** (data only), branch `ds1-demo-seed`, PR #84 merged (`3e1f40c`)
- **Asked by:** Joel (DS1 packet; decisions D1-D8 approved Nov 11). Operator `Nathan <joelhauserman@gmail.com>`.
  **Cache:** v341 (no site change: `tools/` never ships).
- **Built:** `tools/seed-demo/` (dry run, run, verify, teardown). Jordan's demo facility, the same on both projects
  from seed `ds1-122`: 13 sign-ins (manager, 2 coaches, 10 adult pitchers; real details only in the git-ignored
  `config.local.json`), 131 backdated sessions (69 pens, 62 games, 4,816 pitches, Jul 1 - Nov 10), 8 chat messages.
  All through the app's own calls with the anon key: no schema, RLS or function change.
- **Ran:** staging first (invite made on operator.html; the first invite had a different facility name and was
  cancelled), then production after the 2026-11-13 backup. Each: `seed.mjs`, the D1 verify SQL (13 profiles'
  `email_verified_at`; production run confirmed with Joel first), `verify.mjs`: **12 of 12 PASS on both** (access per
  account, Trends stories, `session_stats` 0 differences on 20 recomputed, every game line, no leaderboard / notes).
  **No email:** `rate_limit_events` 0 in the last 24 h before and after, both projects. Production went from 76 to 90
  profiles (the manager has two coach profiles) and 160 to 291 sessions.
- **Deviations:** `verify.mjs`'s email-count query used `created_at` (the column is `at`); the README's `-f` paths
  needed the full path (the CLI reads them from the repo root). Both fixed on the branch.
- **Open:** Joel's browser look (one Create report per pitcher; chat) and the TestFlight sign-in as Jordan, a coach and a
  pitcher. Jordan changes his password after first sign-in (D6). D2's self-verify hole is a separate packet. When the
  demo ends: teardown SQL or change the shared password (Joel decides).

---

## 2026-11-08 · no packet (Voice at 0.9 speed) · **production**, branch `u16-voice-rate-09`, PR #81 merged (`5f2642d`)
- **Asked by:** Joel: "make the voice .9 speed". Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v341.
- **Built:** `speakCall` sets `rate = 0.9` (was 1.0 since v339). Pitch, language and the iPhone-safe behavior (v340) are
  unchanged. CLAUDE.md's Speech line updated.
- **Deviations:** none. No migration, no function change.
- **Shipped:** v341 live on knuckleballonline.com, www and knuckleball.pages.dev (production config), checked Nov 8.
- **Checked:** Joel, Nov 8: "voice working on iphone now" (v341, production). Nov 10: "airplane mode and silent switch
  both worked as expected" and "android chrome also worked".
- **Open:** none. U16's phone checks are all done; the Play Store app's voice is in Next up.

---

## 2026-11-08 · no packet (Voice silent on iPhone) · **production**, branch `u16-voice-ios`, PR #80 merged (`aeffb05`)
- **Asked by:** Joel: "voice on iphone not working" (v339). Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v340.
- **Found:** not reproducible here; Chrome speaks. Two iPhone Safari quirks fit:
  - a `speak()` made right after `cancel()` is dropped, and every call ran `cancel()` first;
  - naming a voice (`u.voice`) can leave a call silent.
- **Built:**
  - `cancel()` only when a call is still playing, then the new call about 60 ms later. Nothing playing = speak at once,
    inside the tap.
  - No voice is named when the browser's default voice is on the device (always so on iOS). The first local en-US voice
    is named only when the default is a network voice.
  - The utterance stays referenced until it ends.
- **Checked (Chrome with a stand-in speech engine):**
  - Idle: one speak, no cancel, 12 ms after the tap.
  - Playing: cancel, then speak 66 ms later.
  - Two quick re-calls: only the last one speaks.
  - Voice picker: iPhone voices name none; a Chrome network default names the local "Samantha".
  - The tap where the pitch went is still silent.
- **Open:** none. Calls play on Joel's iPhone (Nov 8, v341).
- **Apply order:** merge. No function deploy, no migration.

## 2026-11-08 · no packet (Voice reads at normal speed) · **production** (PR #78 merged Nov 8, `4826a47`; v339 live on all three addresses), branch `u16-voice-rate`
- **Asked by:** Joel, after U16 shipped: "lets read at 1". Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v339.
- **Built:** the Voice call's speech rate goes from 1.1 (the packet's) to 1.0, the phone's normal speed. Nothing else
  changes. The U16 entry below records 1.1, which is what v338 shipped.
- **Apply order:** merge. No function deploy, no migration.

## 2026-11-08 · U16 Voice call · **production** (PR #77 merged Nov 8, `cdec18c`; v338 live on all three addresses; `send-session-report` deployed to production, version 46), branch `u16-voice-call`
- **Asked by:** Joel's U16 packet (`plans/u16-voice-call.md`, saved verbatim). He approved all eight preconditions
  decisions as recommended: "yes to all" (`plans/u16-preconditions.md`). Operator `Nathan <joelhauserman@gmail.com>`.
  **Cache:** v338. No migration.
- **Built:**
  - **The call.** The target tap says "<pitch type> <area name>" out loud: a bullpen's first tap, or a Live Game's intent
    tap when the game started with Intent = Yes.
  - **Words.** The full stored pitch name ("Four Seam Fastball middle up extra"). The names follow the batter side, never
    the perspective. A "no batter" pen is named as against a right-handed batter.
  - **Names.** One function, `zoneAreaName`, names all 25 cells from `zoneNumberFor` and a new `ZONE_NAMES` table in the
    tracker. Ring cells add "extra" above or below the zone and "plus" off either side.
  - **Speech.** On-device `speechSynthesis` only: no network, no files. It uses the first local en-US voice, rate 1.1,
    and `cancel()` before each call. The tap that marks where the pitch went is silent and doesn't cut a call off.
  - **The switch.** Voice On / Off sits under the perspective chips: in the 9-dot sheet on phones, beside the chart on
    iPad and laptop. It's one per-device setting, `kb:voice`, On by default. It's hidden in a game without Intent and
    wherever the browser can't speak.
  - **Amendment 17.** The report's `ZONE_NAMES` say "up and away" / "middle away" (were "up and out" / "middle out").
    New reports only; sent reports are never touched.
  - **Pre-push check.** `.githooks/pre-push` now refuses a push where the app's nine names differ from the report's.
  - **Docs.** A Help line (`#voice`), and `plans/u16-speech-table.md` (every cell × side, generated from the app's
    function).
- **Checks (staging, Chrome, the speech call recorded instead of played):**
  - **Softball pen (390):** all 100 cell × side × perspective calls match the packet. The call is handed to speech
    0.3 ms after the tap, in the local voice "Samantha", en-US, rate 1.1, `cancel()` first.
  - **Changing the call:** Reset target and a new tap give a second call, with the first cancelled.
  - **Voice Off:** silent; kept after a reload.
  - **No-batter pen:** named vs RHB.
  - **Baseball pen (behind the pitcher):** the same screen cell says "up and in plus" vs LHB and "up and away plus" vs
    RHB.
  - **Live Game, Intent No:** no switch, no speech.
  - **Live Game, Intent Yes:** one call on the intent tap, none on the next tap.
  - **All 21 catalog names:** spoken in full.
  - **Layouts:** the switch shows at 768 / 1180 / 1440 with no sideways scroll.
  - **Report:** a locally rendered report lists "3 (up and away)", "6 (middle away)".
  - `deno check` passes.
- **Deviations from the packet:**
  - The report function changes (Amendment 17, decision 1), so acceptance 9's "no function change" doesn't hold.
  - Baseball has 13 pitches, not 12.
  - "Re-tap a different target" is Reset target / ‹ Back, then a new tap.
  - Not checked yet: acceptance 1-7 by ear on a real phone, including the silent switch, airplane mode and the
    ~300 ms timing (Joel). The Play Store Android app can't speak: its WebView has no `speechSynthesis`, so the switch is
    hidden there. A native text-to-speech plugin is a later step.
- **Apply order:**
  1. Joel merges the PR (site v338).
  2. `supabase functions deploy send-session-report` to production.
  3. No migration, no backup needed.

## 2026-11-06 · U15 charting batch · **production** (PR #76 merged Nov 6, `168408d`; v337 live; migration applied to production after the 2026-11-06 backup), branch `u15-charting-batch`
- **Asked by:** Joel's U15 packet (`plans/u15-charting-phone-batch.md`, saved verbatim). He approved the preconditions
  report's seven decisions as recommended: "1. ok 2. ok 3. correct 4. yes 5. yes 6. yes 7. ok"
  (`plans/u15-preconditions.md`). Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v337.
- **Database:** migration `20261106000000_u15_pitch_arsenal` adds `set_pitch_arsenal(p_pitcher, p_types text[])`.
  - It accepts the pitcher's own login (a parent for their player) or any coach who can see the pitcher on a current,
    non-archived team.
  - No table, grant or policy change; policies 32.
  - Applied on staging and recorded in staging's migration history.
  - Rollback `supabase/rollback/20261106000000_u15_pitch_arsenal_down.sql`; test `supabase/tests/u15_pitch_arsenal.sql`.
- **Built** (the CLAUDE.md "Charting screen batch (U15)" section has the detail):
  - **The Pitches bubble.** One editor for a pitcher's pitches: add, remove with a confirm, and edit relative accuracy
    inline. It opens from the "+", from holding a pitch chip, and from Profile.
  - **Who can edit:** assistants and facility group coaches can now edit pitches and their accuracy cells. Name, throws,
    uniform and radar gun stay head coach only.
  - **The clock is retired everywhere;** times already recorded still show.
  - **Perspective:** a bullpen opens behind the pitcher, a Live Game behind the catcher. Phones get a Catcher / Pitcher
    button that locks after the first pitch.
  - **Switching pitchers:** coaches tap the pitcher's name to switch: Save / Discard / Keep charting. A saved game
    continues through the R3 hand-off.
  - **Parent's player profile:** Pitch mix and Relative accuracy move up under the photo.
  - **Mid-session safeguards:** a session keeps its colour order, and a pitch removed mid-session stays in that session's
    new report.
- **Deviations from the packet** (all in the preconditions report, section B):
  - there was no U5 start question to remove, so only the bullpen default changed;
  - the phone "+" sits right of the single Windup / Set flip button. On Live Game phones it's at the start of the pitch
    row, because Windup sits in the scoreboard there;
  - the baseball list has 13 pitches;
  - Live Game phones get the Catcher / Pitcher button on a slim line under the scoreboard;
  - no team score is carried (the app has none);
  - the continuation reuses the existing "Continue from where X left off?";
  - pitch edits are online only;
  - the direct write and `coach_set_pitch_types` stay until cached apps update, removed by a later migration.
- **Tests (staging):** `plans/u15-crosscheck.md` (four widths, both sports, bullpen and Live Game, acceptance 1–8) and
  `plans/u15-rls-matrix.md`.
  - The RLS matrix is identical before and after.
  - The function's 15 caller cases and 5 validation checks all pass.
  - Two-pitch proof: `ra` against the old cells, then `miss` after the edit.
  - A mid-game switch linked reliever → starter with one inherited runner.
  - R3 Stage B's test passes. Its fixture's second pitcher has left Staging Knights; a scratch copy used the team's
    current one.
  - Staging test data from these checks:
    - one saved pen and two saved games (one starter, one reliever) on Staging Knights;
    - the rostered staging pitcher's pitches put back as they were;
    - the U15 test logins above.
- **Apply order (Joel):**
  1. Backup.
  2. Production migration `20261106000000_u15_pitch_arsenal` (`supabase db push`, DEPLOY.md).
  3. Merge the PR (site, v337).

  No Edge Function deploy: no function changed.
- **Open:**
  - Joel's phone check after it ships.
  - A later migration removes the direct `pitch_types` write and `coach_set_pitch_types`, once cached apps have updated.
  - F1-C2 now needs v338.


## 2026-11-05 · Nothing under a coach's open roster · **production** (PR #73 merged Nov 5, v336 live)
- **Asked by:** Joel: "when you tap on roster in the coach mode, there shouldn't be anything showing below the roster
  list. even if it's just one pitcher, it should be blank". Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v336.
- **Built (`render`):** while a coach's roster list is open where it rolls up (phones and iPads up to 860px,
  `rosterCanCollapse`), the page under it is empty: no pitcher header, page, Privacy / Terms line or Sign out. The bar
  stays. Picking a pitcher, or any bar button, brings the page back.
- **Tests (staging, Chrome, 390px touch, coach):** Home shows; Roster → the list alone (2 pitchers), nothing below;
  pick a pitcher → Home again with header, footer and Sign out; Roster then Analysis → History.
- **Shipped:** merged Nov 5 (84ae0d2); live `sw.js` shows v336 on knuckleballonline.com, www and
  knuckleball.pages.dev, all on the production database.
- **Open:** Joel's iPhone check.

## 2026-11-05 · Bar taps land at the top; no Chat under the roster · **production** (PR #71 merged Nov 5, v335 live)
- **Asked by:** Joel: "every time you tap on a button on the docked bar on a phone, you should be sitting right at the
  top of the page. the banner and logo should be seen"; "when I click on roster, no need for chat to show up below the
  roster on a phone". Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v335.
- **Built (`dockGo`):** every bar button lands at scroll 0. Before, Charts and Analysis landed with the pitcher's name
  at the top, which put the banner just off screen. Roster tapped while on Chat switches to Home under the opened list.
- **Tests (staging, Chrome, 390px touch, coach):** from 1,500px down, Charts, Analysis, Roster and Charts again each
  land at 0 with the banner fully in view. Roster from Chat: the list open, Home under it, no chat on the page.
- **Shipped:** merged Nov 5 (142a5b2); live `sw.js` shows v335 on knuckleballonline.com, www and
  knuckleball.pages.dev, all on the production database.
- **Open:** Joel's iPhone check.

## 2026-11-05 · The bar steps aside while the keyboard is up · **production** (PR #70 merged Nov 5, v334 live)
- **Asked by:** Joel: "when you tap on the message button in the chat section of a phone, the docked bar should
  disappear. it should reappear when the keyboard goes away". Operator `Nathan <joelhauserman@gmail.com>`.
  **Cache:** v334.
- **Built (`bullpen-tracker.html`):** while a field that types has focus (a chat message, or any text box:
  `typedFieldFocused`), `html.kb-typing` hides the bar; it shows again when focus leaves. Checkboxes, buttons and the like
  don't count. The check waits 120ms on focus-out, so the chat thread's 5-second refresh doesn't flash the bar.
- **Tests (staging, Chrome, 390px touch):** the bar shows; focus a text box and it's hidden; a re-render while typing
  keeps it hidden; blur and it's back. Chat's own message box needs a facility login (none on staging now); it's the
  same focus rule.
- **Shipped:** merged Nov 5 (896de44); live `sw.js` shows v334 on all three addresses.
- **Open:** Joel's iPhone check in Chat.

## 2026-11-05 · Account button up top on phones; Profile becomes a gear beside the name · **production** (PR #69 merged Nov 5, v333 live)
- **Asked by:** Joel: the profile switcher button ("JC" on Joel Chaos) moves up into the Team / Signed in as section, on
  the right, on phones; the tappable "Profile" button becomes a gear, right of the player's name. Operator
  `Nathan <joelhauserman@gmail.com>`. **Cache:** v333.
- **Built (`bullpen-tracker.html`):**
  - Phones: the account button sits on the right of the Team / Signed in as section (the coach's team line, where the
    phone-only Profile button was); the row above the pitcher's name keeps only "‹ Back". iPad and laptop are
    unchanged.
  - Every size: a gear right of the player's name opens Profile (the coach's own, or the player's). It replaces the
    coach's Profile button and the account menu's Profile item, which stays only when no player is on screen (a coach
    with an empty roster). A coach still taps the name or photo for Player Profile.
- **Tests (staging, Chrome):**
  - Phone (390px), coach and pitcher: one account button, inside the top section, 20px from the right edge; its menu
    opens on screen; the gear sits right of the name and opens Profile.
  - Laptop (1280px): the account button is where it was; the gear is there too.
  - No sideways scroll.
- **Note:** on a phone, a long name now shortens with "…" a little sooner, to make room for the gear.
- **Shipped:** merged Nov 5 (0349c49) after #68; live `sw.js` shows v333 on all three addresses.
- **Open:** Joel's iPhone check.

## 2026-11-05 · Phone fixes: reach the top, the bar on Chat, Sign out at the bottom · **production** (PR #68 merged Nov 5, v332 live)
- **Asked by:** Joel, on an iPhone with v331: "can't scroll all the way up ... to view the knuckleball banner and
  logo"; "when I tap chat, the bar jumps up about 1/4 the way up the screen"; "on all phones, the sign out button should
  be at the very bottom of the page". Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v332.
- **Cause (by reasoning; not reproducible in Chrome, and Safari in the iOS Simulator wouldn't accept automation):**
  - History draws each report as it nears the screen. A report drawn ABOVE the reader (after a fast scroll down, then
    back up) added ~3,000-8,000px above them; Chrome hides that with scroll anchoring, iPhone Safari has none, so the
    top kept moving away.
  - The bar's buttons did a long animated scroll up to the top. iPhone Safari takes an upward scroll as the reader's and
    brings its own toolbar back, lifting our fixed bar above it.
- **Built (`bullpen-tracker.html`):**
  - A report that draws above the screen scrolls the page by the height it added, so the reader stays put.
    `html{ overflow-anchor:none }`, so every browser does the same thing.
  - The bar's buttons jump to the top at once, before the page changes; no more animated scrolls.
  - Every phone: Sign out at the very bottom of the page, under Privacy / Terms. It was already there for coaches;
    pitchers, parents and teens had it near the top. Wider screens are unchanged.
- **Tests (staging, Chrome, 390px touch):**
  - A 7,825px report drawn just above the screen: the card under it stayed at the same spot (−42px before and after).
  - The top is reachable: scroll 0 shows the banner.
  - Roster and Chat from 20,000px down land at 0 at once.
  - Pitcher: one Sign out, in the footer, at the bottom of the page.
- **Shipped:** merged Nov 5 (c559561); live `sw.js` showed v332 on all three addresses.
- **Open:** Joel's iPhone check of both. Whether he uses Safari or the home-screen app matters
  for the bar: Safari's own toolbar still comes and goes as you scroll.

## 2026-11-05 · Navigation: the bottom bar on phones and iPads · **production** (PR #67 merged Nov 5, v331 live)
- **Asked by:** Joel; answers A–F in the session (A wordmark goes Home; B Profile in the account menu; C coach taps the
  name for Player Profile, Leaderboard hidden for now; D Chat on every player bar, "Soon" outside a facility; E the bar
  always on phones and iPads, computers keep the tab bar; F parents and teens are players; view-only family: Analysis ·
  Profile). Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v331.
- **Built (`bullpen-tracker.html`):**
  - Phones and iPads (`dockDevice()`: touch screen, or ≤500px): the bottom bar always shows (no more sliding away on
    scroll), hidden only on the charting screen; iPads get it centered, 560px wide.
  - Bar: coaches Charts · Analysis · Chat (facility only) · Roster; players / parents / teens Charts · Analysis ·
    Chat ("Soon" badge and a coming-soon page outside a facility); view-only family Analysis · Profile. No Home or
    Profile buttons.
  - No tab bar under the pitcher's name on phones and iPads (the archived-team banner stays); History / Trends sit
    above All / Bullpen / Live Game. Analysis opens History. Computers keep the tab bar, without Leaderboard.
  - The KNUCKLEBALL wordmark goes Home; Profile added to the account menu; a coach taps the pitcher's name or photo
    for Player Profile. Sign-in still lands on Home's four tiles.
- **Tests (staging, Chrome):** coach at 390px (touch): Home with Charts · Analysis · Roster and no tab bar; Analysis →
  History with the History / Trends tray; the bar still on screen after scrolling 2,500px; name → Player Profile;
  wordmark → Home; account menu → Profile; Charts → the Bullpen / Live Game question. iPad 820px (touch): same bar,
  centered; on the charting screen no bar and no tabs. Laptop 1280px (no touch): no bar; tabs Home · New Session ·
  History · Trends · Player Profile (no Leaderboard). Pitcher at 390px: Charts · Analysis · Chat (Soon); Chat shows
  "Chat is coming soon." No sideways scroll anywhere. Not run: a view-only family login (no F1-G link on staging now).
- **Shipped:** merged Nov 5 (6822c28); live `sw.js` shows v331 on all three addresses.
- **Open:** Joel's iPhone found two scrolling problems: see the next entry up.

## 2026-11-05 · History bars open and close their reports · **production** (PR #65 merged Nov 5, v330 live)
- **Asked by:** Joel ("the bar that has the date, the number of pitches, strike percentage, accuracy percentage... should
  be a collapsable bar"). Operator `Nathan <joelhauserman@gmail.com>`. **Cache:** v330.
- **Built:** tapping or clicking a session's bar (or Enter / Space on it) closes or opens everything under it: the
  report, or the plot and table, plus notes, Email / Copy Report URL and Delete. Open by default (the feed); an arrow
  shows the state (› closed, ⌄ open); `aria-expanded` set. Closed ones stay closed for that page load; a drawn report is
  kept, so reopening is instant.
- **Tests (staging, Chrome, 390 px):** a report card 3,602 px tall closes to its 118 px bar and reopens with the report
  already drawn; Enter closes it too; a card without a report closes; the arrow stays inside the bar; no sideways
  scroll.
- **Shipped:** merged Nov 5 (7e6f8f8); live `sw.js` shows v330 with the change on knuckleballonline.com, www and
  knuckleball.pages.dev, all on the production database.
- **Open:** Joel's phone check.

## 2026-11-05 · Change-email box shows the real reason · **production** (PR #64 merged Nov 5, v329 live)
- **Asked by:** Joel, after "Couldn't start the change. Check your connection and try again." on production. Operator
  `Nathan <joelhauserman@gmail.com>`. **Cache:** v329. No function change.
- **Why:** that text was the catch-all for any answer the app didn't recognise (a 401, a 500, a non-JSON reply), so it
  hid the cause. On production no change request was recorded, so it failed before the email step; the function's
  logs aren't reachable from here.
- **Built:** an unrecognised answer now shows "Couldn't start the change. The server said: <reason> (HTTP <status>)";
  a 401 says the sign-in expired; "check your connection" only when no answer came back. Known codes keep their
  messages.
- **Tests (staging, Chrome):** 500 with JSON, 500 with plain text, 401, a known code (same_email), no network, and a
  real call to staging's function with a bad token (a real 401, no email possible): each shows the right message.
- **Found while looking (no code change):** the missing verification emails bounced at Cloudflare Email Routing
  (`nate+chaoscoach@` / `nate+chaosparent@knuckleballonline.com`: "+" addresses have no route without
  Subaddressing), and Resend then suppressed further sends to them. See Waiting on Joel.
- **Shipped:** merged Nov 5 (91e7d9b); live `sw.js` shows v329 with the new messages on all three addresses.
- **Open:** Joel's retry shows the real reason.

## 2026-11-05 · HF1 History as a feed · **production** (PR #63 merged Nov 5, v328 live)
- **Asked by:** Joel; answers A–F in `plans/hf1-preconditions.md`. Operator `Nathan <joelhauserman@gmail.com>`.
  **Cache:** v328. No database, function or report change.
- **Built (`bullpen-tracker.html`):**
  - History is a feed: every saved session's frozen report is drawn under its card as you scroll (no tap, no "View
    report" tab); 20 at a time, "Show older sessions" for more.
  - Reports are fetched as they near the screen, made inert like `report.html` and drawn in a shadow root; a copy is
    kept on the device (`kb-reports`, IndexedDB, max 100, cleared at sign-out) so it opens offline after that.
  - Sessions started from Nov 5 get their report made the first time they're on screen; older ones without one keep
    **Create report** (plus the card's plot and table).
  - **Copy Report URL** replaces View report (copies only; the link opens the same report page). Email report
    unchanged; Share kept in the installed app.
  - The coaches' notes box is gone; existing notes show read-only (History and the report page). `session_notes`
    untouched.
  - A row's "New" dot clears once its card is on screen. Phones: **↑ Back to top** at the end of History and Trends.
- **Tests (staging, Chrome, a throwaway coach on Staging Knights):**
  - Phone (390 px): 17 cards, 11 reports drawn in place, no sideways scroll, no notes box, the existing note read-only,
    Back to top shown and returns to the top. Laptop (1200 px): reports drawn, no Back to top.
  - Report content inert: 0 script or handler elements in the drawn reports.
  - Copy Report URL: "Report link copied."; no tab opened. Create report made the report and it appeared in place;
    the automatic path made one too (its date gate checked by reading the code: no post-Nov 5 session on staging).
  - Offline: after the pitcher was opened online, a reload with no network showed all 17 cards and all 11 reports.
  - Sign-out clears the device copies (11 → 0).
- **Shipped:** merged Nov 5 (88f0e1a); live `sw.js` shows v328 with the feed on knuckleballonline.com, www and
  knuckleball.pages.dev, all on the production database.
- **Open:** Joel's phone check; the first post-Nov 5 session's automatic report. Staging test data: the
  `feed-coach-*@example.com` login (on Staging Knights) and the 2 reports it created there.

## 2026-11-05 · Staging test data removed · **staging** (data only; no branch, no cache change)
- **Asked by:** Joel ("clean up the staging test data"). Operator `Nathan <joelhauserman@gmail.com>`.
- **Removed:** every throwaway `@example.com` test login (29) and what it owned: the "LoadTest Training Center" facility
  (both teams, its sessions and chat), "Card Test Facility", the "Card Test Team" teams, "Coach Gate Test Team", and
  the F1-G, F1-B, service-worker and sign-in-card test logins. In all: 2,004 sessions (pitches, events and stats with
  them), 8 teams, 2 organizations, 3 chat threads, 1 player link, 106 roster rows, 3 facility links, 132 profiles. No
  report files or headshots belonged to them.
- **How:** one staging-only SQL block (refuses anywhere but staging), run as a dry run first (rolled back, no errors),
  then for real. It extends `supabase/scripts/f1a_loadtest_cleanup.sql` to the later tables (chat, player links).
- **Joel's own staging accounts kept:** 30 logins (`nate.j.pugh+…`, nate@knuckleballonline.com), 8 teams, 88
  sessions, and the open "Knuckleball Test Facility" link. Four of his pitchers only left the LoadTest roster; one
  session of his, charted by the LoadTest manager under that facility, went with it.

## 2026-11-05 · Sign-in cards by kind of login · **production** (PR #61 merged Nov 5, v327 live)
- **Asked by:** Joel ("coaches can currently log into knuckleball via the player link. that should not be"). Operator
  `Nathan <joelhauserman@gmail.com>`. **Cache:** v327 (`login.html` is precached). No database or function change.
- **Joel's rules:** only parents and their players, or players themselves, sign in on the Pitcher card; coaches on the
  Coach card; facility managers on the Training facility card. A player a coach adds with no email of their own stays on
  the coach's login and opens only from the Coach card; a player with their own email signs in only on the Pitcher card.
- **Built (`login.html`):** after sign-in the card reads the login's own profile roles. Pitcher card + any coach profile
  → "This is a coach account. Sign in on the Coach card." Coach card + no coach profile → "This is a pitcher or parent
  account. Sign in on the Pitcher card." Both sign straight out. A login with no profile yet goes by its signup
  `intended_role`, or is let through. The facility checks are unchanged. Browser-side, like F1-A's: the server's read
  rules still decide access.
- **Tests (staging, Chrome, the real `login.html`):** six throwaway logins x three cards, all as intended:

  | Login | Pitcher card | Coach card | Facility card |
  |---|---|---|---|
  | coach | refused | signs in | refused |
  | coach + a player they added | refused | signs in | refused |
  | pitcher | signs in | refused | refused |
  | parent | signs in | refused | refused |
  | facility manager | refused | refused | signs in |
  | no profile yet, made as a pitcher | signs in | refused | refused |

  A refused login leaves no session on the device.
- **Production:** one login has a coach profile plus a player the coach added; after this it signs in on the Coach card only.
- **Not changed:** sign-ins inside other pages (`join.html`, `player-link.html`, `accept-invite.html`) keep their own checks.
- **Shipped:** merged Nov 5 (d8c4322); live `sw.js` shows v327 and `login.html` has the new check on knuckleballonline.com,
  www and knuckleball.pages.dev, all pointing at the production database.
- **Open:** Joel's two checks on production (see Now and next). The staging test logins were removed the same day
  (next entry up).

## 2026-11-04 · Hosting move: knuckleballonline.com and www to Cloudflare Pages · **production** (v326)
- **Done by:** Joel, Nov 4 (DNS and Cloudflare are Joel's; no Claude change). Built by `scripts/build-site.sh` (PR #58).
- **Checked Nov 4:** `knuckleballonline.com` and `www.knuckleballonline.com` both answer from Cloudflare Pages
  (`/bullpen-tracker.html` 308s to `/bullpen-tracker`, as on knuckleball.pages.dev); `sw.js` shows v326 with the
  redirect fix (PR #59).
- **Fallback:** GitHub Pages stays on. The repo stays public until the clean week ends Nov 11.
- **Open:**
  - ~~On the custom domains `sw.js` came back `Cache-Control: max-age=14400`~~ -- fixed Nov 5: `sw.js`, `/`, `/login`
    and `/bullpen-tracker(.html)` all return `no-cache` on knuckleballonline.com, www and knuckleball.pages.dev.
  - Joel's iPhone airplane-mode check (see the sw entry below).

## 2026-11-04 · Cloudflare Pages build (allowlist) · **production** (PR #58 merged Nov 4; no cache bump)
- **Asked by:** Joel, to prepare Knuckleball for Cloudflare Pages without changing app behavior. Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `cloudflare-pages-build`, merged Nov 4 (078d995). No served file changed.
- **Built:**
  - `scripts/build-site.sh`: copies an explicit allowlist (119 files: pages, sw.js, configs, manifest, styles, vendor
    scripts and fonts, icons, splash, media, the email logos, robots.txt, sitemap.xml, `_headers`) into `_site/`. It
    fails if a listed file is missing, if `sw.js` precaches a file the build doesn't copy, or if the configs point at
    staging. Nothing from `plans/`, `supabase/`, scripts, docs or tests is copied.
  - `_headers`: `Cache-Control: no-cache` for `/sw.js`, `/` and every page at both `/x.html` and `/x`.
  - `.gitignore`: `_site/`.
- **Checks before merge:** the configs hold only the public URL and anon key; all 87 `sw.js` entries are in `_site/`;
  largest file 3.13 MB (limit 25 MB).
- **Found after:** Cloudflare 308-redirects `/page.html` to `/page`, which broke offline opening; fixed by PR #59.

## 2026-11-04 · Service worker: no redirected responses (Cloudflare Pages offline fix) · **production** (PR #59 merged Nov 4, v326 live)
- **Asked by:** Joel. On knuckleball.pages.dev, reopening the app offline in Safari gave "Response served by service
  worker has redirections" for /bullpen-tracker. Operator `Nathan <joelhauserman@gmail.com>`. Branch
  `sw-no-redirected-responses`. **Cache:** v326.
- **Cause, reproduced locally:** Cloudflare 308-redirects /page.html to /page. The install's fetch followed it and
  stored the redirected response under /page.html. Browsers refuse a redirected response for a page open. With a local
  server that redirects like Cloudflare, v325 stored /bullpen-tracker.html, /login.html and /index.html as REDIRECTED.
  Offline, /bullpen-tracker.html failed (Chrome net::ERR_FAILED) and /bullpen-tracker said "Offline and not yet cached".
- **Changed (sw.js only):**
  - nothing redirected is ever stored or served: the body is copied into a fresh response (`unredirected`);
  - /page and /page.html share one stored copy under /page.html (`cacheKey`);
  - when a page open comes back as a redirect, the page itself is fetched in the background and stored, so the
    stale-while-revalidate refresh still works on Cloudflare;
  - v325 → v326.

  No change to what is precached, to Supabase / media bypasses, or to drafts and the outbox (which live in
  localStorage / IndexedDB, not in the cache).
- **Tests (Chrome, local server):**
  - **Upgrade v325 → v326 on the Cloudflare-style server:** a signed-in staging test pitcher had a saved pen held in
    the outbox (database blocked) and a 2-pitch draft. After the upgrade, the old cache was gone, every page was
    stored clean, and the outbox (3 pitches) and draft (2 pitches) were intact.
  - **Offline (server down, database blocked):** /bullpen-tracker(.html), /login(.html), /, /index.html, /join?t=…,
    /privacy.html and /help all opened, with the draft offered and the outbox kept.
  - **Back online:** the pen synced and the draft stayed.
  - **Fresh install** on the GitHub-style (no redirects) and the Cloudflare-style server: everything stored clean and
    opened offline both ways.
  - **Background refresh:** a page changed on the redirecting server was picked up after one online visit to its .html
    address and shown offline.
- **Safari (real Safari via safaridriver, Cloudflare-style local server, staging only):** all 5 steps passed --
  reproduce on v325, upgrade with draft and outbox kept, offline open at /page and /page.html, sync back online.
- **Shipped:** merged Nov 4 (3919918); live `sw.js` shows v326 with the fix on knuckleballonline.com and
  knuckleball.pages.dev.
- **Open:** Joel's own iPhone airplane-mode check on the live site.

## 2026-10-31 · Operator page for facility signup links · **production** (database, function and page; PR #57 merged Oct 31)
- **Asked by:** Joel ("yes, build the operator page after F1-B"), instead of pasting SQL when a facility emails.
  Operator `Nathan <joelhauserman@gmail.com>`. Branch `operator-facility-links`. No cache bump: the page isn't in the
  app shell.
- **Built:**
  - `operator.html`: sign in, then fill in facility name, manager's email and each side's level → the one-time link
    with Copy and "Email it from my mail app" (a ready message). Recent links show as open / used / expired, with Copy,
    Email and Cancel.
  - Edge Function `facility-invites` (list / create / cancel). It refuses anyone not in OPERATOR_EMAILS and sends no
    email.
  - Migration `20261103000000_operator_facility_links`: `facility_email_status(email)`, service role only. It refuses
    up front an email that already runs a facility, is on a team, or is a pitcher or parent login.
  - Policies stay 32.
- **Checks (staging browser at 390 px):**
  - signed out shows the sign-in;
  - a non-operator sees "operator only";
  - an email on a team and an email that runs a facility are both refused with a plain reason;
  - a new email gets its link, note and mail-app message;
  - the list shows the three states;
  - Cancel turns a link Expired.

  To run as an operator, I briefly added a staging test login to staging's OPERATOR_EMAILS. It was restored straight
  after; the value's hash matches the original.
- **Open:**
  - **Production (Oct 31):** backup `2026-10-31-2158`, migration applied and `facility-invites` deployed (Joel asked me to
    run both). Structure identical to staging except `session_dots_since` (by design); policies 32;
    `facility_email_status` callable by neither anon nor authenticated; an unsigned call to the function gets 401.
    `schema.sql` regenerated.
  - Merged Oct 31 (b6b1203); `operator.html` is live. Joel's first real use on production confirms the operator sign-in.
  - Staging test data: the cancelled "Operator Test Facility" link; Joel's open "Knuckleball Test Facility" link.

## 2026-10-31 · F1-B (QR join codes) · **production** (database and site; PR #56 merged Oct 31, v325 live)
- **Asked by:** Joel ("keep going"; answers A–E in `plans/f1b-preconditions.md`). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `f1b-qr-join`. **Cache:** v325.
- **Database:** migration `20261102000000_f1b_qr_join` (staging, then production Oct 31 after backup `2026-10-31-1445`;
  Joel ran the `db push`). Production check: structure identical to staging except staging's operator-page function
  (its own PR) and `session_dots_since` (by design); policies 32; `coach_groups` now client-readable only as id, team_id,
  coach_id, created_at, with no table-wide grants left on either group table.
  - `group_join_info`, `join_group_via_token`, `my_group_codes` and `rotate_group_code`.
  - **Security fix:** restores F1-A's intended column-only grants on `coach_groups` / `coach_group_members`.
    Supabase's default table-wide SELECT had let a side's coaches read every coach's join code. Production has the same
    gap until this migration runs.
  - Policies stay 32.
- **App:**
  - `join.html?c=`: parents first (make a parent account or sign in, then "Join as:"), plus a small link for adult
    pitchers; the self-join form has no age question.
  - Tracker: "Show my join code" (full screen, black on white, works offline), "All join codes" for the manager,
    Share link, Print, New code (confirm); a Join codes section on the coach Profile.
  - `qr-print.html`: black and white, one letter page per coach, the wordmark and the coach's name.
  - `vendor/qrcodegen.js`: Nayuki v1.5.0, MIT, unmodified; source and sha256 in `vendor/qrcodegen.VERSION`.
  - `parent-signup.html` accepts `next=join.html?c=`.
- **Checks (staging):**
  - **F1-B acceptance:** 0 hard fails. Covered: code info before sign-in; who sees which codes; joins (a parent's
    player, again, by a second coach's code, an adult pitcher, a 13–17 login refused, an unanswered age, a coach, the
    wrong sport, a bad code, someone else's player); regenerate (who may; the old code stops; joined pitchers stay); the
    token not directly readable; an archived side.
  - **Regressions:** F1-A, F1-C1 and F1-G tests 0 hard fails each, after the grant change.
  - **Browser:**
    - Chrome's own barcode reader decoded the on-screen code to exactly the join address.
    - A new parent went from the code to an account, picked their player in "Join as:", and the player joined Blake
      Coach's group, marked New.
    - An existing parent signed in on the code page and joined a player.
    - The adult link hides the age question.
    - The manager's print page has 3 sheets, and the top bar hides when printing.
    - The coach's code shows offline.
    - After a regenerate, the old address says "Link no longer valid" and the new one opens.
    - No sideways scroll at 390 px.
- **Deviations:**
  - No coach photo on the join page.
  - The encoder is about 42 KB with comments, not "~5 KB".
  - The existing parent sign-up page waits on its verification email before going on; on staging that took over a
    minute once. Unchanged by this work, noted.
- **Open:**
  - Merged Oct 31 (5de30d3); live `sw.js` shows v325, and `qr-print.html` and `vendor/qrcodegen.js` are served.
  - Staging test data: `f1b-parent@example.com` with player "F1B Kid"; a LoadTest 019 join.

## 2026-10-29 · F1-D (one "‹ Back"; the bar stays) · **production** (PR #54 merged Oct 29, v324 live)
- **Asked by:** Joel ("let's do F1-D next"; answers A–C in `plans/f1d-preconditions.md`). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `f1d-back`. **Cache:** v324. No database or function change.
- **Built:** one "‹ Back" at the top left of the page that goes to the section's first screen. It shows on:
  - the start questions (→ the chooser);
  - an opened History session (→ the list, on that card);
  - a chat thread (→ the list);
  - the accuracy painter or Add a player (→ the top of Profile);
  - a coach's Player Profile (→ the roster).

  It never shows on the charting screen or on a section's first screen. Removed: the chooser's two "‹ Back" placements
  (header and phone brand strip), the start questions' in-form "‹ Back", and the chat thread's "‹ Chats".
- **Checks (browser, staging logins):** Back present / absent and where it lands, for each screen above:
  - at 390 px as a pitcher (the child's sign-in at the facility);
  - at 390 px as a parent;
  - at 390 px and 1180 px as a coach.

  On the charting screen, 0 Back buttons, even before the first pitch. No sideways scroll.
- **Deviations from the packet:** the packet's five-segment bar is not built. Joel's later decisions (Home, Analysis)
  stand, so decision A leaves the bar as it is.
- **Shipped:** merged Oct 29 (fd1f0af); live `sw.js` shows v324.

## 2026-10-29 · F1-G (linked sign-ins for a parent's player) · **production** (database, functions and site; PR #52 merged Oct 29, v323 live)
- **Asked by:** Joel ("let's do F1-G next"; answers A–L in `plans/f1g-preconditions.md`). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `f1g-player-links`. **Cache:** v323.
- **Database:** migration `20261101000000_f1g_player_links` (staging, then production Oct 29 after backup `2026-10-29-2303`;
  Joel ran the `db push`).
  - New tables: `player_links` and `player_link_invites`.
  - Profiles get the role `child`.
  - New helpers `is_linked_to` and `can_chart_for`, and the link functions.
  - 10 read rules edited; policies stay 32.
  - `sync_session`, the leaderboard, the report-reason function, the join functions and 5 chat functions updated.
- **Edge Functions (staging, then production Oct 29):** `send-session-report` (a linked parent or the child may send to the saved contacts)
  and `export-account` (`player_access.csv`).
- **App:**
  - `player-link.html`: the child makes their own sign-in, and an adult signs in to or makes a parent account.
  - Linked players appear in the switcher ("Parent" or "View only" badge).
  - A linked player's Profile is read-only and has "Stop following".
  - The creator's Profile has "Who can see <player>": links, Copy / Share, Cancel, Remove.
  - Friends and family get no Charts, Chat, Leaderboard, Contacts or delete.
- **Policy pages:** linked sign-ins additions on `privacy.html` and `terms.html`, approved by Joel Oct 29 ("yes") as a
  quiet update: Version 2026-10-29, `TERMS_VERSION` stays 2026-10-17.
- **Checks (staging):**
  - **F1-G acceptance:** 0 hard fails. Covered:
    - who can make links;
    - link info shown before sign-in;
    - accepting by role, including wrong login kinds, used and expired links;
    - the limits (2 parents, 1 child, 5 friends and family);
    - reads per role;
    - charting (the second parent and the child save; friends and family, a stranger, or charting as someone else
      are refused);
    - creator-only actions refused for the others;
    - direct table reads denied;
    - chat per role;
    - leave and remove;
    - account purges.
  - **Regressions:** F1-C1 chat test 0 hard fails; F1-A test 0 hard fails; A1 deletion test 21 checks, same
    outcomes.
  - **Every-login read matrix (47 staging logins):**
    - Straight after the migration, 0 differences apart from the two new tables, which every login is denied.
    - After the browser test, 4 logins differ. All of it is the new 3-pitch pen: the creator, coach A and the manager
      each see +1 session, +3 pitches, +1 stats row. Parent 02's change is their own History "seen" mark.
  - **Rollback:** the down script restored staging's structure exactly (function, policy, column, trigger and cron
    hashes), and the migration was then re-applied.
  - **Browser at 390 px:**
    - the creator makes three links;
    - parent 02 joins through the link and charts a 3-pitch pen, which is saved, sealed, with stats, charted as the
      player;
    - a new friends-and-family account sees History only;
    - a new child sign-in lands on the player with the coach's chat;
    - the creator removes friends and family;
    - parent 02 stops following.

    No sideways scroll at 390 or 360 px.
- **Deviations:** see "Choices made while building" in `plans/f1g-preconditions.md`. In short:
  - linked parents and the child chart as the player;
  - friends and family also read coach notes;
  - adults need a parent account;
  - one unused link per role.
- **Production checks (Oct 29):** structure identical to staging except `session_dots_since` (by design); policies 32;
  no client grants on the two link tables; `schema.sql` regenerated.
- **Open:**
  - Merged Oct 29 (ab38bae); live `sw.js` shows v323, `player-link.html` serves, the privacy page has the new text.
  - **Known:** a removed person's device keeps its cached copy of the player until it next loads online or signs out.
  - **Staging test data:** links on LoadTest 001, plus logins `f1g-family@example.com` and `f1g-child@example.com`.

## 2026-10-29 · F1-C1 (Chat inside training facilities) · **production** (database, function and site; PR #50 merged Oct 29, v322 live)
- **Asked by:** Joel ("let's do chat next"; answers A–F in `plans/f1c1-preconditions.md`). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `f1c1-chat`. **Cache:** v322.
- **Database:** migration `20261031000000_f1c1_chat` (staging, then production Oct 29 after backup
  `2026-10-29-2030`; Joel ran the `db push`).
  - New tables: `chat_threads`, `chat_messages`, `chat_reads`, `chat_reports`. No client grants and no policies, so
    the policy count stays 32.
  - 18 `chat_*` functions.
  - `move_between_groups`: the open thread moves with the pitcher.
  - `a1_purge_profile`: the person's messages become "Deleted account" with the text blanked.
  - pg_cron `f1c1-chat-clear` (daily, 09:41 UTC).
- **Edge Function:** `export-account` adds `chat_messages.csv` (staging, then production Oct 29; Joel deployed).
- **App:**
  - a Chat tab and a Chat bar button with a count, only for logins with a facility;
  - the thread list (the manager also gets Reported messages);
  - the compose (pen) button;
  - a thread: pinned shelf, messages, Pin / Delete / Report, Close this chat, a 2,000-character box;
  - polling at 30 s / 5 s.
- **Policy pages:** additions on `privacy.html` (what we collect, "At a training facility", keeping and deleting)
  and `terms.html` ("Chat at training facilities"). Joel approved the words Oct 29 ("approved, update quietly without
  the I agree box"): Version 2026-10-29; `TERMS_VERSION` stays 2026-10-17, so no "I agree" box.
- **Checks (staging):**
  - **Structure vs production:** only the 18 new functions, 4 tables, the clear job and the two intended function
    changes differ. (`session_dots_since` differs on its own: a timestamp from Oct 1.)
  - **Chat acceptance test:** 0 hard fails. Covered:
    - compose choices per role;
    - only the manager posts in the facility thread;
    - the manager's post and pin in a family's thread refused by the database;
    - direct table reads and writes denied for every login;
    - the ordinary team's head sees no chat at all;
    - a 13–17 login before and after guardian approval;
    - a deleted message: hidden from the family, shown to the manager;
    - Report and Resolve;
    - the 6th pin refused;
    - a move: the thread follows, the new coach reads 7 messages, the old coach is out;
    - closing: off the coach's list, read-only for the manager and the family;
    - a departed family keeps read-only access;
    - the back-dated 90-day clear;
    - a purge: messages blanked to "Deleted account".
  - **Regressions:** F1-A acceptance still 0 hard fails; A1 account-deletion test, 21 checks, same outcomes.
  - **Browser at 390 px:** manager → everyone; coach reads the facility thread with no box, writes to a family, pins;
    parent sees 3 unread, replies, reports, deletes; manager sees and resolves the report, and reads the family thread
    with no box; coach closes. No sideways scroll at 390 or 360 px.
  - **Link check:** YouTube links (with `&t=`) open in a new tab with `noopener`. Other sites, look-alike domains and
    HTML or quote tricks stay inert.
- **Deviations:**
  - No `chat_members` table: access is computed from today's groups (it can't go stale).
  - No guardian link and no Friend/extended family role (decision B).
  - On a purge the message text is blanked, not kept for the manager (decision D).
  - A manager's count covers only the facility thread, their own trainees' threads and open reports, not every family
    thread.
- **Production checks (Oct 29):** structure vs staging identical except `session_dots_since` (by design); policies
  32; 4 chat tables with no client grants; `f1c1-chat-clear` scheduled; `schema.sql` regenerated.
- **Open:**
  - Merged Oct 29 (50ac6cf); live `sw.js` shows v322 and the policy pages Version 2026-10-29.
  - F1-G (guardian link and roles), F1-D, F1-B, F1-C2 to come.

## 2026-10-29 · F1-A (training facilities: organizations, manager, coach groups) · **production** (database and site; PR #49 merged Oct 29, v321 live)
- **Asked by:** Joel (the pasted F1 v2 packet, `plans/f1-training-facilities.md`; answers A–G in
  `plans/f1a-preconditions.md`). Operator `Nathan <joelhauserman@gmail.com>`. Branch `f1a-facilities`. **Cache:** v321.
- **Database (staging only):** migration `20261030000000_f1a_facilities`.
  - New: `organizations`, `facility_invites`, `coach_groups`, `coach_group_members`; `teams.org_id` / `teams.kind`.
  - Helpers: `is_facility_team`, `is_org_manager`, `is_group_coach(pitcher, team)`, `coach_sees_pitcher`,
    `is_facility_login`.
  - Functions: `facility_invite_info`, `create_facility`, `my_facility`, `handoff_facility`, `add_to_group`,
    `remove_from_group`, `move_between_groups`, `clear_new_flag`.
  - Triggers that keep groups with the staff and roster.
  - The narrowed R4 (decision D) across 7 read rules and 10 functions.
  - `get_team_leaderboard` refuses facilities; no notes on facility sessions.
  - Policies 30 -> 32.
- **Pages:**
  - `signin.html`: a third card, **Training facility**.
  - `login.html?role=facility`: its sign-in, the contact address as text, and the card checks (decision A).
  - New `facility-signup.html?t=` (precached).
  - Tracker: team `kind`; a facility roster (the manager's grouped by coach and collapsible, with "No coach yet", "New"
    with Clear / Remove, ⋯ with Move to coach / Remove from this coach / Remove from facility / Add to coach, and an
    "N new" count; a pitching coach's own list); Notes and Leaders hidden on facility teams.
  - `css/components.css`: the contact line.
- **Checks (staging):** see `plans/f1a-rls-matrix.md` and `plans/f1a-load-test.md`.
  - **Every-login matrix:** 32 logins, before = after, 0 differences.
  - **R4 / P2 matrices:** unchanged.
  - **Facility acceptance:** 0 hard fails. Covers packet checks 1 (server half), 3, 5, 6 and 9, plus charting, groups
    and handoff.
  - **Check 6 with real accounts:** the Staging Knights head reads coach A's lesson pen for Staging Pitcher; coach B
    reads nothing.
  - **Browser walkthrough (check 1):**
    - the three cards;
    - the facility sign-in with its contact line;
    - a coach refused on the facility card;
    - a bad link and a used link;
    - a real signup through the link, giving two coach profiles and head of both;
    - the manager refused on the Coach and Pitcher cards, then let in on the facility card.
  - **Roster screenshots:** iPad and phone, 390 px with no sideways scroll; a real Clear.
  - **Load test:** 100 pitchers × 20 sessions. Roster at most 1.7 s and History at most 1.1 s (phone, manager); every
    case under 2 s.
  - **Rollback:** proven in an aborted transaction.
- **Deviations:**
  - No `sessions.charted_by`: `logged_by` already is the charter (Q1).
  - No inquiry form or Edge Function (Joel, E). Packet check 2 is dropped.
  - `is_group_coach` takes `(pitcher, team)`.
  - The facility card opens the sport picked on the sign-in page; a new facility opens on baseball.
  - A coach's Remove of a pitcher's last group takes them off the facility **without** the removal email (that
    function is head-only). The manager's "Remove from facility" sends it as before.
  - The load-test seed needed 12 parent logins, not 1 (a login holds at most 10 profiles), and added the three real
    staging pitchers to the facility directly in SQL.
  - `report.html` is unchanged: a facility session can't get notes, so its live notes section never appears.
- **Open:**
  - **Production, Oct 29 (Joel):**
    - backup `~/knuckleball-backups/2026-10-29-1618` (row counts equal to the live database);
    - `db push` of `20261030000000_f1a_facilities` (dry run listed only it);
    - **every-login matrix on production:** 55 logins, every table and visibility function identical before and after.
      The only field that moved was `pitcher_workload` for 8 logins, because two sessions left the 7- and 30-day
      windows between the runs (none saved in between). Recomputed with "now" pinned to the "before" run, all 55 match
      exactly.
    - policies 32;
    - `schema.sql` regenerated.
    - Left: merge (v321) on Joel's "ship it".
  - **Joel's production apply order:**
    1. backup (BACKUPS.md);
    2. `supabase db push --project-ref fkgccjhuimkkbupbanxp` (this one migration; dry-run first);
    3. no Edge Function to deploy;
    4. run `supabase/tests/f1a_rls_matrix.sql` on production; Claude compares it with the production "before" captured
       Oct 29 (kept off the public repo because it lists login ids; totals in `plans/f1a-rls-matrix.md`): all 55
       logins identical;
    5. policy count 32;
    6. regenerate `supabase/schema/schema.sql`;
    7. merge (v321).
  - The first real facility needs a `facility_invites` row written by Joel.
  - The staging load-test data stays for F1-B / F1-C. Remove it with `f1a_loadtest_cleanup.sql` (set `dry_run` false).
  - Watch `pitcher_workload` as facility histories grow (see the load-test file).

## 2026-10-29 · Phone bar: History + Trends → Analysis · **production** (PR #48, merged Oct 29; v320 live)
- **Asked by:** Joel ("history and trends should be combined into one button that says Analysis... the icon you
  currently have for history... have analysis take you to the history section"). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `dock-analysis`. **Cache:** v320. No database change.
- **Built:** the phone bottom bar (`dockKeys`) is Home · Charts · Analysis · Roster · Profile for coaches and Home ·
  Charts · Analysis · Profile for pitchers. Analysis uses History's clock icon, opens History, and stays lit on
  History and Trends. Trends is still in the page's tabs and the Home tile.
- **Checks:** staging test browser at 390 px as the Staging Knights coach: the bar shows the five buttons; Analysis
  opens History and is lit there and on Trends.
- **Live:** v320 confirmed on knuckleballonline.com.

## 2026-10-29 · History game cards show innings pitched · **production** (PR #47, merged Oct 29)
- **Asked by:** Joel ("lets switch it to innings pitched", written like the report's IP column). Operator
  `Nathan <joelhauserman@gmail.com>`. Branch `history-ip`. **Cache:** v319. No database change.
- **Why:** the card's "Innings" was the highest inning he threw a pitch in, so a reliever who got 2 outs in the 5th
  showed "5".
- **Built:**
  - The game card's first number is **IP**: `outs_recorded` from the stats row's game summary (what the report's IP
    uses: the outs saved with the game, or for the 14 older games without them, outs worked out from the pitches),
    written as innings.outs (8 outs = 2.2; `gameIpText`).
  - With no stats row: the session's own saved outs (`game_outs_recorded`, now in `SESSION_COLS`; a queued game uses
    its outbox item's `gameOutsRecorded`); none at all shows "–".
  - Stats v2's `innings` stays in the row, unused by the card.
- **Checks:**
  - `scripts/sc1b-compare.js` (now comparing IP from the row against the saved outs): production 129 sessions, 1,729
    checks, 0 differences; staging 86 sessions, 819 checks, 0 differences (4 known, unchanged). A planted wrong out
    count was caught.
  - Staging, test browser as the Staging Knights coach: 12 game cards show IP equal to their outs (0.0 to 7.0); a
    queued game (4 outs) shows 1.1; a game with no row and no outs shows "–".
- **Live:** v319 confirmed on knuckleballonline.com.

## 2026-10-29 · SEO / privacy hygiene (canonical, noindex, robots.txt, sitemap) · **production** (PR #46, merged Oct 29)
- **Asked by:** Joel (the pasted packet). Operator `Nathan <joelhauserman@gmail.com>`. Branch `seo-canonical`.
  **Cache:** v318. No database change.
- **Built:**
  - `<link rel="canonical">` (bare path, no query) on signin, help, privacy and terms. `index.html` already had
    `https://knuckleballonline.com/`.
  - `<meta name="robots" content="noindex, nofollow">` on the 13 app and private pages.
  - `robots.txt`: allows everything and gives the sitemap. No `Disallow` (Joel, Oct 29): crawlers must be able to
    fetch the 13 pages to read their `noindex`.
  - `sitemap.xml`: home, help, privacy and terms. `signin.html` stays `noindex` and is left out (Joel, Oct 29); it
    keeps its self-referencing canonical.
  - Head tags only. `privacy.html` / `terms.html` text is unchanged.
- **Checks:**
  - **`report.html`'s inline script:** its SHA-256 is still `1d1xsDiJ…` and matches its CSP, before and after (the
    robots tag sits after the CSP meta).
  - **Frozen report files** (the `reports` bucket) are already served by Supabase Storage with
    `X-Robots-Tag: none`, `Content-Type: text/plain`, `CSP: default-src 'none'; sandbox` and
    `Cache-Control: private, no-cache` (checked on one staging and one production file, headers only). Storage has
    no per-object custom headers (upload sets only content type and cache control), so there's nothing to change.
  - **`www.knuckleballonline.com`:** a CNAME to `nathanjoel22.github.io`. It answers **301** to the apex, keeping
    the path and query, for http and https.
  - **Found:** `http://knuckleballonline.com/` answers **200** over plain http, with no redirect to https. GitHub
    Pages' "Enforce HTTPS" (repo Settings → Pages) would fix it. Not changed.
- **Deviations (Joel, Oct 29):** robots.txt has no `Disallow` lines, so crawlers can read the `noindex` tags.
  `signin.html` stays `noindex` and is not in the sitemap.
- **Done after merge (Joel, Oct 29):** "Enforce HTTPS" on (http now 301s to https); Google Search Console set up,
  `sitemap.xml` submitted and the home page's indexing requested; imported into Bing Webmaster Tools.
- **Open:** Search Console's Sitemaps should turn to Success (4 pages); check `site:knuckleballonline.com` in a week
  or two.

## 2026-10-28 · SC1-B (switch the reads to session_stats) · **production**
- **Asked by:** Joel ("lets do C", then: the stats-cell plot, keep History on the device, today's innings via v2, the
  v2 migration). Operator `Nathan <joelhauserman@gmail.com>`. Branch `sc1b-reads`. **Cache:** v317.
- **Built:**
  - **Migration `20261029000000_sc1b_stats_v2`, on staging:**
    - stats v2: a game's card `innings`, and per-type `side_strikes` / `delivery_strikes`;
    - `pitcher_workload` sums the rows;
    - all 86 rows recomputed, 0 failures, policies 30.
  - **The tracker reads the rows:**
    - History cards, type tables and old-session plots (from cells);
    - Trends;
    - the reports' pen history and game-trend velocity.
  - **Pitch rows:** only the newest 20 sessions of the signed-in pitcher and of pitchers opened (tapped) on this
    device, plus per session when a report needs them.
  - **Device copy:** History is kept in IndexedDB (200-session ceiling, least recently opened pitcher first) so
    History and Trends open offline. Sign-out clears it.
- **Checks (staging):** details in `plans/sc1b-scope.md` "As built".
  - **Network log:** no pitch rows before a tap; exactly 20 sessions' pitches after tapping a 33-session pitcher.
  - **`scripts/sc1b-compare.js`:** 793 checks, 0 differences. The 4 known differences are Joel's decisions 3 / 4.
    All 4 planted errors were caught.
  - **Offline reload:** History and Trends came from the device, with no requests.
  - **Reports:** payloads identical from rows and from pitches (old pen, old game, recent pen).
  - **Roster counts:** identical overall, and as each of 5 coaches.
- **Deviations:**
  - **Device copy:** IndexedDB, not localStorage (room for the outbox).
  - **"Relative Acc%" column:** kept as hits minus RA. Only pre-U7 accuracy-mode pens lose it (3 on staging, 0 on
    production).
  - **Pen and game type tables:** now listed in the pitcher's pitch order, not first-thrown.
  - **Velocity strip:** a roster pitcher who was only auto-selected no longer rebuilds the strip's velocity history
    from the server. It still has the device's own history.
- **Open:**
  - **Production, steps 1-4 done Oct 28 (Joel: "run the backup and apply v2 to production"):**
    1. **Backup:** `~/knuckleball-backups/2026-10-28-1448-*`, matching live (130 sessions, 2,557 pitches, 115 stats
       rows).
    2. **`db push`:** applied `20261029000000_sc1b_stats_v2`. 115 rows now at version 2, 0 failures, policies 30.
    3. **Checks:**
       - roster counts identical for all 42 pitchers;
       - `sc1b_workload_rls.sql`: 0 differences as each of the 9 coaches;
       - `scripts/sc1b-compare.js`: 1,496 checks, 0 differences, 0 known;
       - `scripts/sc1-compare.js`: 4,312 checks, 0 differences.
    4. **`schema.sql`:** regenerated (the v2 function edits only).
  - **Shipped:** merged Oct 28 (Joel: "ship it"), PR #45, merge `79b30dc`. v317 confirmed live on knuckleballonline.com.
  - **Still open:** Joel's phone check on production: History and Trends, then an offline start after tapping a
    pitcher.
  - **Phone check:** Joel on a phone: History and Trends, and an offline start after opening a pitcher.

## 2026-10-28 · SC1-A (session stats at save) · **production**
- **Shipped by:** Joel ("apply it"). Operator `Nathan <joelhauserman@gmail.com>`. Branch `sc1-session-stats` (PR #44).
  **Cache:** unchanged at v316. There was no site deploy; the migration is the only production change.
- **Order:**
  1. Backup `~/knuckleball-backups/2026-10-28-1355-{schema,data}.sql`. Its rows match live: 130 sessions,
     2,557 pitches, 68 game_events, 57 profiles.
  2. The dry run listed only `20261028000000_sc1_session_stats.sql`.
  3. `supabase db push --project-ref fkgccjhuimkkbupbanxp` applied it.
- **Checks (production):**
  - **Backfill:** 115 rows for 115 saved, live sessions (47 games, none provisional); 0 failures.
  - **Policies:** 29 → 30. The new one is "Session stats: read where the session's pitches are read".
  - **Counts unchanged:** 130 sessions, 2,557 pitches.
  - **Comparison:** `scripts/sc1-compare.js` on all 115 sessions: 4,312 checks, **0 differences**, 0 explained (no
    interference games on production).
  - **`supabase/schema/schema.sql`** regenerated: 295 lines added, none removed (only SC1's objects). Before the
    push it matched the backup's schema dump exactly.
- **Open:**
  - **SC1-B:** switch History / Trends / the roster count to read `session_stats`; scope in `plans/sc1b-scope.md`.
    It needs Joel's choice first: option A, B or C (C recommended).
  - **Velocity on a fresh app save:** not yet checked. It is covered on the backfilled sessions (staging and production).

## 2026-10-28 · SC1 (server half: session stats at save) · **staging**
- **Asked by:** Joel. He asked for the SC1 preconditions report (`plans/sc1-preconditions.md`, from the Oct 1
  `scale-track.md` in GitHub's history; it isn't on main). Then his answers: save anyway, drop the old relative
  accuracy, `compute_game_summary`'s rules, History keeps loading pitches, no leaderboard, "the smaller version for
  now". Operator `Nathan <joelhauserman@gmail.com>`. Branch `sc1-session-stats`. **Cache:** unchanged (no app change).
- **Built:** migration `20261028000000_sc1_session_stats`, **on staging only**:
  - **Tables:** `session_stats` and `session_stats_failures`.
  - **Functions:** `finalize_session_stats` / `sc1_try_finalize`, plus the AFTER trigger `sessions_sc1_stats` on
    `sessions`. It fires on the seal, on R3's `exit_*` / `final_at`, and on a tombstone.
  - **Read policy** like `pitches`; no client writes.
  - **Backfill:** `sync_session` itself is unchanged. Rollback: `supabase/rollback/20261028000000_sc1_session_stats_down.sql`.
- **Checks (staging):**
  - **Backfill:** 83 rows for 83 saved sessions; 0 failures.
  - **Policies:** 29 → 30, and the diff is exactly the new rule.
  - **Counts unchanged:** 85 sessions, 495 pitches.
  - **Comparison:** `scripts/sc1-compare.js` (rows from `supabase/tests/sc1_compare_rows.sql`) ran the app's own
    functions, lifted unchanged from the tracker, against every row. 1,795 checks, **0 differences**, 1 explained:
    a test game with 2 interference pitches, where the strike % follows the summary's rule (Joel's decision 4).
    Three planted errors were all caught.
  - **`supabase/tests/sc1_session_stats.sql`** (rolled back):
    - save → row in the same call;
    - insert / update / delete / function calls / failure log all refused for a user;
    - head coach sees the row; another pitcher doesn't;
    - game row: K 1, one WP for two runners, provisional;
    - `delete_session` → row gone, tombstone kept;
    - the server closing the line → runs 1, not provisional;
    - stats function broken → the pen still saves and seals with its pitch, no row, the error logged.
  - Staging was identical after the test.
- **Deviations:** the hook is a trigger, not a call inside `sync_session` (same transaction, and the saving function
  stays untouched). Nothing reads the table yet (Joel: the smaller version). Acceptance 3 / 7 / 8 (screens, offline,
  cache) don't apply. Old-style relative accuracy isn't stored.
- **Open:**
  - ~~A real save from the app on staging~~ Done Oct 28 on Joel's phone (hotspot): two online pens (7 and 10 pitches, saved 0-1 s after End session) and one offline pen (7 pitches; ended 17:51:08, synced 17:51:45 on reconnect, 37 s later). Each row was written in the same transaction as its pitches (created_at = sealed_at = computed_at), 0 failures logged, and `sc1-compare.js` showed 0 differences (82 checks). No velocity was typed on these pens; velocity is covered by the backfill comparison only.
  - ~~Production is Joel's~~ Done Oct 28: see the entry above.

## 2026-10-27 · no packet (Trends: line charts moved to the bottom) · **production**
- **Asked by:** Joel ("move peak velocity by pitch time under trends onto the bottom of that page and move strike percentage graph below that"); operator `Nathan <joelhauserman@gmail.com>`. Branch `trends-order` -> `main`. **Cache:** v316. Frontend only.
- **Built:** Trends now reads: the summary table, Where every pitch landed, (Live Game) the LHB / RHB and windup / stretch splits, then Peak velocity by pitch type, then Strike % by pitch type last. Nothing else changed.
- **Checks:** All / Bullpen / Live Game at 390 and 1200: card order as above, no sideways scroll; the split rings still match an independent count (16 of 16).
- **Open:** none.

## 2026-10-26 · no packet (phone bar: History button; Charts opens the charting question) · **production**
- **Asked by:** Joel ("on phone, there needs to be a fifth category between charts and trends called history. history should obviously link to history and charts should lead to the new pen/live game question screen"); operator `Nathan <joelhauserman@gmail.com>`. Branch `dock-history` (stacked on `invite-skip-verified`) -> `main`. **Cache:** v315. Frontend only.
- **Built:** the phone bottom bar gets **History** (a clock-turning-back icon) between Charts and Trends: pitchers Home · Charts · History · Trends · Profile (5), coaches Home · Charts · History · Trends · Roster · Profile (6 -- Roster kept). **Charts** now opens "What will we be charting today?" (Bullpen / Live Game), or Resume when a session is in progress -- the same as the New Session tab; a coach on an archived team (no New Session) goes to History. History opens History.
- **Checks:** 375 and 390, coach and pitcher: no clipped label; every button opens its screen, lights itself and moves the highlight to its slot; Charts shows the charting question. Close-ups of both bars.
- **Open:** none.

## 2026-10-26 · no packet (invite links: no verify email for an already-verified account) · **production**
- **Asked by:** Joel ("yes fix both pages"), after a needless "verify your email" to nate.j.pugh+coachnate (production, read-only look: sent 21:36 UTC by that login itself; it was already verified -- it made reports Oct 22-23, which the server allows only for a verified coach; Joel had re-opened an old September coach invite link). Operator `Nathan <joelhauserman@gmail.com>`. Branch `invite-skip-verified` -> `main`. **Cache:** v314. Frontend only (`join.html`, `join-coach.html`, `sw.js`).
- **Built:** both invite pages used to send the verification email to whoever ended up signed in, every time. They now ask `my_verification_status()` first and skip the email when the account is already verified. New sign-ups are unchanged; if the status check returns an error the email still goes (old behavior).
- **Checks:** the changed block run in Node with a stubbed sign-in: verified -> 0 emails, unverified -> 1, status error -> 1, network throw -> 0 (as before; Resend in the app recovers), for both pages.
- **Open:** none. (Auth-flow change approved by Joel in this request.)

## 2026-10-26 · no packet (Trends, Live Game: by batter side and by windup / stretch) · **production**
- **Asked by:** Joel ("in the live game section, let's add the same charts, with the same concentrated ring but break it down vs left handed batter and right handed batter and then all pitches from the windup vs from the stretch"); operator `Nathan <joelhauserman@gmail.com>`. Branch `trends-game-splits` -> `main`. **Cache:** v313. Frontend only.
- **Built:** with Trends set to **Live Game**, two more cards after "Where every pitch landed": **vs left- and right-handed batters** (each pitch type: vs LHB | vs RHB side by side) and, baseball only (softball has no delivery), **From the windup and the stretch** (Windup | Stretch, stored `delivery` 'windup' / 'set'). Each small chart: pitch count, strike % (by the call), every pitch in the pitcher's view, and its own gold ring on its busiest 2x2 block. Pitches with no side / delivery recorded sit out that split and the card says how many.
- **Checks:** sample games: 16 split charts, every ring on the block an independent count picks; 390 / 1180, no sideways scroll; All / Bullpen views unchanged.
- **Open:** none.

## 2026-10-26 · no packet (Trends: gold ring on the busiest cells) · **production**
- **Asked by:** Joel ("draw a yellow circle, using the branded yellow ... around the four cells in the 5x5 that have the highest concentration of pitches ... redrawn after every outing ... it should say yellow circle around highest concentration of pitches"; "that should be for every device"); operator `Nathan <joelhauserman@gmail.com>`. Branch `trends-hot-ring` -> `main`. **Cache:** v312. Frontend only.
- **Built:** each per-type plot in Trends ("Where every pitch landed") gets a ring in the brand gold (#FFB81C, with a thin dark edge so it reads around gold 4-seam dots) around the 2x2 block of cells holding the most pitches of that type; a tie goes to the block nearest the middle of the strike zone. Worked out on every render, so it moves as sessions are saved. Every width. The caption reads "Pitcher's view · yellow circle around the highest concentration of pitches." (kept "Pitcher's view": Amendment 16 captions every after-the-fact grid as such).
- **Checks:** 9 sample sessions: each of the 4 rings sits on the block an independent count picks (21 / 18 / 20 / 11 pitches); 390 and 1180 screenshots, ring whole at the grid's edge.
- **Open:** none.

## 2026-10-26 · no packet (Home boxes fill the space on iPad / laptop) · **production**
- **Asked by:** Joel ("i need these four boxes to take up the bulk of this space, like how the previous five boxes did it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `home-tiles-fill` -> `main`. **Cache:** v311. Frontend only (`bullpen-tracker.html`, `sw.js`).
- **Built:** on iPad and laptop (>500px) the four Home boxes drop v310's 560px cap and fill the whole area beside the roster, two by two, each the 5:3 shape the old Charting / History tiles had. Phones keep the squares.
- **Checks:** box sizes 173x173 (390 phone), 386x232 (iPad portrait 820), 403x242 (1180), 480x288 (1366); screenshot at 1180.
- **Open:** none.

## 2026-10-26 · no packet (Trends tab) · **production**
- **Asked by:** Joel ("add a section next New Session and History called Trends ... strike percentage of each individual pitch type, peak velocity of each pitch type every time you log a session ... show each pitch type and where every pitch lands ... from the perspective of the pitcher. No need to create a report"); operator `Nathan <joelhauserman@gmail.com>`. Branch `trends-tab` -> `main` (admin merge). **Cache:** v310. Frontend only (`bullpen-tracker.html`, `sw.js`, `vendor/icons/trends.svg`).
- **Built:** a **Trends** tab after History (pitchers and coaches; `renderTrendsView`). For the selected pitcher, every saved session History has (including ones still waiting to sync, so it updates the moment a session is saved, offline too), with an All / Bullpen / Live Game filter: a per-type table (pitches, strike %, top velo); **Strike % by pitch type** and **Peak velocity by pitch type**, line charts with one point per session in the pitch-type colors; **Where every pitch landed**, one 5x5 plot per pitch type, pitcher's view, both batter sides mixed (`renderHistoryPlot` with options). Strikes count as History's cards do: a bullpen by where it landed, a game by the call. Velocity skips the old default 65 readings. A type that's left the mix gets an unused palette color. No report, no network, no schema change.
- **Also:** on phones (<=500px) the New Session tab reads **New**, so six tabs (with Leaderboard) fit at 375px.
- **Home and the bottom bar (Joel, same day, before shipping):** Home is now four equal squares, two by two on every width (no wider than 560px): **Charting, History, Trends, Profile**. Armcare and Mental Game are off Home but kept as concepts (icons, CSS and the "Coming soon" tile pattern stay for later). Trends' icon is Joel's rising line chart, redrawn as our own vector (`vendor/icons/trends.svg`, precached) rather than copied from his Downloads (CLAUDE.md: no inputs from elsewhere on the Mac). The phone bottom bar now has **Home · Charts · Trends · Roster · Profile** for coaches and, new, **Home · Charts · Trends · Profile** for pitchers (`dockKeys()`; the drag/snap works for any number of buttons).
- **Checks:** Home at 390 (coach, pitcher) and 1180: four 173 px / 272 px squares, Trends tile opens Trends; bar: coach 5 buttons, pitcher 4, tapping Trends / Profile lights the right button and moves the highlight to the right slot. Trends: headless at 390 / 1180 with 9 sample sessions (322 pitches): every pitch drawn once (322 dots), both charts, 4 plots, no sideways scroll; tab bar at 375 / 390 for coach and pitcher with Leaderboard: no clipped tab; empty state; no console errors.
- **Deviation:** a coach sees every session of the pitcher that History shows him (R4: other teams' too); Trends isn't per team. Leaderboards and reports are unchanged.
- **Open:** Joel to look at it on a real account (Home squares, the pitcher's new bottom bar, Trends).

## 2026-10-24 · no packet (sign-in page: New pitcher link under New coach) · **production**
- **Asked by:** Joel ("on the sign in/signup page, move the new pitcher link directly under the new coach link"); operator `Nathan <joelhauserman@gmail.com>`. Branch `signup-links-stack` -> `main` (admin merge). **Cache:** v309. Frontend only (`login.html`, `css/components.css`).
- **Built:** login.html's foot row keeps "<- Back" on the left; "New coach? Create an account" and "New pitcher? Create an account" now sit stacked on the right, pitcher directly under coach (they were side by side). With a role in the link only that role's link shows, as before.
- **Checks:** screenshots at 390 and 1180 with no role and with role=pitcher; no extra scroll.
- **Open:** none.

## 2026-10-23 · no packet (sign-in pages don't scroll on iPad: no keyboard on open) · **production**
- **Asked by:** Joel ("when the knuckleball login screen is in landscape mode on an ipad, it can be scrolled up and down. i want it to lock into place"); operator `Nathan <joelhauserman@gmail.com>`. Branch `no-touch-autofocus` -> `main` (admin merge). **Cache:** v308. Frontend only.
- **Cause (measured in the iPad Air 11" Simulator, real app, local probe build):** with no keyboard login.html fits exactly (scrollHeight 820 = screen 820). Its email box had `autofocus`, so the keyboard came up on open, the visible area shrank to 751 and iOS let the page scroll (scrollY 27).
- **Built:** `autofocus` replaced on the 8 pages that had it (login, reset-password, coach / pitcher / parent sign-up, join, join-coach, accept-invite): the first box takes focus only on a mouse or trackpad device (`(hover:hover) and (pointer:fine)`), so phones and iPads open with no keyboard and the page sits still until a box is tapped. With the keyboard up the page can still scroll (iOS needs it to reach the boxes behind the keyboard).
- **Checks:** iPad Simulator after a clean reinstall: nothing focused, no keyboard, visible 820 = page 820, scrollY 0 (screenshot). Headless: mouse -> login / reset / sign-ups focus their first box; touch at 1180x820 -> nothing focused. Real app put back on the iPad Simulator.
- **Open:** none.

## 2026-10-23 · no packet (install banner off) · **production**
- **Asked by:** Joel ("the put knuckleball on your home screen notice needs to be taken away. I don't like or want it there"); operator `Nathan <joelhauserman@gmail.com>`. Branch `no-install-banner` -> `main` (admin merge). **Cache:** v307. Frontend only.
- **Built:** `KB_INSTALL_BANNER = false` in the tracker: the Home banner (iOS "Share -> Add to Home Screen", Android Install) never shows, on any device. Chrome's own `beforeinstallprompt` is now always held back, so Android Chrome shows no install prompt of its own in its place. Help page's install step: Android now says Chrome menu (⋮) -> **Add to Home screen** (the banner it mentioned is gone). CLAUDE.md updated.
- **Checks:** pretend signed-in pitcher on Home at 390 px: flag false, `renderInstallBanner()` empty, no install text; r1 suite 47/47.
- **Open:** none. Turning it back on = `KB_INSTALL_BANNER = true` (and the handler's old early return).

## 2026-10-23 · no packet (app opening: logo card after the film; iPad wide film) · **production**
- **Asked by:** Joel ("run the video at the beginning ... then quick fade to black and put the knuckleball logo. both spot and branded knuckleball word, front and center, hold for 1.5 seconds and then go into the app"; "it should work the same way for the ipad ... putting the opening video in landscape will cause most people to switch automatically"). Shipped by Joel ("yes"); operator `Nathan <joelhauserman@gmail.com>`. Branch `app-splash-logo` -> `main` (admin merge). **Cache:** v306. Frontend only (`index.html`, `sw.js`).
- **Built:** after the film (~3.5 s from playing; 4.5 s if it never starts) a 0.4 s fade to black, The spot (white cells, gold pocket) above the KNUCKLEBALL wordmark (Black Ops One, white) fades in centered, holds 1.5 s, then the 0.35 s fade to `signin.html` (~6.3 s in all). The logo is in the page from the start (hidden) so the font is loaded before it shows. iPad (short side 600+ points) always gets the wide 1080p film: upright it plays letterboxed on black (`contain`), sideways it fills the screen; turning mid-film switches; the logo card is larger there.
- **Deviation:** the app can't be made to open in landscape while still allowing portrait (iOS opens an iPad app as it's held; a lock would mean giving up portrait and split view), so the wide film does the nudging. Info.plist already allows all four iPad orientations.
- **Checks:** pretend-app headless Chrome at 390x844, iPad 820x1180 and 1180x820: film -> black at 3.7 s -> logo at 4.15 s -> `signin.html`; film blocked: logo at ~5 s, then on; a browser without `window.Capacitor` shows the landing unchanged. Screenshots: iPhone logo card, iPad upright letterboxed film, iPad sideways full film and logo card.
- **Open:** Joel watches it in the iPhone / iPad Simulators once live; the enlarged iPad logo wasn't re-screenshotted.

## 2026-10-23 · no packet (iPhone app opening film; one screen, no phantom scroll) · **production**
- **Asked by:** Joel ("the initial screen should be the video ... then the login page"; "if there is not content below ... there shouldn't be the need or ability to scroll"). Answers: a few seconds of film, every signed-out open, then "Which sport?"; the scroll fix everywhere. Shipped by Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `app-splash-scroll` -> `main` (admin merge). **Cache:** v305. Frontend only.
- **Built:** `index.html` -- inside the iOS store app (`Capacitor.getPlatform() === 'ios'`) and signed out, only `#kb-splash` shows: the film full screen (4x5 when upright, 1080p on its side; its poster behind it), ~3.5 s from when it starts playing (4.5 s if it never starts, e.g. no signal: the film isn't cached), a 0.35 s fade, then `signin.html`. Signed in, the existing forward still goes straight to the app. A browser is unchanged (no `window.Capacitor`). The hidden landing page's film script stops at once and its film is emptied. `css/standalone.css` -- `--kb-screen` = the visible screen (dvh, vh fallback) minus the top safe-area inset; the full-height rules (`body.signin`, `body.landing` + border-box, the tracker's body / #app / boot screen, privacy / terms `.page`) use it, so a page with nothing below no longer scrolls by the status bar's height (59 px) in the apps, and "Which sport?" no longer by its padding (32 px) anywhere.
- **Checks:** extra scroll at 393 px, browser / app inset (simulated 59 px), before -> after: signin 32/91 -> 0/0; login, reset-password 0/59 -> 0/0; coach sign-up 0/59 -> 0/20 (its form really is 20 px taller than an iPhone 16's screen); long pages unchanged. Pretend-app (headless): film plays, sign-in at ~4.2 s; film blocked: sign-in at ~5 s; signed in: straight on. iPhone 16 Simulator (test build against this branch): breadcrumbs page -> playing -> go 3.6 s later -> signin.html, which fits one screen. Suites r1, mark, noread, lgr3, p2app pass; landing unchanged in a browser at 390 / 1180.
- **Open:** Joel watches it in the Simulator / on a phone once live; Android isn't included (iOS only, as asked).

## 2026-10-23 · no packet (The spot in the app's sidebar header) · **production**
- **Shipped by:** Joel ("add the spot to the app's sidebar header too", "Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `sidebar-spot` from `main`. **Cache:** v304. Frontend only.
- **Built:** the sidebar's brand block (and the no-team screen's) shows The spot before KNUCKLEBALL (`KB_MARK_SVG`: white cells, the pocket in the sport's accent), as on the landing, sign-in and help pages. In the laptop sidebar (over 860px, 207px inside) the mark is 20px and the wordmark 22px so the lockup fits (26 + 24px would overflow by 17px).
- **Checks:** fits at 390 / 820 / 900 / 1180 / 1440; baseball gold and softball pink pockets; r1, mark, noread, p2app (solo) pass.

## 2026-10-23 · P2-06 getting started + help page · **production**
- **Shipped by:** Joel ("support address has been created. ship it"); operator `Nathan <joelhauserman@gmail.com>`. **Packet:** `plans/p2-06-help-page.md`; preconditions `plans/p2-06-preconditions.md`; copy as approved by Joel (Oct 23) `plans/p2-06-copy.md`. Branch `p2-06-help` -> `main` (admin merge). **Cache:** v303. Frontend only. support@ created in Cloudflare Email Routing by Joel.
- **Built:** `help.html` -- the lockup band, Big Shoulders headings, 65-character measure, the sport's theme (`?sport=` or the device's last sport); Coach / Pitcher / Parent tray (remembered as `kb:helpTrack`; `#coach` / `#pitcher` / `#parent` and step anchors -- `#start #invite #bullpen #game #reports #notes`, `#pitcher-*`, `#parent-*`, `#offline #fix #install #password #data #softball #support` -- pick their track); "Everyone" always shows; the support address as selectable text with a Copy button (clipboard, then the old copy command). Help links: landing footer, sign-in page footer, the app's account menu ("Help & getting started"), privacy / terms footers (link only). `sw.js` precaches `/help.html`. The store-app link handler on 14 pages treats help.html like privacy / terms (opens in the browser sheet). SETUP.md: the support@ Email Routing steps.
- **Deviations (approved):** the copy corrected against the app (13 mismatches, listed in the preconditions); a pitcher can't leave a team -- the page says a coach removes you (copy only, Joel). OPERATIONS.md doesn't exist (P1-11), so the support line is in SETUP.md only. Lighthouse not run (would need a download); the same checks by hand instead.
- **Checks (local):** tray shows one track (+ Everyone), deep links land on the right track and step (#invite coach, #pitcher-join pitcher, #parent parent, #support keeps the current track); Copy puts the address on the clipboard (with clipboard permission) and the address is select-all; offline after the app has loaded once (precached, opens with no network); account menu link; contrast in both sports (lowest 5.7 baseball / 4.9 softball, AA 4.5), headings in order, every control named, `lang`, `main`; no horizontal scroll at 390; screenshots 390 (baseball) and 820 (softball).
- **Joel's checks (Oct 23):** a test email to support@knuckleballonline.com arrived (acceptance 5); the Copy button worked on his phone (acceptance 4).
- **Open:** a cold read-through by someone who isn't Joel, both sports (acceptance 1).

## 2026-10-22 · no packet (The spot as the app icon; install banner on) · **production**
- **Shipped by:** Joel ("Ship it now", "Turn it on"); operator `Nathan <joelhauserman@gmail.com>`. Branch `app-icon-spot` from `main`. **Cache:** v302. Frontend only.
- **Found:** the tab icon (favicon), home-screen icons and splash screens were still the Oct 15 "KB" placeholder -- Jordan's logo decision (The spot = app icon, favicon, splash, nav) never reached `assets/app-icon.svg`.
- **Built:** `assets/app-icon.svg` = The spot (white cells, gold pocket, on brand green, ~70% of the square so the 32px tab icon reads); `node scripts/splash.js` redrew `icons/` (5) and `splash/` (40, the mark above the wordmark); the maskable icon stays inside Android's safe circle (drawn at 80%). The install banner is on (`KB_INSTALL_BANNER = true`), held off until now because iOS keeps the icon someone installed with. CLAUDE.md updated.
- **Checks:** the 32px favicon enlarged and looked at; the 192 and maskable icons; a splash; the banner on Home at 390 ("Install Knuckleball ... Install / Not now").
- **Note:** browsers cache tab icons hard -- an old tab may keep "KB" until a hard refresh; installed apps keep their old icon until reinstalled.

## 2026-10-22 · no packet (Cairn duplicates removed) · **production data**
- **By:** Joel ("Yes, delete both" / "Delete that team too"); operator `Nathan <joelhauserman@gmail.com>`.
- **Found:** login `560aa063…` (a coach who signed up Sept 30) never signed in after signup; the regular coach signup had made him head of his own empty "Cairn University Baseball" instead of joining Josh Knight's (the real team `7e1648c1…`: 19 pitchers, 3 coaches, 87 sessions). A third empty Cairn team (`dabfa9e9…`, Sept 11, head "Coach Knight") existed too.
- **Done:** the rows saved first to `~/knuckleball-backups/2026-10-22-cairn-strays-before-delete.json`; both empty teams deleted through `delete_team` as their own heads (no pitchers, no sessions; 9 old invites cascaded); the unused login's profile and auth user deleted. After: one Cairn team, unchanged (19 / 3 / 87).
- **Open:** Josh sends that coach his **coach invite link** (Profile -> Invite links -> Coach link) and he signs up fresh, landing on the real team as an assistant. The "Coach Knight" login still exists, now with no team (it sees "You don't have a team yet").

## 2026-10-22 · no packet (the rest of the emails branded) · **production**
- **Shipped by:** Joel ("brand the rest of the emails too", then "Ship them now" / "I'll let you apply them"); operator `Nathan <joelhauserman@gmail.com>`. Branch `branded-emails-2` from `main`. No site or cache change (the header images went out with v299).
- **Built:** `brandedEmail()` now carries every Knuckleball email: the report link (the session's sport; a game says "Game report"), the removal notice (the team's sport), the email-change confirmation and the two account-deletion emails (the account's sport, read before a purge). Supabase Auth's own emails -- password reset, coach invite, sign-up confirmation -- get the same layout as templates (`supabase/templates/auth-*.html`, built by `supabase/templates/build.ts`), each choosing softball or baseball from the person's signup metadata (`intended_sport`; none -> baseball), with branded subjects.
- **Deployed:** `send-session-report`, `send-removal-notice`, `request-email-change`, `delete-account` to staging, then production (from `main`). Auth templates: production only -- staging refuses custom templates (Supabase allows them only with a custom email sender; staging uses the built-in one).
- **Checks:** `deno check` on all four; previews of the report (softball game), removal (baseball), deletion (softball), reset (softball) and invite (baseball) emails at 390.

## 2026-10-22 · P2-01 + P2-02 solo pitchers · **production**
- **Shipped by:** Joel ("ship P2"); operator `Nathan <joelhauserman@gmail.com>`. Branch `p2-solo-pitchers` -> `main` (admin merge). **Cache:** v301. Packet `plans/p2-solo-pitchers.md`, decisions `plans/p2-preconditions.md`.
- **Checked first:** production's `sync_session` = R3 Stage B's (md5 `653b3955...`); `team_id` NOT NULL; 29 policies; the branch's committed config points at production; nothing on `main` the branch lacked.
- **Backup first:** `~/knuckleball-backups/2026-10-22-1548-{schema,data}.sql` (29 policies; 125 sessions, 2,497 pitches, 68 events, 56 profiles).
- **Database:** `p2_rls_matrix.sql` BEFORE on production (rolled back) = staging's BEFORE. Dry run listed only `20261026000000_p2_01_team_optional`; applied. After: `team_id` nullable, `profiles.level`, 29 policies, counts unchanged; `sync_session`, `is_pitcher_report_eligible`, `sessions_g3_team_check` identical to staging's (md5 `5de5c177...`, `561354b7...`, `61b368d4...`). AFTER matrix differs from BEFORE only in the three expected places (an independent pen saves; it's read with its real 4 pitches; the pitcher on no team is report-eligible). `p2_stage1.sql` on production: all as on staging. No test rows left. `supabase/schema/schema.sql` regenerated.
- **Site, then function:** v301 live; `send-session-report` deployed to production after the site (its no-team refusal text).
- **Joel's staging pass:** independent signup, player and guardian verification, joining a team -- worked; the solo pitcher's report and an Independent game into extra innings not tried by hand (covered by the automated checks).
- **Open:** the 13 team-less pitchers on production now reach the app as Independent instead of the "No team yet" wall.

## 2026-10-22 · no packet (staging email links opened stale pre-rebrand pages) · **staging settings**
- **Found:** Joel's staging guardian-approval and verify emails (new branded emails) opened the old pre-D2 pages with the pre-Oct 17 wording. Staging's `VERIFY_REDIRECT_URL` (verify + guardian links) and `INVITE_REDIRECT_URL` still pointed at `http://localhost:8080/...` (set Sept 19 / Aug 26 -- matched by fingerprint); nothing serves there now, and the Mac's browser had an old service worker for that origin serving its cached copies. Production's links point at knuckleballonline.com (verify) and the GitHub Pages address (invites, which redirects to knuckleballonline.com) -- real parents get the current pages.
- **Changed (staging only):** `VERIFY_REDIRECT_URL`, `INVITE_REDIRECT_URL` and `REPORT_SITE_ORIGIN` -> `http://Users-MacBook-Neo.local:8000/...` (the Mac's Bonjour name: stable across Wi-Fi address changes). CLAUDE.md updated.
- **Verified (Joel, Oct 22):** the branded guardian email's approval page opened on `Users-MacBook-Neo.local:8000` in the current brand and the approval went through; the old `localhost:8080` copy cleared in Chrome. Staging email functions redeployed so none uses the old address (the 15:30 email predates the change).
- **Open (Joel):** clear `localhost:8080`'s site data in any other browser; add `http://Users-MacBook-Neo.local:8000/**` to staging's Auth Redirect URLs (Supabase's own invite emails); optionally point production's `INVITE_REDIRECT_URL` straight at `https://knuckleballonline.com/accept-invite.html`.

## 2026-10-22 · no packet (branded emails; The spot on the sign-in pages) · **production**
- **Shipped by:** Joel ("Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `branded-emails` from `main`. **Cache:** v299. Site first, then `send-verification-email` and `send-guardian-consent` to production.
- **Found:** Joel: the parent approval and the verify email used the old look. Both pages were already on the D2 brand (checked live, both sports); the emails were plain unbranded text, and the ten sign-in pages showed the wordmark without the mark the landing page and picker now carry.
- **Built:** `supabase/functions/_shared/email.ts` `brandedEmail()` -- tables and inline styles, the sport's colours (css/tokens.css values), a brand-dark header with the lockup image, an accent stripe, an uppercase title, one accent button with the link written out under it, a footnote and the Privacy / Terms footer. The lockups (`email/lockup-baseball.png`, `email/lockup-softball.png`, 1200x200 shown at 300x50, alt "KNUCKLEBALL") are drawn by `node scripts/email-art.js` with this Mac's Chrome and the self-hosted Black Ops One. The verify email (sport from the login's profile; a parent login: baseball) and the guardian approval email (the player's sport) use it, wording unchanged. `css/components.css`: "The spot" beside the wordmark in the shared sign-in header (white cells, pocket in the sport's accent) -- one rule for the ten pages.
- **Checks:** the four emails rendered (verify + guardian, baseball + softball, 390 and 800 wide); the guardian, verify and login pages with the mark in both sports; `deno check` both functions; staging deploy of both.
- **Open:** the other emails (report link, removal notice, account deletion, email change) and Supabase Auth's own templates (password reset, invites) still use the plain look -- they can move to `brandedEmail()` / a matching template next.

## 2026-10-22 · no packet (relative-accuracy painter jumped to the top) · **production**
- **Shipped by:** Joel ("Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `fix-zone-save-scroll` from `main`. **Cache:** v297. Frontend only.
- **Found:** in the setup window, Save cells (and opening / closing the painter) snapped the window to the top: it scrolls inside `.modal-panel`, and `renderKeepScroll` only kept the page's scroll. **Fix:** `renderKeepScroll` also keeps `.modal-panel`'s scroll; open / close use it too.
- **Checks:** headless in the setup window: before (main) open 278 -> 0, Save 658 -> 0; after open 278 -> 278, Save 658 -> 658. r1, lgr3, noread pass.
## 2026-10-22 · P2-01 + P2-02 Stage 2 (solo pitchers in the app) · **staging (local) + staging function**
- **Packet:** `plans/p2-solo-pitchers.md` Stage 2. Branch `p2-solo-pitchers`. **Cache:** v296 (local staging site). `send-session-report` deployed to staging.
- **Built:** no "No team yet" wall for pitchers (coaches still need a team); a team-less pitcher loads as Independent (online and from the cached snapshot); "Which team is this for?" on the start screen for pitchers on a team (default = last used on the device, fixed once charting starts; the saved session's `team_id` is its filing; a draft from before this version keeps filing to the current team); History for a pitcher with no team, unsynced rows carry their filing, "Independent" chip (pitcher and his coaches; deleted rows none), the other-team report panel explains an independent session; reports: the session's own filing (`reportTeamId` / `sameReportTeam` no longer fall back to the current team), team name "Independent"; the client report gate no longer needs a team; Profile: no uniform section with no team, a **Level** setting; the setup nag no longer asks a team-less pitcher for a uniform number; independent games' extra innings from `profiles.level` (no level: the sport default); pitcher signup asks "What level do you pitch at?" (per sport), says "no team needed. You can join a team later with a coach's link.", saves the level (or holds it until the first online load), and its confirm card says "log in to start charting". `send-session-report`: the fallback refusal no longer mentions a team.
- **Deviations:** the Leaders tab was already hidden for everyone (no change); level comes from signup/Profile instead of a per-game question (Joel); the bullpen report's workload caption still says "on this team" and `connect.ts` "(same team)" -- for an independent report those read slightly off (left; a copy fix later).
- **Checks:** headless `p2app`: solo 12/12 (no wall, Independent line, no filing question, teamId null in the queue and in the sync, History chip, Profile Level and no uniform, extra innings 8 at high school / 10 with no level, report "Independent", report gate), pitcher 9/9 (filing tray with his team + Independent, first default his team, Independent -> null, last-used default both ways, an old draft files to the team, one chip in History, sync null + team), coach 2/2 (no tray, files to his team). Earlier suites 241/241. Offline: a team-less pitcher's cold launch in airplane mode opens with no wall and saves a pen as Independent. Screenshots at 390 / 1180 and signup in both sports.
- **Open (needs real accounts / Joel):** acceptance 1 (fresh solo signup on staging -> pen -> report email), 2 (that pitcher joins a team), 5 (an independent game end to end), the phone pass; then production (backup, migration, RLS matrix, site, function).
- **Joel's staging pass (Oct 22):** independent signup, player email verification and parent (guardian) verification all worked; the only issues were branding (the plain emails, fixed and shipped in v299). A solo pitcher joining a team by invite link also worked. **Not tried yet:** his report with no team (View / Send) and an Independent Live Game into extra innings.

## 2026-10-22 · P2-01 + P2-02 Stage 1 (sessions may have no team) · **staging**
- **Packet:** `plans/p2-solo-pitchers.md`; preconditions + Joel's answers `plans/p2-preconditions.md`. Branch `p2-solo-pitchers`. Migration `20261026000000_p2_01_team_optional` on **staging only**. No app change yet (invisible to users).
- **Built:** `sessions.team_id` nullable; `sessions_g3_team_check` returns early for NULL (team rules unchanged); `sync_session` accepts a NULL team (only the pitcher's own profile can save one; a coach can't file Independent) and its relief-link check is NULL-safe (it failed open with a NULL team -- found in preconditions); `is_pitcher_report_eligible` drops the team clause (verified AND adult-or-guardian AND a parent-added player's consent); `profiles.level` (Joel: asked at signup, changeable in Profile; an independent game's extra innings) with a per-sport CHECK and a column grant. Policies unchanged (29).
- **Checks (staging, rolled back):** `p2_rls_matrix.sql` BEFORE vs AFTER: identical except `sync_session` now saves a NULL-team pen and a pitcher on no team is report-eligible; NULL-team pens readable only by the pitcher and his current non-archived coaches (R4), deletable / report-writable only by the pitcher, no notes; a solo pitcher's pen visible to no coach; anon nothing. `p2_stage1.sql`: coach filing Independent -> `not_entitled`; independent relief of a team game -> saved, link refused; team he isn't on / archived team still refused; leaderboard unchanged; `level` values per sport, pitchers only. Re-run unchanged: r3a, r3b, r4 matrix, h1 grace closed, p1_09, s4b, p1_10.
- **Open:** Stage 2 (the app, signup level, filing tray, Independent chip, reports); production later (backup, migration, matrix).

## 2026-10-22 · L1.1 landing page corrections · **production**
- **Shipped by:** Joel ("Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. **Packet:** `plans/l1.1-landing-fixes.md` (PR #13); preconditions + Joel's answers `plans/l1.1-preconditions.md`. Branch `l1.1-landing-fixes-build` → `main` (admin merge). **Cache:** v295. Frontend only (`index.html`).
- **Built:** pricing shows the Free card only, with "Paid plans for families, teams and facilities are coming." beside it (below it on phones); the Plus / Team / Facility cards and the "placeholders" footnote stay in the file, `hidden`; "Running a facility? Email nate@knuckleballonline.com" (mailto, selectable) under them; the arm-care section hidden; the FAQ "Who sees a pitcher's charts?" answer is Joel's approved wording (Oct 22: the packet's text plus "the coaches on their teams", "anyone you send a report link to", "licensed or sold"), each claim checked against `privacy.html` Version 2026-10-17; the root's router sends `?sport=` / `?role=` / `?choose=` to `signin.html` with the query (section anchors and a plain `/` unaffected).
- **Deviations:** spec 6 (outfield logo docs) was already done (PR #14, `plans/cf-logo-mown-fix.md`); the footnote hidden too (Joel).
- **Checks (local, 390 and 1440):** no "$—" / "Price not set" / "Choose …" / "Talk to us" / placeholder text; Free card and the coming line visible, the three paid cards in the DOM and hidden; the facility link is `mailto:` with the address as its text; arm care not visible; no horizontal scroll; no console errors. Router: `/?sport=softball`, `/?choose=1`, `/?role=coach&sport=baseball` -> `signin.html` with the same query; `/`, `/#pricing`, `/?sport=softball#pricing` stay; `#access_token=…` reaches `signin.html`; signed in, `/` -> the app and `/#pricing` stays.
- **Open:** Joel's phone check after ship (pricing, FAQ, no arm care, an old `/?sport=softball` link).

## 2026-10-22 · Live Game R3, Stage B · **production**
- **Shipped by:** Joel ("everything looks good, ship stage B" after the Stage C phone pass); operator `Nathan <joelhauserman@gmail.com>`. Branch `live-game-r3` → `main` (admin merge). **Cache:** v294.
- **Checked first:** production's `sync_session` = Stage A's (md5 `8df74e48…`); `a1-account-deletion` job present; 29 policies; the branch's committed config points at production; `main` had nothing the branch lacked.
- **Backup first:** `~/knuckleball-backups/2026-10-22-1357-{schema,data}.sql` (29 policies; 124 sessions, 2,482 pitches, 68 events).
- **Database:** dry run listed only `20261025000000_live_game_r3b`; applied before the merge. After: 29 policies; `r3-final-lock` scheduled; every saved session final (0 open); `pitches.hbp_swing` gone; the 6 new session columns present; counts unchanged; `sync_session` and `compute_game_summary` identical to staging's (md5 `653b3955…`, `173b7042…`). `supabase/schema/schema.sql` regenerated.
- **Function:** `send-session-report` deployed to production after the site (reads `provisional`; 409 `line_open`).
- **Open:** none from the ship. Production's Redirect URLs still need `https://knuckleballonline.com/**` (it was added to staging by mistake). Staging's `REPORT_SITE_ORIGIN` is `.19`; the Mac is on another network today.

## 2026-10-22 · no packet (Mac Safari left pieces of the sign-in header behind) · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `fix-safari-repaint` from `main`. **Cache:** v293. Frontend only (`css/components.css`).
- **Found:** after "Password updated" on Mac Safari, two dark blocks sat under the angled header and cleared by themselves. The header reaches past its card's edges (full width); when a step hides its card, Safari repainted only the card's own area. **Fix:** `body.signin .signin-head` gets its own layer (`transform:translateZ(0)`), so Safari removes all of it. Applies to the ten sign-in pages; none has fixed-position content inside its headers.
- **Checks:** Chrome renders unchanged (the done screen at 390 / 584). Not reproducible outside Safari here -- Joel to say if it ever recurs.

## 2026-10-22 · no packet (sport picker branding) · **production**
- **Shipped by:** Joel ("Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `signin-brand` from `main`. **Cache:** v291. Frontend only (`signin.html`, `css/components.css` -- rules scoped to `body.landing`, the picker).
- **Built:** "The spot" beside the KNUCKLEBALL wordmark (pocket in the sport's accent), and each sport's card shows its own mark (white cells, gold / rally-pink pocket) instead of a drawn ball. Fonts unchanged: they were already the brand set (Black Ops One, Big Shoulders Display, Archivo) -- `docs/design/DESIGN.md` still lists the pre-D2 fonts.
- **Checks (local):** marks render with the right colours in both cards and the header; no ball graphics left; Pitcher / Coach screen and its sign-in links unchanged; screenshots at 390.
- **Open:** the Pitcher / Coach line icons and the "Always a Step Ahead" tagline are unchanged (Joel didn't say). `DESIGN.md` typography is stale.

## 2026-10-22 · no packet (password-reset link opened the sport picker) · **production**
- **Shipped by:** Joel ("Ship it now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `fix-reset-link` from `main`. **Cache:** v290. Frontend only (`signin.html`).
- **Found:** Joel's reset email opened "Which sport?". The reset page asks Supabase to return to `reset-password.html?sport=…`; when Supabase doesn't use that address it falls back to the Site URL, which since Oct 21 is `signin.html` (the picker), and the picker ignored the token. **Fix:** the picker hands any `#…type=recovery` link to `reset-password.html` (query and token kept) before anything else, signed in or not; the landing page's forwarder already passes tokens to the picker. Production's reset template uses `{{ .ConfirmationURL }}` (implicit flow, token in the hash).
- **Checks (local):** picker + recovery link -> reset form (signed out and signed in); `/` + recovery link -> reset form; a signup token and a plain visit unchanged; signed-in plain visit -> the app.
- **Open:** Joel's dashboard step -- add `https://knuckleballonline.com/**` to production's Redirect URLs so Supabase uses the reset page's own address (with `?sport=`) and never falls back. The picker's branding (fonts, artwork, "The spot" per sport) is being redone separately.

## 2026-10-22 · no packet (Live Game: No read, "Record Velocity"; the session menu is the mark) · **production**
- **Shipped by:** Joel ("ship these UI changes to production now"); operator `Nathan <joelhauserman@gmail.com>`. Branch `ui-noread-mark` from `main` (only the UI half of `live-game-r3`'s commits 9a34cdc..bb194c3, applied to `bullpen-tracker.html`; R3 Stage B stays on its branch). **Cache:** v289 (above every version `live-game-r3` used). Frontend only; no database or function change.
- **Live:** in a Live Game's velocity step, "No read" over the chart's top-right two cells (brand mid green, white text) clears any speed and moves on; Next pitch spans the full last row; the prompt says "Record Velocity" while the speeds are up (phones too). An untouched bar still saves no reading. The phone session menu button is the main mark ("The spot"): white cells like the names on that line, the bottom-right pocket gold (rally pink in softball), no lighter square.
- **Checks (this build, local, staging config):** No read 11/11 at 390 / 820 / 1180; the mark 6/6 (softball pocket rally pink checked separately); r1 47, r2 55, r3 20, outadv 8, r4 18, r5 5, glitchfix 5, fc65 8, lgr3 27 -- all pass.
- **Open:** Joel's phone check. While the speeds are up, the two corner cells under No read can't be tapped as the next pitch's spot (No read or Next pitch first).
## 2026-10-22 · no packet (Live Game velocity: No read, "Record Velocity"; the session menu is the mark) · **staging (local), branch**
- **Asked by:** Joel. Branch `live-game-r3` (rides with R3 Stage B). **Cache:** v288 (v284 had No read beside Next pitch; Joel moved it. v285 had the mark's pocket gold on a lighter square).
- **Built:** "No read" covers the chart's top-right two cells (v287; one cell in v285-v286) in the brand's mid green (`--brand-mid`, white text: away from the speeds and Next pitch, still a 44px+ target); Next pitch spans the whole last row again. No read clears any speed (an accidental touch of the bar) and moves on. While the velocity step is up, those two corner cells can't be tapped as the next pitch's location (No read or Next pitch first). The phone session menu button's 9 dots are now the main mark, "The spot" (index.html's `kb-mark` shape), its cells in the header's white like the team and pitcher names, the bottom-right pocket lit in the sport's accent (gold; rally pink) as in the logo, with no lighter square behind it (v288, Joel); same label and tap target. While the speeds are up, the prompt under the chart says "Record Velocity" (was "Tap where the pitch landed"; phones showed nothing). Unchanged: an untouched bar records nothing -- only a tap, the ‹ › arrows or a swipe save a speed.
- **Checks:** headless at 390 / 820 / 1180: 11/11 each (prompt, No read fills the top-right cell and is what a tap there hits, brand mid with white text, Next pitch full width, untouched = no reading, tap 88 then No read = none, Next pitch keeps a tapped speed); the menu mark 5/5 (nine cells, gold pocket, label, 44px target, opens the sheet). r1, r4, r5, glitchfix pass.
- **Open:** ships with Stage B unless Joel wants it sooner.

## 2026-10-22 · Live Game R3, Stage B · **staging**
- **Packet:** `plans/live-game-r3-review.md` Stage B, decisions 1-8 in `plans/live-game-r3-preconditions.md` (Joel: all yes). Branch `live-game-r3`. **Cache:** v283 (local staging site). Migration `20261025000000_live_game_r3b` on **staging only**; `send-session-report` staging **v68**.
- **Built:** a pitcher's line stays open for the runners he left. `sessions.final_at` (full lock), `exit_runs` / `exit_er` / `exit_bb`, `relieved_session_id`, `left_owners`; `pitches` / `game_events.charged_runs` + `charged_prev_session`; `r3_apply_relief` (server only, from the reliever's `sync_session`, up the relief chain, capped); `r3_finalize_stale` + pg_cron `r3-final-lock` every 15 minutes (6 hours after his save); the H1 lock covers the new columns; `compute_game_summary` adds `exit_*` and `provisional`; every earlier saved session backfilled final; `pitches.hbp_swing` dropped (decision 1). App: each runner carries its owner; the hand-off carries the game id, owners and names; "Who was pitching?" under "Starting mid-game?" with runners on (this device's games from the last 6 hours, plus the team's open games online, or Not charted); History adds the charged-after runs / ER / BB, a "Line open" tag, and holds Send / View report while open. `send-session-report`: 409 `line_open` for a provisional game; the starter's report says how many of the runners he left scored after he left.
- **Deviations:** `runners_left` stays the shipped count (`left_owners` carries owners -- decision 3); reports aren't sent at save, so an open line holds the buttons instead (decision 7); the reliever's report keeps "charged to the previous pitcher" (no name lookup on the server); a starter not saved after a day lets the relief save unlinked rather than wait forever.
- **Checks:** `supabase/tests/live_game_r3b.sql` on staging (rolled back): starter open, reliever's homer charges him R 2 / ER 1 and locks him, summary R 2 ER 1 not provisional; stranded -> final, exit NULL; the chain (reliever 1 leaves the starter's runner, reliever 2 lets him score -> the starter); the cap (5 claimed, 1 charged); bullpen final at save; missing starter -> `relieved_not_saved`; API writes of `exit_runs` / the link refused; a pitcher linking to a teammate's coach-charted game refused; API can't call the charging function; no change after final; the 6-hour job; the cron job scheduled. Rollback ran in a rolled-back transaction (columns gone, `hbp_swing` back, job and functions gone); staging left on Stage B, 29 policies, 0 open games. Headless: earlier suites 193/193; `lgr3b` 21/21 at 390 and 1180. Report caption rendered locally.
- **Open:** Stage C -- the real phone pass (both sports, a reliever with the starter's runners scoring, the editor, -K / -B) and real staging reports (a starter who left runners on and his reliever, and a bullpen); staging's `REPORT_SITE_ORIGIN` still `.68` (Mac on `.19`). Then production: backup, migration, site, function -- Joel's call.

## 2026-10-22 · Live Game R3, Stage A · **production**
- **Shipped by:** Joel ("ship stage A to production first, then build R3 Stage B"); operator `Nathan <joelhauserman@gmail.com>`. Branch `live-game-r3` → `main` (admin merge; also carries the R3 packet and preconditions). **Cache:** v282.
- **Checked first:** production's `sync_session` identical to staging's pre-R3 copy (md5 `d85a1373…`), the old CHECK (-999..999), 0 negative `pitch_count_adjust`, 29 policies; `main` had nothing the branch lacked; the branch's committed config points at production.
- **Backup first:** `~/knuckleball-backups/2026-10-22-0936-{schema,data}.sql` (29 policies; 123 sessions, 2,470 pitches).
- **Database:** dry run listed only `20261024000000_live_game_r3a`; applied before the merge. After: CHECK 0..999; `sync_session` = staging's (md5 `8df74e48…`), grants unchanged; 29 policies; 123 sessions / 2,470 pitches unchanged by it. `supabase/schema/schema.sql` regenerated (diff = exactly the migration).
- **Counts since Oct 21 (not the migration):** the daily A1 deletion job purged one login at 09:17 UTC Oct 22 (2 profiles, 8 sessions tombstoned, 100 pitches removed) and one bullpen (36 pitches) was saved -- 2,534 + 36 − 100 = 2,470.
- **Function:** `send-session-report` not redeployed (the branch changes only two comments in it); production stays on version 41.
- **Open:** Joel's phone check (+K then −K leaves the pitch count up; an error that scores, edited to a hit, becomes earned). `pitches.hbp_swing` is dropped with Stage B.

## 2026-10-21 · Live Game R3, Stage A · **staging**
- **Packet:** `plans/live-game-r3-review.md` (Jordan's review of PR #6); preconditions `plans/live-game-r3-preconditions.md`, Joel "all yes" to its 8 decisions. Branch `live-game-r3`. **Cache:** v282 (local staging site). Migration `20261024000000_live_game_r3a` applied to **staging only**.
- **Built:** A1 -- the app no longer sends, saves or reads `hbp_swing` (History's select included); `sync_session` stops writing it; the column is dropped with Stage B (decision 1). A2 -- the at-bat editor re-runs the runs from the edited play to the end of its inning (`gameReplayLedger`: the batter's error taint, would-be third outs, inherited / unearned splits) and re-derives SF / SAC (`gameSacrifice`, now shared with the play itself); earned runs set by hand stay; the + Ball-walk runner drags go through one helper (`gameLedgerDrags`) so a replay does the same. A3 -- a batter who reaches on a play that put out an inherited runner takes the inherited flag (9.16(g)). A4 -- only +K / +B count toward the pitch count; −K / −B and the top-bar Balls / Strikes move the count only. Database: `sessions_pitch_count_adjust_check` 0..999; `sync_session` stores `greatest(0, ...)` so an old app's queued negative adjustment saves as 0. `docs/cf-logo-mown.md` was fixed separately (PR #14). `.15` comments in `send-session-report/index.ts` now point to CLAUDE.md (comment only; not redeployed).
- **Deviations from the packet:** production already had R1 / R2 / runners_left, so A1 and A4 are a new migration for both projects (not edits to shipped files, not staging-only drops); the `hbp_swing` drop moves to Stage B; policies 29, not 34.
- **Checks:** `supabase/tests/live_game_r3a.sql` on staging: negative insert refused; an old app's -3 saved as 0 with an `hbp_swing` pitch (column NULL); +2 saved as 2. Rollback script ran inside a rolled-back transaction (CHECK back to -999..999), staging left on the new CHECK. Policies 29. Headless: the 8 existing suites 166/166; new suite `lgr3` 27/27 (A4 7, A3 6, A2 12, 2 queue checks); the same suite against main's app fails 13 -- every changed behaviour.
- **Open:** Stage B (next). Real phone pass and staging reports (Stage C) after B. Production: Stage A's migration, then the site, after a backup -- Joel's call. Staging's `REPORT_SITE_ORIGIN` is `http://192.168.1.68:8000` but the Mac is on `.19` today: emailed staging report links won't open until the secret or the router is fixed.

## 2026-10-21 · L1 landing page · **production**
- **Shipped by:** Joel ("run plans/l1-landing-page.md", then "Ship now (admin merge)"); operator `Nathan <joelhauserman@gmail.com>`. Packet `plans/l1-landing-page.md`; branch `l1-landing-page` → `main` via PR #11 (admin merge -- `main` needs a review). Commits `9612af0` (media), `1c161f1` (landing page at `/`, sign-in move), `f24a698` (docs, bundle removed). **Cache:** v281. Frontend only.
- **Gate 1 deviation:** `index.html` was the Which sport? / Pitcher-Coach picker, not a sign-in form (sign-in is `login.html`, sign-up separate pages). Joel kept the plan: the picker moved to `signin.html` unchanged except `noindex` and a `#signup` hook (its cards open `pitcher-signup.html` / `coach-signup.html`); `login.html`'s sport-unknown bounce and Back and the join pages' Back links → `signin.html`; privacy / terms footer brand links → `/` (link targets only, no policy wording). Footer "Delete account" → `delete-account.html` (privacy has no deletion anchor). Manifest unchanged (start_url already `/bullpen-tracker.html`). `sw.js`: `/signin.html` precached; `media/hero-*` and `media/shots/*` never cached.
- **Checks (local, staging config):** 1, 2, 3, 5, 6, 8, 9, 10, 11, 12 pass; 4 (fresh staging sign-up, sends a real email) and the sync half of 7 (needs a real login) not run. **Live:** `/`, `/signin.html`, `/media/hero-poster.jpg` 200; `/` carries 10 `signin.html` links; `/signin.html` noindex; the film serves byte ranges (206).
- **Open (Joel, on device):** installed home-screen app opens the app (not the landing page); Safari signed out → landing page, film plays, Sign in works; a password-reset email ends on the reset form. **Recommended (dashboard, both projects):** Site URL → `https://knuckleballonline.com/signin.html` and add it to Redirect URLs (the forwarder covers it meanwhile). **Packet §8 follow-ups:** "$—" / "Price not set" tiers, the arm-care teaser, "Talk to us", the designer's draft copy.

## 2026-10-21 · H1 grace path closed · **production**
- **By:** Joel ("close the H1 grace path"); operator `Nathan <joelhauserman@gmail.com>`. Branch `h1-grace-close`. No app or cache change.
- **Conditions (CLAUDE.md):** >= 14 days since H1 (Oct 5 -> Oct 19, met); no old-path write for a week (production's newest unsealed session was created Oct 7; none in the last 7 days, rechecked just before the close).
- **Leftovers shown to Joel first:** production 69 saved-but-unsealed, 0 unsaved; staging 49 saved-but-unsealed and 2 old unsaved test rows (Sept 23 with 2 pitches, Sept 26 with none) -- deleted on staging at Joel's word (scoped to their ids and `ended_at is null`).
- **Migration `20261023000000_h1_grace_close`:** drops the five "H1 grace" policies (CLAUDE.md said six -- a miscount; H1 created five) and seals every saved session. Rollback `supabase/rollback/20261023000000_h1_grace_close_down.sql` re-creates the policies exactly as production had them (read from `pg_policies`); sealing stays.
- **Staging first:** 34 -> 29 policies, 0 grace, 0 unsealed; `supabase/tests/h1_grace_closed.sql` (rolled back): an old-app session insert refused, `sync_session` saves and seals, adding a pitch afterwards refused.
- **Production:** backup `~/knuckleball-backups/2026-10-21-1538-{schema,data}.sql` (34 policies); dry run listed only this migration; after: 29 policies, 0 grace, 0 saved-but-unsealed, 122 sessions and 2,534 pitches unchanged. `supabase/schema/schema.sql` regenerated (29 policies).
## 2026-10-21 · Live Game rework + Release 1 + Release 2 (v280) · **production**
- **Shipped by:** Joel ("check it and assuming everything is good lets ship the live game branch"); operator `Nathan <joelhauserman@gmail.com>`. PR #6 (`live-game-back-more` → `main`), merge `98d2015` -- an admin merge (Joel's choice): `main`'s ruleset needs one approving review and an author can't approve his own PR. **Cache:** v280.
- **Checked first:** `main`'s new commits since Oct 19 (four uploads) only add `plans/l1-landing-page.md` and `plans/l1-landing-bundle.zip` -- nothing overwritten; the branch merged cleanly; the branch's committed config points at production.
- **Backup first:** `~/knuckleball-backups/2026-10-21-1526-{schema,data}.sql` (34 policies; the first attempt hit a Supabase API 502 and was retried).
- **Database:** production's `sync_session`, `sessions_h1_lock` and `compute_game_summary` checked first (the Oct 15 / Oct 17 versions the migrations replace); the dry run listed exactly `20261019000000_pitch_count_runs`, `20261020000000_live_game_r1`, `20261021000000_live_game_r2`, `20261022000000_runners_left`; applied before the merge. After: 34 policies; the 10 new columns present; `sync_session` / `compute_game_summary` the new versions; 122 sessions and 2,534 pitches intact; `supabase migration list` identical local / remote. `supabase/schema/schema.sql` regenerated.
- **Function:** `send-session-report` deployed to production (version 41) from the files on `main`; `REPORT_SITE_ORIGIN` still unset on production.
- **Site:** knuckleballonline.com serves `kb-shell-v280` (checked).
- **Docs:** CLAUDE.md gets "Live Game charting now" (supersedes the G5 section where they differ).
- **Open:**
  - Joel's production phone check (a short Live Game and its report; installed apps take the "new version" bar);
  - the H1 grace path close (due since Oct 19) is still open;
  - `pitches.hbp_swing` is unused (HBP on swing was removed) -- leave or drop later.

## 2026-10-21 · Reports: baseballs on the field only (dots restored) · **branch + staging function**
- **Branch:** `live-game-back-more` (PR #6). Joel: "just when it's the graphic of the baseball field". `svg.ts` back to its state before `b61149b` (coloured dots with halos, golden-angle spacing) for every location chart in game and bullpen reports; the field charts (`diamond.ts`) keep their baseballs (ringed on the pitch-type fields).
- **Proven:** Deno builds: the game report's four field charts draw 28 baseballs for 7 balls in play (7 ringed); the bullpen report has 0 baseballs and its dots and halos back; `deno check` passes.
- **Function (staging):** redeployed with this (version 67) so the reports Joel checks match. Production untouched.

## 2026-10-21 · send-session-report to staging (v66) · **staging**
- **Asked for by:** Joel. Commit `b61149b`. Production untouched.
- **Carries:** everything on the branch -- since v65: the force wording ("out advancing to 3B (force)"), baseballs on the field charts, every pitch dot a ringed baseball.
- **Open:** Joel to view new staging reports (game and bullpen) on his phone, then ship.

## 2026-10-21 · Reports: every pitch dot is a baseball · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). Report only (`send-session-report/svg.ts`, not deployed). Joel: "Yes, every dot".
- **Changed:** every pitch mark in the game and bullpen reports (the location charts by type / result / side, "The pitches that mattered", "What led to it", the U14 exact / RA hit grids) is a small baseball ringed in its colour, instead of a coloured dot with a halo; pitches in one cell sit apart in a small centred grid inside the cell (was a golden-angle pile); seams shown where the ball is big enough. U14 misses stay hollow grey rings (not colour-coded). The print rule still outlines the ring (`.kb-dot`). Reports already sent never change.
- **Proven:** a game report and a bullpen report built in Deno: no halos left, 52 baseballs on the pen report; screenshots (crowded cells, the pitch-type grids, "The pitches that mattered"); `deno check` passes for send-session-report and rerender-reports.

## 2026-10-21 · Game report: baseballs on the field charts · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). Report only (`send-session-report/diamond.ts`, not deployed). No app or database change.
- **Changed:** every field chart in the game report ("Balls in play — the field": all, by result, by how it was hit, by pitch type) draws a baseball for each ball in play in a box instead of the number -- several in one box sit in a small grid with space between them, all inside the box (more than nine: nine and "+N"). The pitch-type fields ring each baseball in that pitch's colour. The box shading stays, lighter. Caption updated. Reports already sent never change.
- **Proven:** a game report built in Deno: no numbers left on the fields, 28 baseballs for 7 balls in play across the four charts, 7 colour rings on the pitch-type fields; screenshots; `deno check` passes.

## 2026-10-21 · Live Game: a force elsewhere with no out at first is a fielder's choice · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v280. Asked for by Joel. No database change; report wording in `send-session-report` (not deployed; staging has v65).
- **Changed:** a ground ball or bunt out with runners on whose fielders (after the first) show a force at second, third or home and none at first is saved as a fielder's choice: the batter safe at 1B, the forced runner out, the other runners pushed as on a single and asked as normal (a third out goes straight to Confirm). Joel's case, 1B and 2B with two out, 6-5: "Fielder's choice 6-5 — batter safe at 1B · Runner from 2B out advancing to 3B (force) · Third out" (was "Ground ball out 6-5 · Runner on 2B held · Runner on 1B held · Third out"). With 1B in the taps (6-4-3) it stays a double play. Back returns to the fielders as the out that was tapped. A force now reads "out advancing to 3B (force)" in the confirm sentence and the report.
- **Proven:** headless Chrome, 8 new checks (Joel's case and how it saves -- FC, batter to 1B, one out, inning over; the no-out case asking the runner from 1B; 6-4-3 unchanged; Back from both) and every earlier set at 390, 820 and 1180; `deno check` passes; the report's runner text checked.

## 2026-10-21 · send-session-report to staging (v65) · **staging**
- **Asked for by:** Joel ("deploy the report function to staging first", before shipping). Commit `bedb336`. Production untouched.
- **Carries:** every report change on the branch since v64 -- "doubled off", 6U-3, out at / out advancing (with the base), runners left on base, the inherited-runs line.
- **Open:** Joel to view a staging game report on his phone (History -> View report), then ship.

## 2026-10-21 · Live Game: runner answers one size, "ADV TO" · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v279. Asked for by Joel. No database or function change.
- **Changed:** the runner question's answers read HELD · ADV TO 2B · ADV TO 3B · ADV TO HOME · OUT, all the same size as HELD / OUT (the "ADV TO" ones on two lines inside the button). Saved values unchanged.
- **Proven:** every label inside its button, one size, at 320, 390, 820, 1180; screenshot; every check set at 390, 820, 1180 (runner-question labels updated).

## 2026-10-21 · Live Game: the "jumps back" glitch, no velocity Reset, bigger position badges · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v278. Asked for by Joel. No database or function change.
- **Glitch (Joel: tap Charting, it opens the chart / Resume, the next tap jumps back):** opening the app online paints the cached screen at once, then the background catch-up (`loadFullContextOnline` -> `onTeamChange(teams[0], true)`) reset the team to the first one, the pitcher to the roster's first, the screen to Home, and reloaded the draft (`refreshDraftState` drops an open session back to "Resume session") -- landing a few seconds in, right on the next tap. Fixed in `reloadTeamKeepingPlace`: when the screen is already up, the catch-up keeps the team, pitcher, screen and an open or resumed session (with a pitch in progress). A first load (nothing painted) still starts fresh.
  - Proven in headless Chrome with the server half of `onTeamChange` stood in by its own resets (the real draft loader): the old path lands on Home with the session closed; the new one stays on the chart with the session and the pending pitch, and the next tap carries on; History stays History; a first load still lands on Home (5/5 at 390, 820, 1180). **Not run:** the real online path (headless runs with Supabase blocked); Joel's phone check.
- **Velocity:** Reset removed; Next pitch is the full row.
- **Position badges:** 16 px (the type scale's next size up from 13), 14 px under 360 px wide, cell-relative on iPad / laptop; every badge (with its tap order) checked inside its box at 320, 375, 390, 430, 820, 1180.
- **Proven:** every check set at 390, 820 and 1180 (47, 55, 20, 8, 18, 5, 5 -- all passing); screenshots.

## 2026-10-21 · Live Game: Runs in the top bar, runners left, inherited runs · **branch + staging database (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v277. Asked for by Joel. Report change in `send-session-report` (not deployed).
- **Database (staging, Oct 21):** migration `20261022000000_runners_left`: `sessions.runners_left` (games; 0-3; H1-locked), written by `sync_session`, returned by `compute_game_summary`. Policies 34 before and after. Rollback: `supabase/rollback/20261022000000_runners_left_down.sql`. Test: `supabase/tests/runners_left.sql` on staging, rolled back: runners_left 2, runs 0, ir 2, irs 1; changing it refused; a bullpen stores null.
- **Changed:**
  - **Runs** in the top bar (phone status bar and the iPad / laptop readout, beside Batter #): runs charged to this pitcher; inherited runners who scored show apart under it ("+1 inh").
  - **Runners left on base** when the game is saved (the pitcher came out, or the game ended mid-inning) are saved; the report says "Left 2 runners on base when he came out."
  - **Inherited runs** labelled where they happen: the confirm sentence ("Runner from 3B scored safely (inherited run) · 1 run scored (1 inherited)"), the at-bat log ("1 run (1 inherited)"), and the report ("1 of the 2 runners he inherited scored — charged to the previous pitcher, not in his R or ER."). They stay out of his R and ER (Release 2).
- **Proven:** headless Chrome: 5 new checks (Runs box, the inherited run in the confirm sentence, his R 0 / inherited 1, "+1 inh" in the bar, runners left 2 queued) at 390, 820 and 1180, and every earlier set; screenshots of both bars; the report in Deno (the two lines, the log, an older game without them); `deno check` passes.
- **Shipping order** now adds `20261022000000` after the other three migrations.

## 2026-10-21 · Live Game: five fixes from Joel's list · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v276. Asked for by Joel. No database change; the report's at-bat log reads the new "out at" too (`send-session-report`, not deployed).
- **Changed:**
  1. With runners on, the fielder prompt reads "Record outs, tap in order, then Done".
  2. On a hit, error, FC or ground ball, OUT for a runner asks "at which base?" (Out at 2B / 3B / home; saved as `thrown_out` with `at`). The confirm sentence says safe at / out at / scored safely for every runner.
  3. A third out and a home run (over the fence or inside the park) no longer save by themselves: they stop on "Confirm the play" ("... · Third out", "Home run (fly ball) · Runner from 1B scored safely · 2 runs scored"); once the third out is made nobody else is asked. Back from a homer's confirm returns to where it left the park (or who fielded it).
  4. Velocity: the speeds are cell-sized buttons on the chart's own cells (no dark band, no white bar, no dark fill on the chosen one); the gold window over the middle button marks the speed and a tapped speed slides into it; small < > at the ends. Cell steps are measured from the buttons (`veloStep`).
  5. More: Hit by pitch and Rare plays ▸ above New batter and New inning.
- **Proven:** headless Chrome at 390, 820 and 1180: Release 1 47/47, Release 2 55/55, runner questions 20/20, out advancing 8/8, and 18 new checks (HR confirm + Back + save, inside-the-park confirm + Back, third-out fly with nobody asked, safe at 3B, the prompt text, More order, velocity: no band, five cell-wide buttons, no fill and the window on the middle button, a tap sliding into the window, > to 76); screenshots; `deno check` passes. Older checks updated where the behaviour changed on purpose (third out / homer now confirm, OUT asks a base, the prompt text).

## 2026-10-21 · Live Game: doubled off, or out advancing · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v275. Asked for by Joel. No database change; the report's at-bat log names it too (`send-session-report`, not deployed).
- **Changed:** after a caught ball (fly, line drive, pop-up, foul out), OUT for a runner asks "Runner from 1B out — how?": **Doubled off**, or **Out advancing to** each base ahead of him (2B / 3B / home; Joel: "whatever base they're trying to advance to"), or Cancel. Saved as `how: 'out_advancing'` with `at` (the base; runner_advances already allows any JSON) or `doubled_up`. The confirm sentence reads e.g. "Runner from 1B out advancing to 3B". Back leaves the question first. A ground-ball OUT is still thrown out, no question.
- **Proven:** headless Chrome: 7 new checks (the question and its bases, Back, the sentence, saved `{from:1,to:0,how:'out_advancing',at:3}` with 2 outs, a runner from 2B offered 3B / home only, doubled off saved, a ground ball not asked), Release 1 47/47, Release 2 55/55, runner questions 19/19 at 390, 820 and 1180; screenshot; `deno check` passes.

## 2026-10-21 · Live Game: confirm the play · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v274. Asked for by Joel. No database or function change.
- **Changed:** replaces "Move Runners, or Next": once the batter and every runner are settled (and on an out with the bases empty, replacing "Out recorded — tap Next"), the prompt reads **Confirm the play** and the play is written out under the field, e.g. "Fly ball out to LF · Runner from 3B tagged up and scored · 1 run scored", "Ground ball, double play 6-4-3 · Runner from 1B forced out at 2B", "Batter reached 2B on an error by SS (E6) · Runner on 3B held". Dragging a runner still fixes it (the words follow); Next saves. Kept within the field's width.
- **Proven:** headless Chrome: the sentence for ten plays (fly with a tag-up, bases-empty fly, 6-4-3, 3U, line drive + doubled off, single + runner to 3B, double with two scoring, E6 to 2B, FC 6-4 with a run, and none while a runner is still asked); width inside the field at 320, 390, 820 and 1180; Release 1 47/47, Release 2 55/55, runner questions 19/19 at 390 and 1180; screenshots.

## 2026-10-21 · Live Game: "Move Runners, or Next" · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v273. Asked for by Joel. No database or function change.
- **Changed:** once every runner is answered (hits, errors, FC, outs), the yellow prompt reads "Move Runners, or Next"; a double play keeps its label in front ("Double play 6-4-3 — Move Runners, or Next"; phones "DP 6-4-3 · Move Runners, or Next").
- **Proven:** headless Chrome: the three prompt states read as above; Release 1 47/47, Release 2 55/55, runner questions 19/19 at 390, 820 and 1180.

## 2026-10-21 · Live Game: where did each runner end up? · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v272. Asked for by Joel. No database or function change.
- **Changed:** after a ball in play with runners on (hit, error, FC, out), once the batter is settled each runner is asked about, lead runner first: "Runner from 2B -- where did he end up?" with cells in the row under the field: HELD (not forced), each base he could reach (a forced runner starts where he was pushed), HOME when no runner ahead is still on base, OUT. Runner on 3B + any ball in play: HELD · HOME · OUT; runner on 2B + single: HELD · 3B · HOME · OUT; runner on 1B + hit: 2B · 3B · HOME · OUT. Next waits for every answer; Back undoes the last; dragging works again once answered. Saved as runner moves (forced / advanced, or tagged up on a catch; thrown out, or doubled off on a catch); a third out saves the play.
- **Proven:** headless Chrome: the new checks 19/19 (each of Joel's cases, Next waiting, a held lead runner blocking the trailing one, Back, a runner out, error and FC asking, the third out), Release 1 47/47 and Release 2 55/55 at 390, 820 and 1180 (their Next now answers the questions with the runner's current base); screenshot.

## 2026-10-21 · Live Game: Unassisted with runners on (6U-3) · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v271. Asked for by Joel. No database change; the report writes 6U-3 too (`send-session-report`, not deployed).
- **Changed:** a ground ball or bunt out with runners on: after "Who fielded it?", **Unassisted** sits beside Back until a second fielder is tapped. It means that fielder made an out himself at his own base (SS stepping on second forces the runner from first); then tap where he threw, then Done. Saved as the fielder twice in a row (SS, SS, 1B), written 6U-3 in the app and the report. A tap on a selected position still always unselects it (Joel: the more common fix).
- **Proven:** headless Chrome: Release 2 55/55 (new: Unassisted offered after the first tap, adds SS again, the runner from 1B forced at 2B, "Double play 6U-3", saved fielders SS-1B with 2 outs), Release 1 47/47 at 390, 820 and 1180; `deno check` passes.

## 2026-10-21 · Live Game: a tap selects or unselects a fielder · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v270. Asked for by Joel. No database or function change.
- **Changed:** on "Who fielded it?" / "Who made the out(s)?", tapping a selected position unselects it (the rest keep their order). Because a second tap no longer means "the same fielder made it", "Who made the out?" (ground ball or bunt, bases empty) gets an **Unassisted** button beside Back. With runners on, the "6, 6 = he stepped on second" double tap is gone too.
- **Proven:** headless Chrome: Release 2 51/51 (new: Unassisted offered, a second tap unselects with the bases empty and with runners on), Release 1 47/47 at 390, 820 and 1180; screenshot.

## 2026-10-21 · Live Game: HOME / FOUL / FENCE fit their buttons · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v269. Asked for by Joel (HOME ran outside its cell on his phone). No database or function change.
- **Cause:** the word labels' smaller size was overridden by the later `.g5-res-count` rule, so HOME / FOUL were drawn at 26 px (25 px on iPad / laptop), filling their buttons in Chrome and spilling over with the phone's own font.
- **Changed:** the word sizes now win (17 px; FENCE / HOME 14 px; 15 / 12 px under 360 px wide; 16 / 13 px on iPad portrait; iPad / laptop cell-relative as intended).
- **Proven:** headless Chrome, each label's text as a share of its button: HOME 66-69%, FOUL 73-76%, FENCE 73-76% at 320, 375, 390, 430, 820 and 1180 px (was HOME 26 px and FOUL 100% on the laptop layout); screenshot; Release 1 47/47, Release 2 48/48 at 390 and 1180.

## 2026-10-21 · Live Game: double plays from the fielders · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v268. Asked for by Joel. No database change; one report label (`send-session-report`, not deployed).
- **Changed (an out with runners on):**
  - **Ground ball / bunt:** "Who fielded it?", then "Who made the outs? Tap in order, then Done" (Done waits for at least one). Every fielder after the first is an out at his base -- 2B or SS second, 3B third, C home, 1B or P first (the batter). SS, 2B, 1B = runner from 1B forced at 2B + the batter: "Double play 6-4-3"; a third out saves the play. Each is a runner move (force out, or tagged out when not forced) that Back undoes one at a time, then back to the fielders.
  - **Fly / line / pop:** the first tap is the catch; tap where it was thrown, or Done.
  - Both go straight to "What happened to the runners?" (no "Out recorded" step); a tapped runner offers **Doubled off** (was "Doubled up"; stored `doubled_up` unchanged; the report says "doubled off") or Tagged out.
  - Bases empty: unchanged (one tap on a catch; who fielded it / who made the out on a grounder).
- **Proven:** headless Chrome: Release 2 48/48 (new: Done waits, 6-4-3 with the force out and label, outs shown wait, Back twice, 6-4-3 saved with fielders 2B-1B and 2 outs; line drive to SS then the runner doubled off), Release 1 47/47 at 390, 820 and 1180; screenshots; `deno check` passes.

## 2026-10-21 · Live Game: outs count when the play is saved · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v267. Asked for by Joel. No database or function change.
- **Changed:** the Outs shown (phone status bar, iPad / laptop readout) stay put while an out (or a runner out on a hit) is being entered and go up when the play is saved -- every out on it at once. Replaces Oct 12's "count each out the moment it's called". Runners not moved stay where they were (Joel: the outs number only).
- **Proven:** headless Chrome: a ground-ball double play shows 0 outs through O, the out screen and the runner doubled up, then 2 after Next; Release 1 47/47, Release 2 37/37 at 390 and 1180.

## 2026-10-21 · Live Game: fielder pills and the ball · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v266. Asked for by Joel. No database or function change.
- **Changed:** SS and 2B pinched in toward each other and down to the bottom of their boxes. In whichever position box the ball landed in, the ball and the pill share the box evenly (ball above, pill below, equal space above / between / below).
- **Proven:** headless Chrome, the ball in each of the nine position boxes: no overlap, both inside the box, gaps 6/6/6 px (390), 5/5/5 (820), 7/7/7 (1180); screenshot; Release 1 47/47, Release 2 37/37 at 390 and 1180.

## 2026-10-21 · Live Game: batter first, then runners · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v265. Asked for by Joel. No database or function change.
- **Changed:**
  - **Errors:** after the contact, "Where did the batter end up?" 1B · 2B · 3B · HOME (slots 2-5), then the location and fielders; the batter is placed by himself and runners ahead pushed only as far as they must go (like a hit); then the runners. Back from the location returns to this question.
  - **Outs:** fly ball / line drive / pop-up -- one fielder tap is the catch and goes straight on to the runners (F8). Ground ball / bunt -- "Who fielded it?" then "Who made the out?" (6, 3 = 6-3; the same fielder twice = unassisted, U3); that second question has no Skip.
  - **Bunts:** the infield lights by itself on every play (no IF tap).
  - Hits unchanged (1B / 2B / 3B / HR first, Joel).
- **Proven:** headless Chrome: Release 1 47/47, Release 2 37/37 at 390, 820 and 1180 px (new: putout question and Back, one-tap fly out, unassisted, error to 2B pushing the runner to 3B, Back from location to the batter question, bunt lights the infield); screenshots of both new questions.

## 2026-10-21 · Live Game: "Who fielded it?" positions restyled · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v264. Asked for by Joel. No database or function change.
- **Changed:** each position is a pill in the prompt's yellow with its letters only (no numbers); tapped = solid yellow with the tap order small beside the letters. C just below home plate, 3B top right of its box, 1B top left, SS / 2B / P where they were, LF one box left (box 4), RF one box right (box 10), CF high in its box. The whole box still takes the tap. Saved values unchanged (`fielder` / `fielders` as positions).
- **Proven:** headless Chrome: every pill inside its box at 390, 820 and 1180 px; screenshots at 390 and 1180; Release 1 47/47, Release 2 27/27 at 390 and 1180.

## 2026-10-21 · Live Game: Rare plays regrouped · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v263. Asked for by Joel. No database or function change.
- **Rare plays now:** Dropped 3rd · Intentional walk / **Interference** · **Violations** / Foul bunt · Balk / ‹ More.
  - Interference → Catcher's (batter to 1B, forced runners up) or Batter's (→ Batter out, or Runner on 1B / 2B / 3B out, as before).
  - Violations → Clock ball or Clock strike (no pitch; not in the pitch count).
  - **Removed:** Missed bunt and HBP on swing (B7 dropped). `pitches.hbp_swing` (migration `20261020000000`, staging only) is now unused by the app.
- **Proven:** headless Chrome: Release 1 47/47 (incl. the new Interference / Batter's / Violations steps and the two removed buttons doing nothing) and Release 2 27/27 at 390, 820 and 1180 px; screenshot of the tray.

## 2026-10-21 · Live Game: Balk into Rare plays · **branch (not shipped)**
- **Branch:** `live-game-back-more` (PR #6). **Cache:** v262. Asked for by Joel. No database or function change.
- **Changed:** Balk (softball: Illegal pitch) moved from More into Rare plays, beside HBP on swing; "Rare plays ▸" now sits in Balk's old spot beside Hit by pitch.
- **Proven:** headless Chrome at 390 px: More shows New batter / New inning / Hit by pitch / Rare plays ▸ (Rare plays beside Hit by pitch); Rare plays has Balk, which still moves every runner up one (a run from 3B); Release 1 45/45 and Release 2 27/27 at 390 and 1180 px.

## 2026-10-20 · Live Game Release 2 (gaps review) · **branch + staging database (not shipped)**
- **Branch:** `live-game-back-more`. **Cache:** v261. No packet: the Release 2 items, with Joel's answers (fielders on the field with the prompt in the yellow badge; earned runs automatic with an override; inherited runners / the starter's walk on the reliever's line only; the at-bat editor details only; hits ask the fielder too). Plan: `plans/live-game-r2.md`.
- **Built:**
  - **"Who fielded it?" (C4):** after the location, the nine positions are buttons where they stand on the field (number and letters); tap in order (6, 3 = 6-3), Done or Skip; Back takes off the last tap. Hits, outs, errors, FC. Saved in `pitches.fielder` / `fielders`; the log reads 6-3, F8, U6, E6, to LF. Reverses G5's "no fielders on new games".
  - **Sacrifices (C2):** automatic with fewer than two out: a fly ball or line drive out with a run = SF; a bunt out that moves a runner up with no runner out = SAC.
  - **Earned runs (E1):** a run ledger on the draft (who is on each base, unearned / inherited) updated by every pitch, event and the runners screen, undone by Back. Unearned: reached on an error or catcher's interference, moved "On error", scored on a passed ball, after the inning would have ended but for errors, the extra-inning placed runner. Live line and History card show R and ER.
  - **Reliever's line (E2 / E3):** runners on at the start (hand-off or "Starting mid-game?", which now also asks the count) are inherited: IR saved on the session, their runs saved per play and left out of his R and ER. A walk to the batter he inherited at 2-0 / 2-1 / 3-0 / 3-1 / 3-2 is the previous pitcher's (left out of his BB; that runner's run too). The starter's saved game is never touched.
  - **At-bat editor (F5):** "edit" on every game pitch in the log (and "Show all" past 12): type, velocity, contact, Hit / Error / FC (FC only when a runner was out on the play), fielders ("6-3", "8", "LF"), earned runs, and Move location (the next chart tap). Changing the field location (spray box) isn't in it.
  - **Report (E6 / E7):** pitching line ER, IR / IRS, SF / SAC (columns only when there is data); the at-bat log adds the play notation, SF / SAC, and each at-bat's runner moves with why and its runs (R / ER, inherited); Results by count adds three-ball and two-strike rows, how plate appearances ended in each count, and "Leadoff batter reached base in N of M innings". A two-strike foul bunt now ends the at-bat in the log.
- **Database (staging, Oct 20):** migration `20261021000000_live_game_r2`: `unearned_runs`, `inherited_runs`, `charged_prev` on pitches and game_events; `sessions.inherited_runners` (games, H1-locked); `sync_session` writes them; `compute_game_summary`: `runs` charged to this pitcher, `er`, `ir`, `irs`, `bb_charged_prev`, `bb` without charged walks (all null for games saved before). Policies 34 before and after. Rollback: `supabase/rollback/20261021000000_live_game_r2_down.sql`.
- **Proven:**
  - `supabase/tests/live_game_r2.sql` on staging as the staging pitcher, rolled back: a reliever's game -> runs 2, er 1, ir 2, irs 1, bb 0, bb_charged_prev 1; SF and fielders stored; changing IR after saving refused; an older-style game -> er / ir / irs null.
  - Headless Chrome, real page, made-up pitcher, Supabase unreachable: Release 2 27/27 and Release 1 45/45 at 390, 820 and 1180 px, no page errors (6-3 with Back, single to LF, SF, SAC, no SF on the third out, E6 then an unearned run, runs after the would-be third out, passed ball vs wild pitch, Back restoring the ledger, the editor's five changes and a refused entry, Move location, Show all, a reliever at 3-1 with 1B / 3B: charged walk, inherited run, R 0 / BB 0, the queued IR). Screenshots: "Who fielded it?", the editor, the mid-game count.
  - The game report in Deno: ER / IR-IRS / SF-SAC columns and values, 6-3 / E6 / 2B to LF / F8 SF, runner moves with runs and ER, SB from an event, the count rows and leadoff line; an older game shows none of the new columns. `deno check` passes for send-session-report and rerender-reports.
- **Function (staging, Oct 21, Joel's OK):** `send-session-report` deployed to staging only (version 64) with the Release 2 report changes. Production untouched.
- **Not run:** a real phone; a real report generated on staging.
- **Shipping order:** production migrations `20261019000000`, `20261020000000`, `20261021000000` FIRST, then the site, then `send-session-report`. Regenerate `schema.sql`; update CLAUDE.md's G5 section.

## 2026-10-20 · Live Game Release 1 (gaps review) · **branch + staging database (not shipped)**
- **Branch:** `live-game-back-more`. **Cache:** v260. No packet: Joel's choices on the 42-gap review of v259, then four layout answers. Plan and decisions: `plans/live-game-r1.md`. Release 2 (C2, C4, E1, E2, E3, E6, E7, F5) comes later.
- **Joel held the ship** ("fix first") after his phone check of v259 passed; this goes out with the rest of the branch.
- **Built:**
  - **Hits (A1, C1):** after H, **1B · 2B · 3B · HR** (slots 2-5); HR left the location row. The batter goes to his base by himself and runners ahead are pushed only as far as they must (saved as `forced` moves). A home run's location row: OF = inside the park (keeps `spray_field` OF), FENCE = over the fence.
  - **FC (A2):** **FC · E · H · O**. After the location: "Tap the runner who was out", then the batter is on 1B; Next waits for it. Saved as `in_play_outcome = 'fc'`. Greyed with the bases empty.
  - **Runner moves kept (A4):** `batter_to` and `runner_advances` on walks, HBP, hits, errors, FC and HRs (forced pushes, drags, `hr`); outs unchanged. On a hit, a dragged runner can be **Hit by ball** (C8, an out).
  - **Bunt K (A3):** a two-strike foul bunt counts as a K in the app, `compute_game_summary` and the report.
  - **Reliever's IP (A5):** moving the inning in the top bar moves the carried-over outs too (Back restores it). **Final inning (A6):** the last inning a pitch or event happened in. **History card (A7):** counts IBB / auto ball four as BB, auto strike three as K, and shows R.
  - **More → Rare plays ▸:** Dropped 3rd (batter out / reached; only with two strikes and 1B open or two out), Intentional walk, Catcher's int., Batter's int. (batter out / a runner out), **Clock ball / Clock strike** (A8: no pitch, not in the pitch count; +K / +B stay the missed pitch, +1), Foul bunt, Missed bunt, **HBP on swing** (B7: a swinging strike with `hbp_swing`).
  - **Starting mid-game (E4):** without a hand-off, the start screen asks "Starting mid-game?" (inning, outs, runners); only his own outs count.
  - **Report (E5):** WP and BK (softball: Illegal) in the pitching line; at-bat log shows 1B / 2B / 3B / HR, FC, batter's interference and the bunt K.
- **Database (staging, Oct 20):** migration `20261020000000_live_game_r1`: `pitches.hbp_swing` (games, swinging strikes only), `sync_session` writes it, `compute_game_summary` counts the bunt K. Policies 34 before and after. Rollback: `supabase/rollback/20261020000000_live_game_r1_down.sql`.
- **Proven:**
  - `supabase/tests/live_game_r1.sql` on staging as the staging pitcher, rolled back: k=1 for a two-strike foul bunt (also with no outs counter: outs_recorded 1, derived); `hbp_swing` saved; a double's `hit_type` 2B, `batter_to` 2, forced move kept; FC saved; `hbp_swing` on a ball refused. Nothing left behind.
  - The real page in headless Chrome with a made-up pitcher and Supabase unreachable: 45/45 checks at 390, 820 and 1180 px, no page errors (double, FC, both HRs, walk, single + run, hit by ball, HBP, every Rare play, IBB, clock vs +B, inning adjust + Back, final inning, Back paths, stats, the queued row, History card = live numbers, mid-game start). Screenshots of FC · E · H · O, the hit row, FENCE, Rare plays, FC's runner question and the start screen.
  - The game report built in Deno: WP / BK columns (two runners on one wild pitch = one WP), the bunt K, 2B / FC / BI in the log, softball "Illegal". `deno check` passes.
- **Function (staging, Oct 20, Joel's OK):** `send-session-report` deployed to staging only (version 63), with the Oct 19 report changes (R, pitch count, center-field logo) and these. Production untouched.
- **Not run:** a real phone; a real report generated on staging.
- **Shipping order:** production migrations `20261019000000` then `20261020000000` FIRST (History now reads `hbp_swing` and `game_events`), then the site, then `send-session-report`. Regenerate `supabase/schema/schema.sql` after. On shipping, update CLAUDE.md's G5 section.

## 2026-10-20 · no packet (staging report links) · **staging**
- **Asked for by:** Joel. No code, database or cache change.
- **Changed:** the staging `REPORT_SITE_ORIGIN` secret: `http://192.168.1.15:8000` → `http://192.168.1.68:8000`. The Mac's address on the home Wi-Fi changed, so emailed staging report links no longer opened. Verified by the stored secret's SHA-256 fingerprint (`193306103ad0fbda…`, matching the new value).
- **Not redeployed:** `send-session-report` on staging (last deployed Oct 14). Redeploying from `live-game-back-more` would also put that branch's undeployed report changes on staging. Not checked by sending a real report email.
- **Production:** untouched. It has no `REPORT_SITE_ORIGIN`.
- **Docs:** CLAUDE.md "Staging report links" updated. The comments in `send-session-report/index.ts` still say `.15` (code unchanged; update with the next change to that file).
- **Open:**
  - reports emailed from staging before today still point at `.15`;
  - reserve `192.168.1.68` for the Mac in the router so the address stops changing.

## 2026-10-19 · Live Game: Back / More, Foul = foul tip · **branch + staging database (not shipped)**
- **Branch:** `live-game-back-more`. **Cache:** v259. Asked for by Joel (no packet). **One migration (staging only), and a report function change (not deployed):** see "Saved pitch count and runs in reports".
- **Built:**
  - **Foul:** always a foul tip. The "Foul Tip / Foul Out" question is gone.
  - **Caught foul:** recorded as In Play → Out → contact. On any contact but a ground ball, a **FOUL** button (box 14) flashes foul ground only. It's saved as an out in play in that box with `spray_field` NULL, the same columns as the old Foul Out.
  - **Result buttons:** the five buttons (K, backwards K, B, F, IP) are the chart's own cell size, a sixth row under the 5×5. They're always shown and become tappable once a location is tapped.
  - **Back and More:** under the five buttons on every layout. Undo is removed everywhere.
    - **‹ Back** steps back one tap within a pitch; otherwise it undoes the last action (pitch, event, + / − count, New batter, New inning).
    - **More** (Joel, follow-up) turns the five buttons into **+K −K · +B −B**, same cells, middle one empty, and shows **New batter / New inning** under Back / More. Any of them closes it again.
  - **− Strike / − Ball:** change the count only; the pitches stay as charted (Joel's choice). New batter, New inning and the minus buttons keep their "before" in the draft (`s.manualActs`, ordered by `seq`, never synced), so Back can undo them.
- **O / E / H (Joel, follow-up):** IP still flips to the field, but O / E / H are no longer on the field's boxes. They're the cell-sized row under the field (columns 2-4), in the same place as K / B / F / IP under the chart. O is greyed out when it would make a fourth out. On iPad / laptop the prompt sits above them, like "What happened?" on the chart side, with only ‹ Back below (no + Out / + Strike / + Ball on this step; + Out stays on the runners step for double plays). On phones the field keeps the chart's band under it while O / E / H are asked, with the badge in it (where "Tap Pitch Result" sits, spanning K to IP), so O / E / H land exactly on the backwards-K / B / F buttons and Back doesn't move (a center-field badge was tried first and replaced).
- **Contact row (Joel, follow-up):** after O / E / H, the five contact choices also leave the field for that row, letters only, all five cells: **Bu · PU · GB · LD · FB** (bunt, pop, ground, line, fly; same stored values). The prompt there reads "What type of contact?", with only ‹ Back below. + Out / + Strike / + Ball are gone from every field screen (Joel, follow-up): the location, home run and runners screens show ‹ Back (and Next › on the runners question, radar on) in the Back / More layout. An out on the bases is a runner dragged and called Out. + Strike / + Ball stay in More on the chart side.
- **Bunt: Strike Three Foul? (Joel, follow-up; later replaced, see the next Bunt entry):** a bunt's location step no longer offers FOUL on the field. With two strikes, **Strike Three Foul?** sits to the right of ‹ Back. It saves the existing two-strike foul bunt (G1b decision 11: result `foul`, `bb_type` bunt, strike three, the out, at-bat over, no location). FOUL (caught in foul ground) stays for pop up / line drive / fly ball outs. The location prompt ("Select Ball in Play Location") now sits above the field's buttons on every layout (phones: in the band; home run "Where did it leave the park?", foul ground "Where was it caught?"). It goes straight on to velocity (radar on) or the next pitch, and the log reads "Strike three foul (bunt)". Unchanged: the K stat and reports don't count a two-strike foul bunt as a K (they never did).
- **Fixed on the branch (never shipped):** the phone band code read the play while the card flipped back to the chart, after the play was already cleared, so the redraw crashed after a field play (introduced in 91cf536). Checked after the fix: strike three foul, single, homer, foul pop out and IP → Back, radar on, phone and laptop, no page errors.
- **Location row (Joel, follow-up):** IF / OF / FOUL / HR are no longer on the field's boxes. They're the cell-sized row under the "Select Ball in Play Location" prompt, in fixed slots: IF 2, OF 3, FOUL 4, HR 5. The one chosen is highlighted, and FOUL / HR toggle off when tapped again. A **fly ball** no longer lights the outfield on its own: it offers FOUL / OF / HR first, the one that can't apply greyed (HR unless a hit, FOUL unless an out). Ground ball: IF / OF. Pop up / line drive: IF / OF plus FOUL (out) or HR (line-drive hit). Bunt: see below.
- **Bunt (Joel, follow-up, replaces Strike Three Foul?):** a bunt shows IF · OF · FOUL · HR, OF and HR always greyed. Nothing lights until IF. FOUL with two strikes records the two-strike foul bunt at once (out, at-bat over, then velocity; log "Strike three foul (bunt)"). With fewer than two strikes FOUL is a caught foul bunt on an out (foul ground lights), otherwise greyed (a plain foul bunt is F on the chart).
- **All four, always (Joel, follow-up):** every contact type shows IF · OF · FOUL · HR in their slots, the ones that can't apply greyed. IF: not on a fly ball. OF: not on a bunt. FOUL: an out that isn't a ground ball, or a bunt on two strikes. HR: a line-drive or fly-ball hit. Checked all ten contact × out/hit combinations, plus a two-strike bunt.
- **Outs and the runners (Joel, follow-up):** an out's location leads to the out screen ("Out recorded — tap Next": the ball, the runners, ‹ Back / Next ›).
  - Nobody on: Next saves the play, then velocity (radar on) or the next pitch.
  - Runners on: Next asks "Tap or move runners who advanced or are out". Drag a runner to a base or home, then **Advanced / Tagged up / On error / Thrown out / Force out** (Force out added in a follow-up; saved as `force_out`, an out); or tap a runner, then **Doubled up / Tagged out**. A third out saves at once. Back undoes the last move, then returns to the out screen.
  - **Saved** with the pitch in `pitches.runner_advances` as `[{ from, to (0 out, 4 home), how }]`. This is the G1b column live games had left NULL; it allows any JSON array, and `sync_session` already sends it, so there's **no database change**. Reports don't show the reasons yet (nothing reads that column for live games); that would be a report change.
  - Hits and errors keep their own runners screen (Joel: outs only). The batter token is gone on an out.
  - **Radar off:** the "Next pitch" box on the mound is gone for every play; Next sits beside Back under the field.
  - Checked: out with nobody on → velocity; 1B + 3B → 3B tagged up home, 1B doubled up, Back ×3 to the out screen, redo, Next → `[{3→4 tagged_up},{1→0 doubled_up}]`, outs_on_play 2, runners_after 0; a double play for the third out saves itself; a hit with a runner still asks for the batter.
- **E / H / O (Joel, follow-up):** the prompt reads "In play — Error, Hit or Out?" (short form "Error, Hit or Out?") and the buttons run **E · H · O** in columns 2-4.
- **Saved pitch count and runs in reports (Joel's answers to the open items, Oct 19):**
  - **Migration `20261019000000_pitch_count_runs` (applied to staging Oct 19; production untouched):** `sessions.pitch_count_adjust` (smallint, default 0; games only by CHECK; locked once saved by the H1 lock), written by `sync_session` (0 for a bullpen). `pitcher_workload` (the roster's pitch-count line) adds it. `compute_game_summary` adds `pitch_count` (charted pitches + the adjustment, never below 0; `pitches` stays the charted count, so Strike % and the other rates don't change) and `runs` (pitches' and events' `runs_scored`; null for games that recorded none, i.e. every field game before today). Policies 34 before and after. Rollback: `supabase/rollback/20261019000000_pitch_count_runs_down.sql`.
  - **App:** the saved game carries the adjustment (+K / +B / −K / −B and the top-bar count adjust); History's game card shows the adjusted pitch count (the delete warning still names the charted pitches).
  - **Game report (`send-session-report/template_game.ts`, not deployed):** Pitches in the header, the tiles and the pitching line use `pitch_count`; an **R** tile beside H and an R column in the pitching line when `runs` isn't null. Runner reasons are not shown (Joel). Reports already sent never change.
  - **Proven:** `supabase/tests/pitch_count_runs.sql` on staging as the staging pitcher, rolled back: a game with +2 → pitches 3, pitch_count 5, runs 4 (1 + 2 + a balk's 1), Strike % unchanged; workload 11 → 16; changing the saved adjustment refused; a game with no runs recorded → runs null, a −10 adjustment floors at 0; a bullpen sending 5 stores 0. The report built from a summary with and without the new fields (Deno): "5 pitches", "4 R" and the R column; an old summary shows 3 and no R. `deno check` passes.
  - **Shipping order:** production migration FIRST (History's load reads `pitch_count_adjust`), then the site, then `supabase functions deploy send-session-report` (the template works either way). Regenerate `supabase/schema/schema.sql` after the production migration.
- **Runs (Joel, follow-up):** every runner who reaches home safe is a run, saved in the existing `runs_scored` columns (pitches and game_events; no database change): a runner dragged home and called safe on a hit / error / walk's runners screen, a runner moved home on the out screen with Advanced / Tagged up / On error, a homer (everyone on plus the batter), a forced run on a walk or HBP, a balk / illegal pitch with a runner on 3B, and the between-pitch runners screen (stolen base, wild pitch and the rest, which already counted). Total shown as **R** beside H in the stat line (phone) and the stat boxes (iPad / laptop). Back takes runs off with their play. Not counted: a runner simply tapped off a base on a hit (drag him home instead). Reports don't show runs yet. Checked: single with 3B home 1, 3-run homer 3, bases-loaded walk 1, balk with 3B 1 (Back 0), sac fly tag-up 1.
- **Pitching change carries the game over (Joel, follow-up):** saving a Live Game remembers the inning, outs, count, runners and opponent on this device (`kb:gameHandoff`). Starting a Live Game for **another pitcher on the same team within 5 minutes** asks **"Continue from where <name> left off?"** (Yes by default, showing e.g. "Inning 4 · 1 out · 2-1 · runners on 1B, 3B"); Yes starts there, No starts fresh; asked once. The inning carries too (Joel listed runners, count and outs; the inning is needed to continue the same game). The reliever's saved `game_outs_recorded` counts only his own outs, and no extra-inning runner question is asked for an inning he took over. Checked: hand-off 1 minute old → question and summary → Yes → inning 4, 1 out, 2-1, 1B + 3B, opponent kept, Set; saving that game wrote a new hand-off.
- **Adjust from the top bar (Joel, follow-up):** tapping Inning, Outs or Count (phone status bar and the iPad / laptop readout) turns the result row into **▲ · the number · ▼** in the backwards-K / B / F cells, and the prompt (phone badge, or the caption line) reads **Adjust Inning / Outs / Balls / Strikes**. Count opens on Balls; **Adjust Strikes / Adjust Balls** switches (or tap Count again), **Done** closes, a chart tap closes it too. The box being adjusted is underlined in gold. It's a correction: no walk, strikeout or third out from here (balls 0-3, strikes 0-2, outs 0-2, inning 1+). Balls and strikes move the pitch count like +B / −B; inning and outs don't. Each tap is its own Back step (`s.manualActs`, device-only). Checked on a phone: balls 0→2, strikes →1, outs →2, inning →2, Back ×5 unwound each step, pitch count 0→3→1; a chart tap closed it; laptop drawn; no page errors.
- **Pitch count follows + / − (Joel, follow-up):** +K / +B add one to the session's pitch count and −K / −B take one off; the charted pitches and Strike% stay as they are. Read from the draft's own +K / +B events (flagged `pitchCountAdj`, device-only) and −K / −B acts, so Back undoes the count too. **Live counter only:** saved sessions, History, reports and the roster's pitch count still count charted pitches (−K / −B aren't saved at all); carrying it into those needs Joel's call and likely a database change. Checked: ball (1) → +K 2 → +B 3 → −B 2 → −K 1 → −B 0 → Back ×5 → 1, no page errors.
- **More: Hit by pitch, Balk (Joel, follow-up):** the More tray adds **Hit by pitch** (tap where it went first; the existing `hbp` result: batter to 1B, only forced runners move, `runners_after` saved, then velocity) and **Balk** (the existing `balk` event: every runner up one, no count change; greyed with the bases empty). Softball shows **Illegal pitch** there instead (the existing ADV illegal pitch: runners up and a ball). Back undoes either. Checked on a phone: 1B + 3B, 1-0 → HBP loads the bases, new batter, `runners_after` 7; Back restores; Balk → runner on 2B (3B scored); Back restores; no page errors.
- **Center-field logo (docs/cf-logo-mown.md, uploaded Oct 19):** Jordan's "Strikeout" mark (home plate cut as a band, the scorebook K inside, the spot) is mown into center field: the field's own two greens cross-cut at 90° and half the stripe width, each half against its own side of the V, a 5% shade, a 10% hairline, the spot a 22% white overlay. Centered at 0.74 of the way to the fence, 0.40 of the fence distance wide, under the fence line, bases, shading and markers; never takes taps. Both sports. The spec's symbol was the 3×3 grid ("design #2") but its heading and demo use design #1, so design #1 is drawn; the field here is upright, so the spec's 45° rotation is dropped. Same drawing added to `send-session-report/diamond.ts` (`CF_LOGO`): **not deployed** -- new game reports get it only when Joel deploys that function; sent reports never change.
- **No red hint on phones (Joel, follow-up):** the small red line over the top of the chart ("Select a pitch type first" and the rest) no longer shows on phones, in bullpens or Live Games. iPad / laptop keep it.
- **Invisible 5×5 on the field (Joel, follow-up):** the same 25 boxes and tap rules, with no box outlines. Foul ground and over the fence now flash as one shape on the field drawing (like IF / OF already did), not box by box.
- **Phone step badge (Joel, follow-up):** on phones the vs RHB / vs LHB pill moves to the left of its strip under the chart, and the step badge sits beside it, running to IP's right edge: **Tap Pitch Intent** (Intent on) → **Tap Pitch Outcome** → **Tap Pitch Result** (then K / B / F / IP). There's no badge during velocity or the extra-inning question. The old "Tap where the pitch is called" / "Now tap where the pitch went" hint rows under the chart are gone (iPad / laptop keep their prompt line).
- Phones no longer show New batter / New inning under the field; Back out of the play first.
- **Evidence:** headless Chrome on the real page, offline with a made-up login. Phone, iPad portrait and iPad landscape: the result buttons are the same width as the chart cells (64 / 60 / 66 px). The click-through checked foul, ball, More, − Strike, Back ×2, New batter + Back, + Ball / − Ball + Back ×2, and In Play → Out → Pop → FOUL → box 1 → Next (`in_play` / out / pop / box 1 / field null), then Back.
- **Open:** Joel to try it on a phone; ship when approved. On shipping, update CLAUDE.md's G5 section (Foul Tip / Foul Out, fly ball auto-outfield and the on-field H/O/E, contact and IF/OF boxes it describes are superseded).

## 2026-10-17 · W1 store reviewer account · **production data**
- **By:** Joel (asked for it; ran phase 2 and the verification update himself, Claude Code's auto mode blocks production writes). No code, database or cache change.
- **Created through the app's own calls** (public sign-up, `ensure_account_setup`, `record_attestation`, `join_team_via_invite`, `set_uniform_number`, `sync_session`):
  - coach `review@knuckleballonline.com` ("App Reviewer"), head of the baseball team **Knuckleball Review**;
  - pitcher `review-pitcher@knuckleballonline.com` ("Sample Pitcher", #21, four pitch types);
  - three sealed bullpens (90 pitches, Oct 8 / 12 / 15).
  - Passwords: on Joel's Mac only, never in the repo.
- **Deviation:** both logins were marked verified with a direct `update profiles set email_verified_at` (Joel, in the SQL editor), not through `verify_email`, because those two addresses don't forward anywhere. Test accounts only. Report-eligible afterwards (`is_pitcher_report_eligible` true).
- **Open:**
  - App access form in Play Console (and later App Store Connect) with these credentials;
  - a Live Game charted by hand with the reviewer login;
  - report emails to these addresses go nowhere unless Cloudflare routing is added.

## 2026-10-17 · Terms agreement box · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `terms-agree-notice` → `main`. **Cache:** v250.
- **Backup first:** `~/knuckleball-backups/2026-10-17-1730-{schema,data}.sql` (34 policies).
- **Database:** the dry run listed only `20261017000000_terms_agreement`; applied before the site push. After: 34 policies; `profiles.terms_agreed_at` (authenticated: SELECT only); `agree_to_terms` SECURITY DEFINER. 29 existing logins (age answered, older terms) will see the box; 0 on 2026-10-17 yet. `supabase/schema/schema.sql` regenerated (also picks up A1 / U14, not regenerated since Oct 8).
- **Open:**
  - who has agreed: `select count(*) from profiles where is_primary and terms_agreed_at is not null`;
  - the Play / Apple data forms stay "Shared: No" until data is licensed.

## 2026-10-17 · Terms agreement box · **staging (database) + branch**
- **Branch:** `terms-agree-notice`. **Cache:** v250. Not shipped.
- **Database (staging):** migration `20261017000000_terms_agreement`:
  - `profiles.terms_agreed_at` (clients read, never write);
  - `agree_to_terms(version)` (SECURITY DEFINER, the caller's primary profile; idempotent, keeps the first time).
  - Policies 34 before and after. Rollback: `supabase/rollback/20261017000000_terms_agreement_down.sql`.
- **App:** existing logins that answered the age question but accepted an older terms version get a one-time box, "We've updated our Privacy Policy and Terms", with **I agree** / Sign out. Like the age box, it's decided on the online load only and never shown over the charting screen. I agree is remembered on the device at once (`kb:termsAgreed:<login>`) and sent to `agree_to_terms` best effort, then retried on later online loads, so nothing waits on the network. New sign-ups already record 2026-10-17 and never see it.
- **Proven:**
  - `supabase/tests/terms_agreement.sql` on staging, as a real login, rolled back: 7/7 (bad version refused; agree stores version and time; a second agree keeps the first time; a direct client write is refused; anon is refused). Nothing left behind.
  - The real new functions in a stub harness: 9/9 (age unanswered → no box; current version → no box; old → box; agreed on the device → no box and resent; online / offline / network error / storage blocked).
  - All tracker scripts pass `node --check`; the box drawn with the real stylesheets at 390 px, baseball and softball.
- **Not run:** a live sign-in on the local staging site (no staging test login on hand).
- **Shipping order matters:** the tracker now reads `terms_agreed_at`. Production must get the migration **before** the site push, or profile loads fail.

## 2026-10-17 · Data licensing policy change · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `policy-data-licensing` → `main`. **Cache:** v249. No database or function change.
- **Policy / terms version 2026-10-17** (Joel approved the wording, Oct 17): Knuckleball LLC may use, license or sell charting data and the statistics built from it, attributed to the player (name, team, sport, level, jersey number, throwing hand), to teams, programs, organizations, scouts and analytics companies, on the same terms to any buyer. Never sold: email addresses, passwords, age brackets, consent records, profile photos, coach notes. Parent-added players (all under-13s) only with the parent's separate agreement (COPPA). Applies to data saved on or after Oct 17, 2026. Deleted data is left out of later licensing.
- **Changed:** `privacy.html` (new section "How we may use and license charting data"; old commitment (b) "We don't sell or share your data" replaced; (a) and (e) reworded), `terms.html` (licence clause), `guardian-consent.html` (licensing sentence replaces "We don't sell or share it"), `TERMS_VERSION` 2026-10-17 in the 7 sign-up / attestation pages.
- **Open:**
  - the policy's "Changes" section promises account holders a notice (email or in-app) for a change that matters; not sent yet, needs Joel's go-ahead;
  - Play / Apple Data safety stay "Shared: No" until data is actually licensed; flip them before the first sale;
  - a lawyer's review before any sale; a parental opt-in flow is needed before any parent-added player's data could be licensed.

## 2026-10-15 · W1 site batch · **production**
- **Shipped by:** Joel ("wording is good, ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `w1-site-changes` → `main` (also carries the W1 report `w1-preconditions`). **Cache:** v248. No database or function change.
- **Live:**
  - the status-bar inset inside the store apps;
  - in-app links to privacy / terms / reports / deletion open in the phone's browser sheet;
  - Share for reports in the apps;
  - `delete-account.html`, the deletion wording approved by Joel, for Google Play's Data safety form: https://knuckleballonline.com/delete-account.html.
- **Open:** the store apps themselves (Joel's Apple / Google enrolment, TestFlight); the iOS link tap is a TestFlight check.

## 2026-10-15 · W1 site batch · **staging (local), branch only**
- **Branch:** `w1-site-changes`. **Cache:** v248. Not shipped.
- **Changes:**
  - `css/standalone.css`: the top inset and the brand strip apply wherever the system reports an inset, so inside the iOS / Android apps too (a browser tab reports 0);
  - an in-app link handler on 13 pages: inside the app, privacy / terms / reports / the deletion page open in the phone's browser sheet (does nothing in a browser);
  - a **Share** button beside "View report", in the app only;
  - new public page `delete-account.html` (Google Play's deletion link; wording mirrors privacy.html, **awaiting Joel's approval**), precached.
- **Proven (app shells against local staging):**
  - iPhone simulator and Android emulator: the page starts below the status bar on the brand strip;
  - Android: the page detects the app, Browser and Share are reachable, a tap on Privacy opens Chrome and the app stays on its page.
- **Not tested on iOS:** the link tap (the simulator can't be tapped from the command line); it uses the same code path, so it's Joel's TestFlight check.

## 2026-10-15 · P2-05 installable app · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `p2-05-pwa-install` → `main` (also carries `docs-u14-reset`). **Cache:** v247. No database or function change (dry run: up to date).
- **Live:** the manifest and iOS tags on all 15 pages; the KB icon, 5 icons and 40 splash images precached; safe areas; the "new version" bar; the install banner **off** (`KB_INSTALL_BANNER = false`).
- **Open (Joel):** iPhone and iPad (Add to Home Screen, icon and name, splash, an airplane-mode cold launch, chart and save a pen, notch / home bar clear, View report opens in a sheet with Done), both iPad orientations, Android (Chrome → Install app). The update bar shows on the next release. His logo later; the banner goes on when he says.

## 2026-10-15 · P2-05 installable app · **staging (local)**
- **Branch:** `p2-05-pwa-install`. **Cache:** v246. No database change. Preconditions and Joel's answers: `plans/p2-05-preconditions.md`.
- **Built:**
  - the manifest and iOS tags on all 15 pages (`viewport-fit=cover` everywhere);
  - the placeholder icon (`assets/app-icon.svg`, a K on brand green) and `scripts/splash.js` → 5 icons + 40 splash images, all exactly sized, all precached (sw.js: 79 files);
  - `css/standalone.css` (safe areas; a brand strip under the status bar);
  - the install banner (Android Install button; iOS how-to, only with an empty outbox), **switched off** until the logo lands;
  - the "new version · Reload" bar (never while charting), with an update check on every return to the app;
  - no pull-to-refresh while charting; installed-only Back links on report, privacy and terms.
- **Proven on this Mac** (Chrome over its DevTools protocol, `http://localhost:8000`):
  - installability errors none, manifest errors none;
  - the worker controls the page; cache `kb-shell-v246` holds 80 entries (40 splash, the manifest);
  - offline, a fresh launch of `start_url` opens (signed out → the cached sign-in page);
  - a version bump while open installs the new worker, deletes the old cache and fires the takeover once → the update bar;
  - the banner and update-bar rules (10 cases) in the real code;
  - standalone screenshots with emulated insets at 390, 375 and iPad 820, both sports.
- **Bug found and fixed:** the insets on `body` lost to the pages' own `body { padding:0 }` (tracker, policy pages); they moved to `:root`.
- **Not run (needs HTTPS):** the iPhone / iPad / Android installs. They're Joel's checks on production right after it ships (his call, Oct 15).
- **Privacy / terms:** the head tags and the installed-only "‹ Back to Knuckleball" link, approved by Joel (Oct 15); no policy wording changed.
- **Icon (v247, Joel):** "KB" from the KNUCKLEBALL wordmark (Black Ops One, white on brand green) stands in until his logo; every icon and splash image re-rendered (0 size mismatches).
- **Waiting on Joel:** his logo later (replace `assets/app-icon.svg`, re-run the script); whether the install banner goes on with KB.

## 2026-10-15 · U14 relative accuracy v2 · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `u14-relative-accuracy` → `main` (also carries `docs-a1-offline`). **Cache:** v245.
- **Backup first:** `~/knuckleball-backups/2026-10-14-2311-{schema,data}.sql`.
- **Database:**
  - checked first: production's `sessions_h1_lock`, `sync_session` and `get_team_leaderboard` were identical to the copies the migration replaces;
  - the dry run listed only `20261015010000_u14_relative_accuracy_v2`; applied;
  - 34 policies before and after; 2 new columns, 3 new checks.
- **Function:** `send-session-report` deployed; `REPORT_SITE_ORIGIN` still unset.
- **Before the reset:** pitches 2,161, checksum `1fa9c386…`.
- **Reset (production, Joel's OK):** list saved first (`plans/u14-evidence/reset-list-production-2026-10-15.md`: 11 pitchers, 33 zones). After the run: 0 zones, 0 switches on; pitches 2,161, checksum `1fa9c386…` unchanged; 208 zone-scored pitches keep their results. Joel tells the 7 pitchers who had zones to mark their new cells.

## 2026-10-15 · U14 relative accuracy v2 · **staging**
- **Branch:** `u14-relative-accuracy`. **Cache:** v244. Spec `plans/u14-relative-accuracy-v2.md`; preconditions and Joel's answers in `plans/u14-preconditions.md`.
- **Database (staging only):** migration `20261015010000_u14_relative_accuracy_v2`:
  - `sessions.ra_on`;
  - `pitches.accuracy_hit_kind` (exact / ra / miss; an RA hit must carry its cells);
  - at most 4 cells per zone (new and changed rows);
  - the H1 lock covers `ra_on`; `sync_session` carries both new columns;
  - the leaderboard counts exact + RA.

  Policies 34 before and after.
- **Reset (staging):** list saved (`plans/u14-evidence/reset-list-staging-2026-10-15.md`, 3 pitchers), then run: 0 zones, 0 switches on, pitches unchanged (367 rows, checksum `fe95b043…` before and after).
- **App:**
  - "Turn on Relative Accuracy?" on the start screen (bullpen; Live Game only with Intent), defaulting to the last answer; an RA on / off pill while charting;
  - the marked cells light up on tap 1 (Live Game too);
  - a one-time note when a pitch type has no cells for that side;
  - tap 2 stores the hit kind; the editor rescores on a type change;
  - one accuracy number on the counter, History and trends;
  - Profile: the switch is gone; the painter always shows, stops at 4, "n of 4".
- **Report (staging):** per-type exact / RA grids inside each batter-side block (pens and Intent games, plus "No batter" for side-less pens); an Accuracy tile and one Accuracy % column for U14 pens; Bullpen to game counts exact + RA; `ra_on` is read from the session row.
- **Proven:**
  - SQL checks, rolled back (`supabase/tests/u14_acceptance.sql`): 4 cells saved, 5 refused on insert and on update, `sync_session` stores `ra_on` and exact / ra / miss, an RA hit without cells is refused, an unknown kind is refused, a saved `ra_on` can't change, the leaderboard counts RA hits (76% → 75% over 85, i.e. 64/85).
  - The real app code (Node sim): start question default No → Yes stored and remembered; exact / ra / miss / target-is-marked → exact; no-cells hint; the editor rescores Fastball → Slider as ra; counter 80%; queued offline, synced with `ra_on` and all hit kinds. The same payload in staging's `sync_session` (rolled back): 4 of 5 = 80%.
  - Old sessions: the stats of all 69 staging sessions are identical before and after; four old reports (pen and game, both sports, one zone-scored) are byte-identical before and after.
  - U14 reports (sessions marked U14 in a copy of the staging data) reconcile: pen 15 exact + 8 RA + 3 miss = 26; Intent game 3 + 5 + 6 = 14; RA-off pen 7 of 19, exact only, no legend.
  - Screens at 390 / 820 / 1180, both sports.
- **Fix (v245, Joel's phone test):** tapping a cell in the painter threw the page back to the top (every tap redrew the whole page). A tap now redraws only the painter; Save / Clear keep the scroll position. Checked with the real code: counter 2 → 3 → 4 of 4, a fifth tap ignored, no full-page redraws.
- **Joel's verification (Oct 15):** passed -- an RA-on bullpen and a Live Game charted on staging, and their reports viewed ("everything worked well").
- **Not yet run:** the reset on production (a fresh list right before it).

## 2026-10-14 · A1 follow-up: "Account closing" roster tag · **production**
- **Shipped by:** Joel ("ship it"); operator `Nathan <joelhauserman@gmail.com>`. Branch `a1-closing-tag` → `main`. **Cache:** v243.
- **Backup first:** `~/knuckleball-backups/2026-10-14-2157-{schema,data}.sql`.
- **Database:** `20261015000000_a1_roster_closing` (dry run listed only it). Verified on production: Cy Young's head coach sees 1 closing pitcher, due 2026-10-22 01:46 UTC; 34 policies.
- **Also carried:** the STATUS line from `docs-a1-phone-check` (Joel's A1 phone check). That branch is superseded and needn't be merged.

## 2026-10-14 · A1 follow-up: "Account closing" roster tag · **staging**
- **Branch:** `a1-closing-tag`. **Cache:** v243.
- **Why:** Joel deleted a test pitcher on production and his coach still saw him on the roster -- correct during the 7-day grace, but nothing said so.
- **Database (staging only):** migration `20261015000000_a1_roster_closing`: `get_roster_closing(team)` returns the closing date only to coaches of that team (a managed player closes with its parent login's date too). Test `supabase/tests/a1_roster_closing.sql` (rolled back): head coach 1 with the right date; another team's coach 0; the pitcher 0; anon refused.
- **App:** "Account closing <date>" under the pitcher's name on the roster, the same style as Unverified; online only, best effort.
- **Also:** the STATUS-only commit 3e84121 on `docs-a1-phone-check` had swept in the staging config (`git commit -a`); fixed by a follow-up commit on that branch (it now differs from main by the STATUS line only). Main and the live site were never affected.

## 2026-10-14 · A1 account deletion + data export · **production**
- **Shipped by:** Joel ("ship it"); operator confirmed `Nathan <joelhauserman@gmail.com>`. **Branch:** `a1-account-deletion` merged to `main` (fast-forward, 12 commits incl. docs dd38dae). **Cache:** v242.
- **Backup first:** `~/knuckleball-backups/2026-10-14-1528-{schema,data}.sql`.
- **Database:** the four A1 migrations `20261014000000`–`0003`. Dry run listed exactly those. `rate_limit_take` on production differed from 0002 only by the two A1 kinds (diffed before applying). After: 34 policies, the daily job `a1-account-deletion` (09:17 UTC), limits 5 deletions / 3 exports a day, 0 scheduled, 0 nameless sessions.
- **Functions:** `delete-account` and `export-account` deployed. **Secrets:** `A1_CRON_SECRET` (a new value, not staging's), plus the Vault values `a1_function_url` / `a1_anon_key` / `a1_cron_secret`. `REPORT_SITE_ORIGIN` still unset.
- **Verified on production:** the job → function chain: 200, 0 due; execute without the secret → 403.
- **Site:** policy pages Version 2026-10-14 (approved by Joel), Profile → Your data, the deletion screens.
- **Open:**
  - ~~Joel's production phone check~~ — done Oct 14: Download my data and the Delete my account screens work on his phone;
  - ~~a before/after RLS matrix comparison~~ — skipped (Joel, Oct 14): A1 changed no policies or grants, and its functions were tested directly;
  - ~~offline phone checks~~ — passed (Joel, Oct 14).

## 2026-10-14 · A1 account deletion + data export · **staging**
- **Branch:** `a1-account-deletion`. **Cache:** v242.
- **Database (staging only):** migrations `20261014000000`–`0003`:
  - the deletion mark on profiles;
  - request / cancel / status (DELETE checked by the server; team heads refused);
  - `a1_purge_profile` (service role only);
  - tombstones with no pitcher (`deleted_account`), coach-charted sessions kept with `logged_by` NULL;
  - the H1 lock's one exception (clear to NULL by the server's own function only);
  - a counts-only audit log; two sending limits (5 deletions, 3 exports a day);
  - pg_cron + pg_net, a daily job at 09:17 UTC, its address / key / secret in Vault.
- **Functions (staging only):** `delete-account` (status / request / cancel / execute) and `export-account` (ZIP, own writer, no dependency). Secret `A1_CRON_SECRET` set on staging.
- **App:** Profile → Your data (Download my data / Delete my account; a parent's player: Delete / Restore this player); the two delete screens; the head-coach block; the scheduled-deletion screen on every online load and return; "Logged by former coach"; offline refuses with a message.
- **Docs:** CLAUDE.md (A1 section, functions, secret), BACKUPS.md (7-day retention + the prune job), the rollback covers all four migrations.
- **Proven on staging:**
  - 21/21 SQL checks (rolled back): the pitcher purge → 32 tombstones, no names, 0 pitches; the coach purge → 10/10 charted sessions kept; the player purge → the parent stays;
  - the cron → function chain: 200, 0 due;
  - execute without the secret → 403; an unsigned status call → 401;
  - the export's real code over staging rows: 43 sessions = the SQL count, 39/39 pitch columns, no secret columns, `unzip -t` clean;
  - policies 34; the RLS matrices run with A1 in place.
- **Joel's phone test:** request → scheduled screen → restore, "worked great". Staging Pitcher was left scheduled for Oct 21 and restored (Joel asked).
- **End to end (Joel's OK):** a throwaway staging login (`joelhauserman+a1test@gmail.com`, one pen, 3 pitches, a note), due now, run by the real cron path:
  - first try: the purge worked, but Auth couldn't load the hand-built login (NULL token columns, a fixture fault), so the login was left with no profile and nothing would retry it, and the completion email had already gone out;
  - **fixed in `delete-account`:** the login is loaded before anything is purged (skipped and left due if it can't be), and the completion email goes only after the login is deleted;
  - guard run: skipped, everything kept, still due;
  - full run: `{"kind":"login","ok":true}`; login, profile, membership, pitches, note and rate-limit rows all gone; the pen is a nameless record (`deleted_account`, 3 pitches); the log has counts only; policies 34.
- **Policy pages:** approved by Joel and committed (Version 2026-10-14, TERMS_VERSION on every sign-up page).
- **Backups:** the prune job is installed and ran (54 files older than 7 days deleted; Oct 8 and Oct 13 kept); daily at 10:00, log `~/knuckleball-backups/prune.log`.
- **Not run:** a before/after RLS matrix comparison (needs the A1 rollback run on staging, refused by the permission check); offline phone checks.
- **Production:** nothing. Needs a backup, the four migrations, both functions, `A1_CRON_SECRET` and the three Vault secrets (Joel's), the policy pages.

## 2026-10-14 · A1 preconditions report (no release)
- **Branch:** `a1-account-deletion`. No code changed.
- **Report:** `plans/a1-preconditions.md`, with 4 escalations for Joel:
  1. Pitcher deletion vs tombstones (`sessions.pitcher_id` CASCADE).
  2. A stub "former account" for coach-charted sessions (`logged_by` / notes / invites are NO ACTION).
  3. Coach notes: delete, per Apple.
  4. The privacy page has no backup sentence and no retention exists; the email-based deletion wording must change.
- **T1:** moved to later (Joel).

## 2026-10-14 · no packet (staging report links) · **staging**
- **Changed:** the staging `REPORT_SITE_ORIGIN` secret: `http://localhost:8080` → `http://192.168.1.15:8000`, the local staging site on Joel's home Wi-Fi. Verified by the secret's SHA-256 fingerprint before and after, and the staging `send-session-report` redeployed so it reads the new value.
- **Effect:** staging report emails now link to an address a phone on that Wi-Fi can open while the local server runs. Before, they pointed to `localhost:8080`, which nothing serves.
- **Production:** untouched. It has no `REPORT_SITE_ORIGIN` (confirmed), so its links stay https://knuckleballonline.com.
- **Docs:** CLAUDE.md and the comments in `send-session-report/index.ts` updated (code unchanged).
- **Open items:** if the Mac's Wi-Fi address changes, update this secret too.

## 2026-10-14 · D3 (corners, spacing, shadows, report sizes) + no clock in Live Games · **production**
- **Branch / cache:** `d3-design-cleanup` fast-forwarded to `main` · `kb-shell-v241` (production was v238). No database change.
- **Edge Function:** `send-session-report` deployed to production (D3 Stage D font sizes; new reports only).
- **What shipped:** the staging entries below.
  - The Live Game clock removed (bullpens keep it).
  - D3 Stage A: every corner on a radius token, 29 dead rules deleted, the phone sheet's 18px top corners.
  - D3 Stage B: every spacing value on the eleven-step scale.
  - D3 Stage C: every shadow on a token.
  - D3 Stage D: new reports' font sizes on the nine steps.
  - The v238 hotfix was already live.
  - Reviewed by Joel on staging before shipping.
- **Frozen reports:** untouched; `rerender-reports` not run or redeployed.
- **Open items:**
  - Joel's production check after two reloads (phone and iPad, both sports; a new report and an old link).
  - The dock-drag / tray-tap feel check from Stage C.
  - Jordan's side: re-sync `docs/design/target/` and `design-tokens.json` to the shipped `css/tokens.css`.

## 2026-10-14 · D3 Stage D (report font sizes) · **staging**
- **Branch:** `d3-design-cleanup` (no page change; `send-session-report` deployed to **staging only**).
- **Built (new reports only):** the spec's 12 rules onto the nine steps.
  - `body` 15 → 16.
  - `.header-meta`, `.type-grid h3`, `.legend-item`, `.data-table`, `.side-stats`, `.side-lists ul`, `.ab-row` 13 → 12.
  - `.type-grid-stats`, `.report-footer` 11.5 → 12.
  - `.brand-mark.small`, `.kb-mix` 11 → 10.
  - Not in the table, same role logic: the header wordmark 22 → 24 (the app's sign-in wordmark size).
- **Checks:**
  - Size census of the templates: 10 / 12 / 14 / 16 / 24 / 32 / 44 only. The charts' SVG-unit labels are unchanged (they scale with the drawing).
  - Four real staging sessions rendered through the real builders, with phone and print previews (pen 4 pages, softball game 8).
  - Three stored reports, pre-D2 viewer vs now: identical below the bar. The one pen-report difference is report.html's own footer line, as before.
  - Frozen reports untouched; `rerender-reports` not run.
- **Open items:** Joel generates a new pen and game report on staging. The production deploy of `send-session-report` and the D3 pages (v241) are Joel's.

## 2026-10-14 · D3 Stage C (shadows) · **staging**
- **Branch / cache:** `d3-design-cleanup` · `kb-shell-v241`. No database or function change.
- **Built:** every `box-shadow` reads tokens (30 rules).
  - The spec's five tokens: `--shadow-segment / -pop / -modal`, `--ring-select / -target`.
  - Its three additions: `--shadow-lift`, `--ring-focus`, `--press`.
  - Named per the preconditions: `--ring-target-strong` (the field's measured 3px selected box), `--ring-drop`, `--ring-pulse`, `--ring-plate` (the v232 dark plates), `--ring-danger` (the bullpen clock), `--ring-halo` (the target dot), `--ring-select-4` (the runner token).
  - `--ring-under` is the underline's geometry, so a pitch-type segment adds its own color at the point of use. A token can't follow a per-element `--seg-accent`, because tokens resolve once at the page root.
- **Folded (small visible changes, as decided):**
  - the info bubble, the coach dock and the account menu → `--shadow-pop`;
  - the dock pill at rest, the runner token and the locked tray → `--shadow-segment`;
  - the dragged runner → `--shadow-lift`;
  - the hidden leaderboard's "me" row 1px → 2px.
- **Checks:**
  - Grep: no literal box-shadow outside `tokens.css`.
  - 114 app states × before / after: 100 identical. The rest were timing (re-shot: identical) or the Live Game field's animation.
  - The runner token compared by eye: the same.
  - The dock pill lifted and the pressed button: identical values.
- **Open items:** the spec's video of the dock drag and a tray tap is Joel's check on his phone. Stage D (report font sizes) is next.

## 2026-10-14 · D3 Stage B (spacing) · **staging**
- **Branch / cache:** `d3-design-cleanup` · `kb-shell-v240`. No database or function change.
- **Built:**
  - `--s-6` added (Option 2: 2 · 4 · 6 · 8 · 12 · 16 · 20 · 24 · 32 · 48 · 64).
  - Every padding / margin / gap literal reads `var(--s-N)` in CSS and inline styles: 572 values. 398 were already on the scale; 174 moved to the nearest step (7 → 8 per the table; ties round down; 60 → 64, 80 → 64, 44 → 48). Negative values use `calc(-1 * var(--s-N))`.
  - Pages: the tracker, `buttons.css`, `components.css`, report.html, privacy / terms (spacing only, no wording) and the sign-in pages.
- **Kept literal, with a `/* geometry: … */` comment:**
  - 42 values in the charting grid, the Live Game field overlays, the batter / home-plate gutters, the velocity strip, the coach dock, the 9-dot icon and the U13 tray's 3px;
  - 9 inside `calc()` / `env()`;
  - three 1px pill paddings.
- **Checks:**
  - Census: zero off-scale spacing outside the exempt list.
  - The phone grid's top and the velocity strip's bottom at 375 / 390, both sports: identical to precondition 4 (bullpen 184 / 690 baseball, 184 / 710 softball; Live Game 184 / 455). 0px movement.
  - Before / after at 320 / 375 / 820 / 1180, both sports, 236 views (app + pages): no new sideways scroll, nothing newly cut off. The three "more lines" flags are baseline artifacts (a roster name, a History date line and the pitch log are each still on one line by eye).
  - The report.html CSP hash still matches; all 32 precached files exist.
- **Deviation:** the tracker was converted in one pass, not four. The measurements and the full check were run on the result, which shows no movement, so the passes weren't needed to localize anything.
- **Open items:** Joel's phone / iPad walk-through. Stage C (shadows) is next.

## 2026-10-14 · no packet (Live Game pitch saved with no type) · **staging**
- **Branch / cache:** `d3-design-cleanup` · `kb-shell-v237`. No database or function change.
- **The bug:** Joel's Oct 12 softball game for Clementine Pugh was refused by sync on every try: `null value in column "type" of relation "pitches"`. It's a bug since G1b, so production too.
  - A Live Game pitch took its type from the *current* selection when the play was recorded, not from the tap.
  - Reloading mid-play (a staging update, or iOS reloading a backgrounded page) and resuming the draft clears the selection. Finishing that play saved a pitch with no type.
- **The fix:**
  - The tap stores the type on the pending pitch, which is saved in the draft.
  - Resume restores the selection from it.
  - Both builders (`recordGameResult`, `commitFieldPlay`) and `g5Commit` use it, and refuse with "Pick this pitch's type, then tap again" rather than ever saving a pitch without one. `g5Commit` checks before it clears the field play.
- **Checked on the real code:**
  - Tap → reload/resume → ball: before, a pitch with type null; after, "FB".
  - An old draft with nothing selected: refused with the hint, play kept; picking DROP and tapping again saves DROP.
- **Open items:**
  - The stuck Oct 12 session itself (Joel's call on how to repair it).
  - Ship this fix to production soon (the bug is live there).

## 2026-10-14 · no packet (show why a session won't sync) · **staging**
- **Branch / cache:** `d3-design-cleanup` · `kb-shell-v236`. No database or function change.
- **Built:** the "N sessions pending sync" banner now lists each refused session's date and the server's reason. It was recorded in the outbox (`lastError`) but only ever shown as "· retrying".
- **Why now:** Joel's Oct 14 softball game for Clementine Pugh (Staging Softball Team) won't sync. Staging has no row for it, and the reason is only on his device.
- **Open items:** Joel reloads twice, taps Sync now and reads the reason; then the actual fix.

## 2026-10-14 · D3 Stage A (corners) · **staging**
- **Branch / cache:** `d3-design-cleanup` (includes `live-game-no-clock`) · `kb-shell-v235`. No database or function change.
- **Built:**
  - Every `border-radius` reads a token. 76 rules:
    - `--radius-control` 12: 29;
    - `--radius-circle`: 15;
    - `--radius-segment` 9: 10;
    - `--radius-pill`: 12;
    - `--radius-cell` 4: 7 (`.zone-grid`, `.g5-face` and `.g5-field` still share one);
    - `--radius-dock` 18: the coach dock;
    - the new `--radius-mark` 2px: chart marks.
  - The phone sheet's top corners at 18px (Joel's choice 7).
  - 29 dead rules deleted (the pre-G5 `.gg-*` grid and scorebook, `.brand-mark`, `.invite-btn`, `.game-panel-undo`, `.position-swipe-*`).
- **Checks:**
  - Grep: no literal `border-radius` outside `tokens.css` except 0.
  - 170 before/after views (app 38 states × 2 sports × 390 / 820 / 1180; 14 pages × 2 sports × 820 / 1180): 68 identical, the rest differ only at corners. Three outliers were screenshot timing (re-shot: 36–337 px), and the Live Game field screens animate as always.
  - The sheet and the menus were checked by eye.
- **Deviations:**
  - `.pitch-count-badge` stays a 12px scoreboard tile (D2 Stage C's later rule), not a circle.
  - `.roster-dot-count` is a pill (an 18px count badge).
- **Open items:** Joel's phone / iPad walk-through. Stage B (spacing) is next.

## 2026-10-14 · no packet (no clock in Live Games) · **staging**
- **Branch / cache:** `live-game-no-clock` · `kb-shell-v234`. No database or function change.
- **Built (Joel, Oct 14):** the ⏱ time-to-home clock is gone from Live Games: the phone status bar, the iPad / laptop bottom-left and the Live Game delivery tray. A game pitch never records a time.
- **Kept:** bullpens keep the clock (baseball; softball never had one). Reports keep their time-to-home lines. The `pitches.time_to_plate` column and every time already recorded are untouched. To bring the clock back to games, revert this commit.
- **Checked:** the clock is on all 12 baseball bullpen screens (390 / 820 / 1180, with the sheet open and closed) and on no Live Game screen in either sport. The phone status bar and the laptop action row look right.
- **Open items:**
  - Joel's check on phone and iPad.
  - D3 Stage B's 7px decision can be revisited, since the Live Game scoreboard now has room.
## 2026-10-14 · hotfix (Live Game pitch saved with no type; show why a session won't sync) · **production**
- **Branch / cache:** `hotfix-pitch-type` (from main `5be0c78`) · `kb-shell-v238`. **Shipped to production Oct 14 (Joel), main `eb2a070`.** No database or function change. Contains ONLY these two fixes; not the Live Game clock removal or D3.
- **Bug (live since G1b):** a Live Game pitch took its type from the selection at the moment the play was recorded. A reload mid-play (iOS reloading a backgrounded page, or an app update) clears the selection, so the pitch saved with type null, and sync refused that session forever (`null value in column "type" of relation "pitches"`). Found on Joel's staging softball game (Oct 12).
- **Fix:**
  - The tap stores the type on the pending pitch (saved in the draft).
  - Resume restores the selection.
  - `recordGameResult`, `commitFieldPlay` and `g5Commit` use it and refuse with "Pick this pitch's type, then tap again" rather than save a pitch without one.
- **Also:** the "pending sync" banner shows each refused session's date and the server's reason (it was recorded but never shown).
- **Checked on production's own code:**
  - Tap → reload/resume → ball: v233 saves type null; the hotfix saves "FB".
  - An old draft with nothing selected: refused with the hint, play kept; picking a type saves it.
- **Open items:** none. Merged back into `d3-design-cleanup`, which already had the same fix. Its one conflicting line keeps D3's no-clock version; D3 is now v239.

## 2026-10-13 · no packet (iPad-portrait perspective squeeze) · **production**
- **Branch / cache:** `d2-broadcast-rebrand` · `kb-shell-v233`. No database or function change.
- **Fixed:** on iPad portrait (501–860 px) the "Behind the catcher / Behind the pitcher" tray now stacks its two choices, as on iPad landscape and laptop. Side by side, they ran into each other in their narrow column (open since D2 Stage B). Checked at 600 and 820 px, bullpen and Live Game, both sports. CSS only; phones and laptops unchanged.
- **Shipped:** to production Oct 13 (Joel), v233.
- **Open items:** Joel's check on an iPad in portrait.

## 2026-10-13 · D2 (Broadcast · Big Shoulders rebrand, Stages A–D; with D1 Stage 1 already live) · **production**
- **Branch / cache:** `d2-broadcast-rebrand` fast-forwarded to `main` · `kb-shell-v232` (production was v227). No database change.
- **Edge Function:** `send-session-report` deployed to production (new reports in the D2 look, with their own `--kr-*` colors and fonts; new pitch palettes).
- **What shipped:** the staging entries below for D2 Stages A, B, C (with the v232 review fixes) and D. Reviewed by Joel on staging before shipping.
  - New colors, both sports.
  - Big Shoulders Display + Archivo, self-hosted.
  - The light sign-in pages under a dark angled header.
  - Flat cards, scoreboard status bars, a dark grid frame.
  - New session reports.
  - Privacy / Terms colors, fonts and wordmark (approved).
- **Frozen reports:** untouched; `rerender-reports` was not run or redeployed.
- **Open items:**
  - Joel's check on production after two reloads (phone and iPad, both sports): sign-in, charting, a new report, an old report link.
  - The iPad-portrait perspective tray squeeze.

## 2026-10-13 · D2 Stage D (new session reports) · **staging**
- **Branch:** `d2-broadcast-rebrand` (no page or cache change; `send-session-report` deployed to **staging only**).
- **Built:**
  - New reports carry their own colors and fonts (`--kr-*` variables per sport, in the file), so a later site change can't restyle a sent report. The softball hex swap is retired.
  - Brand band with the wordmark, slanted sport tag and the name in Big Shoulders caps; Big Shoulders headings and tile numbers; Archivo text; the D2 colors; chart text in Archivo with readable axis labels.
  - CLAUDE.md: the S1 byte-identical line and landmine 4 updated.
- **Checks:**
  - Four real staging sessions (pen and game, both sports) rendered through the real builders and report.html's path, with print previews.
  - Three stored staging reports render pixel-identical below the viewer bar, before vs after.
  - Each report's pitch colors are its sport's. Evidence: `plans/d2-stage-d.md`.
- **Open items:**
  - Joel generates a new pen and game report on staging (both sports) and opens an old link.
  - The production deploy of `send-session-report` is Joel's.
  - The whole D2 branch still to ship to production (pages v232 + this function).

## 2026-10-13 · D2 Stage C (components and pages) · **staging**
- **Branch / cache:** `d2-broadcast-rebrand` · `kb-shell-v232` (v232: Joel's review fixes -- a solid dark backing behind the chart's Reset / Next pitch and velocity rows so the grid lines never show across them, and a dark plate behind the sign-in pages' main button). No database or function change.
- **Built:**
  - `css/components.css` (slanted tag, badge, banner, flat card, the sign-in and landing looks).
  - All 10 sign-in pages plus index in the light look: a dark angled header with wordmark, tagline, slanted tag and a 44px title whose last word is gold / pink. No page CSS left.
  - D1's dark scope deleted.
  - App: flat cards; the brand strip with a slanted role tag; the phone status bars as a scoreboard (Big Shoulders numbers over labels); a dark strike-zone frame; 44px inputs; one Next Pitch component (two dead classes deleted).
  - Privacy / Terms show the KNUCKLEBALL wordmark (approved).
- **Deviations:** the Live Game scoreboard says "INN" under 400px so it fits with Windup and the clock. No title periods. Home has no section labels to tag. Evidence: `plans/d2-stage-c.md`.
- **Open items:**
  - Joel's phone and iPad walk-through (both sports, sign-in pages included).
  - The airplane-mode open.
  - The iPad-portrait perspective tray squeeze.

## 2026-10-13 · D2 Stage B (fonts and type) · **staging**
- **Branch / cache:** `d2-broadcast-rebrand` · `kb-shell-v230`. No database or function change.
- **Built:**
  - Big Shoulders Display (headings, names, big numbers) and Archivo (everything else) self-hosted and precached. Teko, IBM Plex Sans and IBM Plex Mono removed (fonts on a device: 412 KB → 241 KB).
  - The spec's face mapping on every page, report.html's shell included.
  - Exactly the nine sizes on every page.
  - Uppercase labels: Archivo 700, 0.1em, 90% width.
  - The 320 px Live Game status bar has room to spare.
- **Deviations:** the field captions keep tight spacing (they sit in fixed boxes). The legal pages' band wordmark is Big Shoulders caps until Stage C gives it Black Ops One. Evidence: `plans/d2-stage-b.md`.
- **Open items:**
  - Joel's phone and iPad walk-through (both sports), with an airplane-mode open after one online load.
  - An existing iPad-portrait squeeze in the bullpen perspective tray (it was cut off before; now the two labels touch).

## 2026-10-13 · D2 Stage A (colors) · **staging**
- **Branch / cache:** `d2-broadcast-rebrand` · `kb-shell-v229`. No database change. `send-session-report` deployed to **staging only** (new pitch palettes).
- **Built:**
  - `css/tokens.css` takes the Broadcast values for both sports (D1's names), plus the target's new names (`--brand-*`, `--on-accent`, `--on-danger`, `--flash-fg`, `--focus`, `--duration-*`, `--ease-*`, `--t-*`, `--s-*`, `--radius-segment`, `--ring-*`, `--shadow-segment/pop`, `--cut`, `--dock-pill`) and fixed per-sport colors (`--bb-*` / `--sb-*`) for the account chips and the "Which sport?" cards.
  - Softball's own button and chooser colors are gone (they follow `--accent` / `--brand-bg`); one gold (`--accent-game` = `--accent`).
  - The dark sign-in pages take the new brand colors until Stage C (decision 1).
  - Pitch palettes changed in the tracker, `helpers.ts` and `--pitch-N` together. `.githooks/pre-push` now checks all three on every push (decision 8; tested pass and reject).
  - Theme literals → tokens: warning tints, the dock, the notice backdrop and shadow, field pick/shade tints, the Live Game panel labels, the account chips, the medal stars, the relative-accuracy tag (`--brand-mid`), info notes, badges; report.html's top-bar rule and footer.
  - The throws tag and the "logged by coach" tag use `--accent-ink` (decision 3).
- **Deviations:**
  - **`readableTextOn()` was restored, not deleted (decision 7 reversed).** The preconditions report said it had no callers, but the filled `.pitch-chip` labels (pitcher header, profile) have always had fixed ink text. It now picks ink or white per color with each sport's real ink, and both chip builders call it.
  - Dark sign-in values I chose (the target has no dark scope): card-2 `#113726` / `#1A426E`, error red `#FF7A6E` (6.1:1 on the card; the light red is 2.7:1 there), softball faint text `#9FB2C6` (5.8:1).
  - The one-time notices' backdrop is now `--scrim` (the sport's dark), not Oct 2's navy, per the approved mapping. CLAUDE.md line updated.
- **Acceptance:**
  - **Grep:** no old theme hex in any app page outside the field art.
  - **Left by rule:** privacy.html / terms.html (need Joel's written approval), the report code (Stage D) and docs/.
  - **Palette check:** passes.
  - **Screenshots:** 114 app screens (38 states × 390 / 820 / 1180) + 14 pages × 2 sports × 3 widths.
  - **Contrast pairs:** see plans/d2-stage-a.md.
- **Joel's follow-ups (Oct 13):**
  - **(b)** Softball pitch slots 6–8 darkened just enough for white chip labels: `#8E6CFF`→`#7A53FF`, `#D2553F`→`#CD4730`, `#7D8794`→`#6C7684` (4.6:1). All 16 chip labels now pass AA. Changed in the tracker, `helpers.ts` and tokens; the palette check passes; staging function redeployed.
  - **privacy.html / terms.html** moved onto the tokens (colors only, wording unchanged), with Joel's approval. Their wordmark and fonts follow in Stages B/C.
- **Open items:** Joel's phone/iPad walk-through, both sports.

## 2026-10-13 · D1 Stage 1 (design tokens) · **production**
- **Branch / cache:** `d1-design-standardization` (stacked on `live-game-oct12`) · `kb-shell-v227`. No database change.
- **Built:**
  - New `css/tokens.css`: Jordan's `docs/design/css-variables.css` made loadable, with the spec's rename map. Every color is named by its job, not its color (`--amber` → `--accent`, `--field-dark` → `--ink` / `--brand-bg`, `--chalk` → `--on-dark`, `--red` → `--danger`, `--clay` → `--warning`, `--kind-btn` → `--chooser`, gold/silver/bronze → `--rank-1/2/3`, `--gg-gold` / `--game-gold` → `--accent-game`). It has four scopes: light, softball, the sign-in pages' dark look (`html[data-theme="dark"]`), and dark + softball. It also adds `--success`, `--strike`, `--ball` (were literals), `--pitch-1..8` and `--motion-fast` / `--motion-spring` (zero under reduced motion).
  - All 15 pages and `report.html` load it. The pages' own color blocks and `buttons.css`'s token block are deleted. The 11 sign-in pages carry `data-theme="dark"`. `sw.js` precaches it.
- **Acceptance:**
  - **Pixels:** 170 before/after screenshots (114 app screens, both sports at 375/390/1180, plus 14 pages × 2 sports × 500/1180, with every hidden step shown). 153 are identical. The other 17 are explained:
    - 14 animated screens differ just as much when the same code is shot twice;
    - 1 is the text cursor blinking;
    - 2 come from the test forcing softball onto the report viewer, which never has a sport (its real baseline is identical).
  - **Old names:** none left outside the frozen-report code (grep).
  - **Pitch colors:** `--pitch-N` equal `SPORTS[sport].palette` and `helpers.ts` in order, both sports.
  - **Other checks:** report.html's CSP hash still matches; all 27 precached files exist; the privacy/terms wording is unchanged (only variable names).
- **Deviations:** none in values. Radii, spacing and shadows are listed in tokens.css as Jordan's inventories but not yet used (per the spec, Stages 2/3). `--on-dark-line` replaces `--border-on-dark` in the report viewer only (one use).
- **Shipped:** to production Oct 13 (Joel), right after v226. No database or function change.
- **Open items:** Joel's offline check (P1-01 1–3) on a device. D1 Stages 2 and 3 are superseded: they're built as D2 Stages B and C (`plans/d2-broadcast-rebrand.md`).


## 2026-10-13 · live-game-oct12 (Oct 9–13 staging work) · **production**
- **Branch / cache:** `live-game-oct12` merged to `main` · `kb-shell-v226` (production was v195).
- **Database:** migration `20261012000000_live_game_intent` applied to production after a fresh backup (`~/knuckleball-backups/2026-10-13-1405-*`). It loosens `pitches_target_matches_kind` so a game pitch may carry a target (Intent); no rows touched. Rollback: `supabase/rollback/20261012000000_live_game_intent_down.sql`.
- **Edge Function:** `send-session-report` deployed to production (game reports list stolen bases, caught stealing, pickoffs, wild pitches, passed balls and other runner moves under "Other events").
- **What shipped:** every staging entry below from Oct 9 to Oct 13 on this branch:
  - U13 buttons and the draggable bottom menu;
  - the leaderboard hidden for both sports;
  - Live Game: big K / backwards K / B / F / IP letters under the chart; the chart flips only on In Play / Foul Out / runner questions; runner moves between pitches (drag or tap, Safe/Out, Why); a dragged runner held until answered; outs shown at once; Next blocked until the batter is placed on a hit or error; the softball ponytail;
  - start questions (radar gun, relative accuracy, opponent quick-picks, Intent);
  - the Home screen with Joel's tile drawings;
  - bold charting prompts;
  - the velocity bar alignment and mouse drag.

  Reviewed by Joel on staging (phone and iPad) before shipping.
- **Open items:** Joel's check on production after two reloads (phone and iPad); P1-01 offline checks; U13 4b (iPhone video of the bottom menu).

## 2026-10-13 · no packet (velocity bar: window alignment, mouse drag) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v226`. No database change.
- **Fixed:** the Live Game in-chart velocity bar's center window (gold; softball pink) ran a few px past the right edge of its square. It was positioned from the whole bar; now it sits on the strip's own box, exactly one square inside the strip's border. Checked zoomed at 390 px.
- **Built:**
  - A mouse can drag every velocity strip (bullpen and Live Game): grab cursor; the strip follows, then settles on the nearest square (smooth, with a backstop that always ends on a square).
  - In a Live Game that settle picks the speed, like a swipe. A drag is never also a click on a speed.
  - Finger swiping on phones and iPads was already native scrolling and is unchanged.
- **Open items:** Joel's check on laptop (drag) and phone (alignment).

## 2026-10-13 · no packet (a dragged runner holds his new base) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v225`. No database change.
- **Built:** a runner dropped on a new base (or home) stays locked there, outlined and gently pulsing, with his old base shown empty, until "Safe or out?" (and, between pitches, "Why?") is answered:
  - **Safe:** fills that base.
  - **Out:** removes him.
  - **Cancel:** puts him back.

  This covers the runners question after a play (the batter dragged from home too) and moves between pitches. The status-bar diamond keeps the official bases until it's answered.
- **Open items:** Joel's check on phone and iPad.

## 2026-10-13 · no packet (bold charting prompts) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v224`. No database change.
- **Built:** the charting prompt under the chart ("Tap where you're aiming", "Now tap where it actually landed", "What happened?", the field-step questions) is now 16 px, heavy, dark text on a pill tinted in the sport's accent, centered (was 10 px pale capitals). The same applies to the accuracy-zone editor's caption. The runner and extra-inning questions and the phone Intent hints are 16 px heavy too.
- **Deviations / choices:** the phone Live Game still has no caption line under the chart (Joel, Oct 13: fine without it).
- **Open items:** Joel's check.

## 2026-10-12 · no packet (outs show the moment they're called) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v223`. No database change.
- **Built:** the Live Game status line ("1 OUT", and the iPad/laptop Outs box) counts an out as soon as it's called, never more than three:
  - a runner dragged or tapped and called Out (on the runners question after a play, and between pitches before "why");
  - the batter's O;
  - + Out.

  Before, the count moved only when Next saved the play. Display only: what's saved, and when, is unchanged.
- **Open items:** Joel's check on phone.

## 2026-10-12 · no packet (Live Game Intent) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v222`. **Database:** `supabase/migrations/20261012000000_live_game_intent.sql` (rollback `supabase/rollback/20261012000000_live_game_intent_down.sql`) was **applied to staging on Oct 12 (Joel's OK)**: the dry run listed only this migration, and the rule read back from staging allows a game target (both fields or neither). Production still has the old rule (read back, untouched).
- **Built:**
  - The Live Game start screen asks "Turn on Intent?" (default No). Its **?** shows "For use with Pitchcom, Game Day Watches, GoRout, etc..." on mouse hover, or as a line under the question when tapped.
  - With Intent on, tap 1 marks the called spot (the bullpen's target dot). Tap 2 marks where it went: that box flashes a translucent dark color with a ball on it (yellow for softball), and K / backwards K / B / F / IP appear under the chart; everything after is unchanged.
  - Prompts: "Tap where the pitch is called" / "Now tap where the pitch went", plus a Reset target button.
  - The called spot is saved on the pitch (`target_row` / `target_col`), in the catcher frame like the actual spot.
  - With Intent off, nothing changes (no target saved).
- **Why the migration:** G1's `pitches_target_matches_kind` forbade any target on a game pitch. The new rule lets a game pitch have both target fields or neither (strictly looser; no data touched).
- **Checked:** the leaderboard function counts bullpens only, and the game report doesn't score accuracy, so Intent targets don't leak into any accuracy number.
- **Open items:** Joel's phone/iPad check (chart an Intent game; confirm it syncs and the pitches carry the called spot). Then production with the rest of the branch: fresh backup first, then the migration, then the app. Not built yet: using the called spot anywhere (e.g. game accuracy / miss distance in reports).

## 2026-10-12 · no packet (roster tap scrolls to the top) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v221`. No database change. The live site is still v195.
- **Built:** tapping a pitcher anywhere in the roster, however far down it's scrolled, smoothly scrolls the page back to the top (his name and the Home tiles), on every screen size. It scrolls once on the tap and again after his page draws. It goes through the dock's scroll helper, so the phone dock doesn't hide.
- **Open items:** Joel's check on iPad.

## 2026-10-12 · no packet (Home screen) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v220`. No database change. The live site is still v195.
- **Built:** after login (and after picking a pitcher) the app opens on **Home**, not on "What will we be charting today?".
  - Under the photo and name:
    - **Top row:** Charting (clipboard → the chooser, or "Resume" with a session in progress) and History (rising graph) as two big tiles, each about twice the area of a small one (v213).
    - **Second row:** three small tiles: Armcare (arm) and Mental Game (brain), both "Coming soon" and going nowhere, and Profile (gear → your own profile to edit).
  - On iPad/laptop (v216, from Joel's laptop mock-up) the tiles fill the whole area beside the roster: Charting and History split the top row (5:3 tiles, 32 px labels, 64 px icons); Armcare / Mental Game / Profile split the next into thirds (about square, 24 px labels, 48 px icons). **On phones every tile is the screen's width, one under the other, all the same size** (v215: 128 px tall, 44 px icon over a 20 px label -- a bit bigger than v214's Charting).
  - The tab row gains a **Home** tab, and the coach dock's Home goes to Home.
- **Deviations / choices:**
  - Tile icons: v217 drew a flexed arm, a brain with radiating lines and a solid gear in the style of Joel's examples (those were likely stock clip-art from Downloads, so not copied). v218: Armcare and Mental Game use **Joel's own drawings** instead. He uploaded `vendor/brain-arm.png` to GitHub (`bd2a2a8`, on `main`); it was split into `vendor/icons/arm.png` and `vendor/icons/brain.png` (256 px, transparent, ~40–50 KB each), shown as masks filled with the tile's color and precached. v219: Charting, History and Profile use his drawings too (`vendor/clipboard-graph-gear.png`, `12b73af` on `main`, split into `vendor/icons/clipboard.png`, `graph.png`, `gear.png`; near-white made transparent), so all five tiles use Joel's art. v220: Charting's icon is his `vendor/scatter.png` instead (`2125e2a` on `main`: a clipboard holding a 5×5 pitch chart with dots), saved as `vendor/icons/scatter.png`; the clipboard-only icon was removed. The coach dock keeps its own line icons.
  - Picking a roster name opens Home too (a red-dot name still opens History).
  - An archived team's Charting tile is greyed ("Archived team").
  - Switching teams from the team drop-down still lands on History.
- **Open items:** Joel's check on phone and iPad.

## 2026-10-12 · no packet (session start questions, bigger mode buttons) · **staging**
- **Branch / cache:** `live-game-oct12` · `kb-shell-v211`. No database change. The live site is still v195.
- **Built:**
  - Bullpen / Live Game buttons are bigger: 24 px type, 72 px tall, a size variant of the tray.
  - After picking, the start questions:
    - "Will you be using a radar gun today?" (default from the profile).
    - Bullpen only: "Would you like to use relative accuracy?" No turns it off for this pen; Yes scores against the zones painted in the profile.
    - Live Game: an optional opponent box with a drop-down of saved opponents.
  - The answers belong to the session (they never change the profile). A radar answer holds for the whole session.
  - Opponents are saved on the device per team, newest first; when online the list is refreshed from the team's saved games. Every opponent box (start, phone sheet, iPad/laptop) offers the same list.
- **Deviations / choices:**
  - Relative accuracy isn't asked for Live Game (no target there, so accuracy isn't scored).
  - The opponent list uses the browser's own type-ahead (`datalist`; iOS Safari 12.2+).
- **Open items:** Joel's check on phone and iPad.

## 2026-10-12 · no packet (Live Game: results under the chart, runner moves, ponytail) · **staging**
- **Branch / cache:** `live-game-oct12` (on top of `u13-segmented-buttons`) · `kb-shell-v210` (v210: the runner-move Why buttons wrap, two to a row on phones; v209: on a hit or an error the field can't turn back over until the batter is placed; v207: the Live Game status bar stays on one line at 320/375/390; v204/v206/v208: the ponytail attached to the back of the helmet, tip curling up, a little space above the shoulder; v205: the result letters at 32 px with no words under them -- screen readers still hear each word). `send-session-report` deployed to staging only. No database change: every event type was already allowed. The live site is still v195.
- **Built** (from Joel's Oct 12 list and his answers):
  1. Softball batter ponytail (mirrors with the figure); baseball unchanged.
  2. What happened as big letters (no words): K swing, backwards K looking, B, F, IP.
  3. Those buttons sit under the 5×5 with the tapped spot marked; Foul asks tip or out there too.
  4. Only In Play, a Foul Out (to pick where it was caught), the runners question after a walk, and a runner move flip to the field.
  5. Between pitches the status-bar diamond opens the field: drag a runner to a base or home, or tap runner then base. "Safe or out?" then "Why?":
     - safe: stolen base / wild pitch / passed ball / balk (softball: illegal pitch, via its existing ball-added save) / other;
     - out: caught stealing / pickoff / other.
  6. Dragging also works on the runners question after a play, including the batter from home; Safe or Out with no "why". Taps still work.
  7. On a hit or error, Next stays greyed out until the batter is put on a base (tapped, or dragged from home and called safe). Joel asked for hits; errors are included because the batter reaches there too.
  8. The game report's Other events lists stolen bases, caught stealing, pickoffs, wild pitches, passed balls and other runner moves.
- **Deviations / choices:**
  - A balk moves every runner up (the rule), whichever runner was dragged.
  - The field stays up after a runner move for the next one (Done to leave) and closes itself when the bases empty.
  - The ponytail shows wherever the silhouette shows (iPad/laptop and the zone editor). Phones show the vs RHB pill, not the figure.
- **Open items:** Joel's phone/iPad check (both sports): a pitch through every result, a foul out, a walk, a steal, a caught stealing, and a drag on the runners question; then a game report from staging showing the runner moves.

## 2026-10-10 · U13 (+ spec update `-2`) · **staging**
- **Branch / commit / cache:** `u13-segmented-buttons` · `61102f9` · `kb-shell-v202`. The live site is still v195.
- **Spec:** `plans/u13-segmented-buttons.md` + `plans/u13-segmented-buttons-2.md`; report `plans/u13-preconditions.md` (Joel's answers A–G); evidence `plans/u13-evidence.md`.
- **Built:**
  - Every button in the segmented style, with one shared `buttons.css` on every page (precached). Its tokens come from each sport's current colors, so no color changed.
  - `segTray()` trays for every pick-one group: a 150 ms sliding white segment, arrow keys, `aria-pressed`.
  - The pitch-type strip and pitch types as trays (type-color dot, selected underline in the type's color, colors generated from the palette).
  - One `btn-danger` class (20 buttons, zero inline red) and 44 px targets.
  - The bottom menu (coach dock) as the one draggable tray: spring, hold 150 ms to lift, drag follows the finger, release switches once.
  - A locked tray reads as locked.
  - Also on this branch, by Joel's requests: the G5 chart flip at 325 ms (was 650), and the leaderboard hidden for baseball too (`hasLeaderboard: false`, nothing deleted).
- **Deviations from the packet:**
  - Type is 16 px on buttons and 14 px in trays (the spec says 15), to keep the Oct 9 eight-size scale.
  - Three arrows stay narrower than 44 px (phone pitch-strip ‹ ›, phone bullpen velocity ‹ ›, in-chart velocity ‹ ›). At 44 px wide the phone pen would show about 2 pitch types instead of 3½; escalated.
  - Next pitch's two golds are unified to the theme primary.
  - On iPad/laptop, Windup|Set and None|RHB|LHB are trays (decision A); phones keep the single buttons.
  - A quick sideways slide on the bottom menu picks the segment up without the hold (the spec doesn't cover this case).
  - The v197 slide-on-every-tray was removed per spec `-2`.
- **Open items:**
  - Joel's device checks (bullpen, Live Game, History, Profile; phone + iPad; both sports).
  - Acceptance 4b: an iPhone video of the bottom menu.
  - P1-01 offline checks 1–3.
  - Joel's call on the narrow arrows and 15 vs 16 px.
  - When shipping: merge `main` (it has the spec `-2` upload) and run the pre-push checks.
  - If the leaderboard stays off, the privacy and guardian pages' leaderboard sentence needs Joel's approved rewording.

## 2026-10-09 · no packet (type scale) · **production**
- **Branch / commit / cache:** `type-scale-8` · `016d72d` · `kb-shell-v195`.
- **Built:** the tracker's 30 font sizes folded into 8 (10/12/14/16/20/24/32/44).
- **Deviations:** the phone status bar and ADV caption use 16 (not 20) so the status bar stays on one line.
- **Open:** the other pages (landing, sign-in, join) still use their own 9–12 sizes each.

## 2026-10-09 · no packet (coach dock, phone roster) · **production**
- **Branch / commit / cache:** `coach-mobile-dock` · `d9e81fd` · `kb-shell-v193`; then `roster-full-list` · `b939869` · `kb-shell-v194`.
- **Built:**
  - Coach phone dock: Home / Charts / Roster / Profile, translucent, hides scrolling down, glide pill.
  - The phone roster stays rolled up until Roster is tapped, and then opens the whole list.
- **Deviations:** none. **Open:** none.

## 2026-10-08 · no packet (wordmark) · **production**
- **Commit / cache:** `42c85f4` · `kb-shell-v189`; the Noto files were removed in `f73aad8`.
- **Built:** KNUCKLEBALL in self-hosted Black Ops One on every page, no diamond or period.
- **Open:** `privacy.html` / `terms.html` still show the old wordmark (a change there needs Joel's approval).

## 2026-10-08 · no packet (History cards) · **production**
- **Commit / cache:** `925d497` · `kb-shell-v188` (v185–v188).
- **Built:** History cards show the report's first chart (pitcher's view, dots by type, grey ring, cream zone) over a drawn home plate; games get a per-type table.

## 2026-10-08 · G5 Live Game on the field · **production**
- **Commit / cache:** `25290c2` · `kb-shell-v184`, after backup 2026-10-08-1527.
- **Migrations:** `20261007000000_g5_spray_box`, `20261008000000_g5_spray_field`; report functions deployed; schema dump `e714125`.
- **Built:** see CLAUDE.md "Live Game on the field" and `plans/g5-evidence.md`.
- **Deviations:** many, by Joel's later decisions, all recorded in CLAUDE.md. Where they differ from `plans/g5-live-game-diamond.md`, CLAUDE.md wins.
- **Open:** Joel's production phone check; P1-01 offline checks 1–3 on the G5 build.

## 2026-10-06 · U12 pitcher's-view reports · **production**
- **Commit / cache:** `9834627` (U12 complete) · `kb-shell-v153`.
- **Built:** pitcher's-view report and History grids; `from_rows.ts`; the operator-only `rerender-reports`; the Cairn re-render 23 of 23 (originals in `reports-archive/2026-10-06/`).
- **Open:** none (the phone and offline checks passed Oct 6).

## Earlier releases (Aug 14 – Oct 6, 2026)

Rebuilt from git history on Oct 10, 2026, so each entry is shorter than a live one:
- **Production:** everything below is on `main`, so on the live site. `supabase migration list` on Oct 6 showed every migration through then applied on production.
- **Final commit and cache version:** each entry gives the packet's last commit and the `CACHE_VERSION` at that commit.
- **Deviations:** only those that git, `plans/*-evidence.md` or CLAUDE.md recorded.
- **What's current:** CLAUDE.md holds the up-to-date rules for each feature.

- **2026-10-06 · R4 cross-team visibility** · `e1a261e` · v152 · migration `r4_cross_team`.
  - Coaches of every non-archived team a pitcher is on read his sessions since he joined; the recording team keeps notes, reports and delete.
  - Workload line = last time out + last 7 days.
  - Reports stay per team (v152).
  - *Deviation:* replaces the never-built "summary-only" rule. Evidence `plans/r4-evidence.md`.
- **2026-10-05 · P1-09 rename / archive / restore / delete a team** · `e905429` · v148 · migration `p1_09_teams`.
  - Shipped after backup 2026-10-05-1401.
  - Teams are written only through functions (teams hotfix).
  - Joel's phone and offline checks passed.
- **2026-10-05 · H1 hardening (absorbs SC2)** · `3a002f8` · v145 · migrations `h1_saved_lock`, `h1_rate_limits`.
  - Saved sessions are locked; one atomic `sync_session` with a seal; deletion only via `delete_session`.
  - Sending limits with a daily circuit breaker.
  - *Open:* close the grace path no earlier than Oct 19.
  - Evidence `plans/h1-evidence.md`.
- **2026-10-03 · P1-10 age attestation, guardian approval, policy pages** · `ae1dacd` · v144 · migration `p1_10_attestation`.
  - The report gate is now verified + on a team + adult or guardian approval (Joel's option a).
  - Self-hosted fonts and supabase-js.
  - privacy/terms approved by Joel (Version 2026-10-03b; "Your coaches" wording 2026-10-05).
  - All 14 checks evidenced (`plans/p1-10-evidence.md`).
- **2026-10-02 · S4 profiles (Stage A) and parent accounts + players (Stage B)** · `009d15a` · v142.
  - Migrations `s4a_profiles`, `rls_holes`, `s4b_players`; shipped after backup 2026-10-02-1135.
  - Change Email shipped the same day (`20261002070000_email_change`).
  - Two pre-existing RLS holes were fixed.
- **2026-10-01 · G3 Live Game cleanup** · `8f151c5` · v134 · migration `g3_live_game_cleanup`.
  - Departed-pitcher filing rule; `tiebreak_runner` / `illegal_pitch` events; `teams.level`.
- **2026-10-01 · S3 coaches' notes** · `59557e9` · v132 · migrations `s3_session_notes`, `s3_session_notes_no_update`.
- **2026-10-01 · S1 sports foundation + S2 softball Live Game** · `70f6ff4` · v129 · migration `s1_sport`.
  - Sport on every profile, team and session; softball theme; no leaderboard or Set/Windup for softball.
  - Softball field; Illegal pitch instead of Balk.
- **2026-10-01 · G1b-r5 phone and G1b-r6 iPad/laptop session layouts** · `131e315` (v119) and `ea239d0` (v123).
  - *Deviation:* iPad portrait stays stacked (Joel's option B).
- **2026-10-01 · G1b Live Game ball in play (r1–r6)** · `80ba9d8` · v125 · migrations `g1b_ball_in_play_field`, `g1b_r_scorebook_revision`.
  - *Deviations:* r2 replaced the field picture with scorebook cells (patent concern); r3's in-grid entry was later replaced by G5; r4 was deleted.
- **2026-09-30 · U11** (time to home, per-type location grids, phone roster roll-up) · `90a8064` · v95 · migration `u11_time_to_plate`.
- **2026-09-30 · U10** (Back button, radar default Yes, coach notices, headshots, roster/session dots) · `e142f47` · v94 · 5 migrations (`u10_*`).
- **2026-09-28 · G2 Live Game reports** · `22e88ca` · v79 · migrations `g2_live_game_reports`, `g2_foul_tip_strike_fix`.
- **2026-09-24 · R6 coaching staffs** (assistants, multi-team coaches, team admin in the coach profile) · `0b8edd9` · v64 · 4 migrations (`r6_*`).
- **2026-09-24 · G1 Live Game charting** (Bullpen vs Live Game chooser, setup modal) · `a5843b4` · v63 · migrations `g1_live_game_charting`, `g1_leaderboard_bullpen_only`.
- **2026-09-23 · U9 pitcher setup + radar-gun preference** · `ccc9ed7` · v56 · migration `u9_pitcher_setup_and_radar_gun`.
- **2026-09-22 · U4 / U4b HTML reports replace PDF** · `77e46fe` · v53 · migrations `u4_reports_storage`, `u4b_report_eligibility_gate`.
  - Frozen report at an unguessable link; the coach must be verified.
  - *Deviation:* U4 was paused first, then revived as U4b.
- **2026-09-21 · U8 team leaderboard** · `cd3cd1f` · v47 · migration `u8_team_leaderboard`.
  - *Note:* hidden again on staging, Oct 10 (U13 entry above).
- **2026-09-21 · U7 Profile tab + per-pitch accuracy zones** · `c9b993f` · v42 · migrations `u7_profile_lockdown_and_coach_edit`, `u7_accuracy_zones`.
- **2026-09-21 · U6 velocity strip** (replaces the slider) · `48f48bb`.
- **2026-09-20 · R0 invite links + deferred email verification** · `19ef098` · v32 · 6 migrations (`r0_*`).
  - Invite links replace email invites; custom verification; roster removal confirm + notice.
- **2026-09-09 · U2a batter side** (tappable silhouette, stored on every pitch) · `7b0697e` · v22 · migration `batter_side`.
  - *Deviation:* U2's 7×7 grid never shipped (`GRID_SIZE = 5`).
- **2026-09-09 · U5b / D8 zone numbering protocol** · `6298c50` · v19.
- **2026-09-08 · U5 charting perspective** · `7a3bcbf` · v18 · migration `charting_perspective`.
- **2026-09-08 · U1 iPad grid fix, bigger tap targets, home plate** · `5201104` · v9.
- **2026-08-28 – 09-25 · P1-15 delete a saved session with a tombstone** · `594c714` · v66 · migrations `session_soft_delete_tombstone`, `p1_15_fix_delete_session`.
- **2026-08-28 · P1-05 in-session pitch correction** · `06617d2` · v7.
  - *Deviation:* part 2 (post-hoc editing) was built and deliberately reverted. Saved sessions are immutable; never rebuild it.
- **2026-08-28 · P1-03 invite edge cases** · `65e9664` · v5. **P1-02 forgot password** · `8861052` · v4. **P1-13 instant offline startup** · `debb35c` · v3.
- **2026-08-27 · P1-12 server-side account setup** · `46d99ed` · migration `account_setup_server_side`. **P1-01 offline outbox + stay signed in** · `01c47cc`.
- **2026-08-26 · P1-08 staging project + migrations baseline** · `a0e2fc8` · migration `baseline`. **P1-04 custom SMTP doc** · `dc6f412`.
- **2026-08-25 · P0-06 offline app shell (service worker) + P0-04 field test** · `af3cf12` · v1.
  - Also: backups procedure (`893f071`), live schema + RLS captured (`409d384`), send-session-report requires a session (`45f9745`).
- **2026-08-14 – 08-24 · foundation** (no packets): the original pages and Supabase backend uploaded through GitHub, then the CNAME (knuckleballonline.com), README and CLAUDE.md (`a30b738`).

## Standing open items (not tied to one release)
- **Design (D1, D2, D3):** done, on production (v227, v232–v233, v241). Jordan's side: re-sync `docs/design/target/` and `design-tokens.json` to the shipped `css/tokens.css`.
- **T1 team branding (logo upload, team colors):** done: facility looks (N1 Stage G, v349) and team looks (G2, v351), on production Nov 17.
- **NCAA softball illegal-pitch variant:** not built; needs a short spec of the rule.
- **Cross-checks owed by Joel:** U13 4b (iPhone video of the bottom menu); the P1-01 offline checks; the Stage C dock-drag / tray-tap feel check.
