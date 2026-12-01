# Dock App v57: build notes (2026-10-06)

Built from v56 (live at ?v=56, commit 82278ee; backup in /workspace/v57work/base56). NOT published.
Changed files: app.js, index.html, styles.css, loadPlan.js, sw.js (+ this file). storage.js and speech.js are unchanged; index.html and sw.js load everything with ?v=57 (cache `dock-app-v57`, `sw.js?v=57`).
Seed 53217 and the plan are identical to v56: the full plan signature (every move, slot, weight and loadout) has the same md5 as v56 (3bdfe0a2…), and the every-move run is the same 100 moves, in the same order, by the same forklifts, into the same slots (checked card by card against the v56 walk: 100 compared, 0 different). Totals: 156,379 lb, 100 moves, 320 pieces (220 loaded earlier), Unplaced 0, 9.6 forklift labor hours, done 7:55 PM.
Quick tour: 8 stops + summary, at moves 0, 1, 17, **20** (was 21), 25, 58, 60, 100.

## Weight model: switched (the seeded plan did not change)
- Old (v55/v56): kingpin 20,000 lb + single rear axle 20,000 lb, freight only.
- New: **drive tandem 34,000 lb, rear tandem 34,000 lb, gross 80,000 lb**, checked as **freight + assumed tare**: tractor 19,000 lb (steer 11,000 + drives 8,000) and trailer 14,000 lb (6,000 on the kingpin + 8,000 on the rear tandem). So before any freight the drive tandem carries 14,000, the rear tandem 8,000 and the gross is 33,000. The freight limit is 47,000 lb (80,000 − 33,000).
- Why it was safe to switch: none of the old axle caps ever stopped the planner on the seeded freight. With the new caps (front freight cap 34,000 − 14,000 = 20,000, rear 34,000 − 8,000 = 26,000, plus a 47,000 lb freight check), the plan is byte-for-byte the same as v56 (same md5).
- The finished trailers read: drive tandem 29,612–29,922 lb, rear tandem 22,776–24,009 lb, gross 63,388–64,889 lb, 65–68% of the 47,000 lb freight limit. Every trailer is legal on all three.
- Everything is built from one trailer profile (`TRAILER_PROFILES.van48_tandem` in loadPlan.js): labels "Drive tandem"/"Rear tandem"/"Gross", the gauges on the card and in the panel, rule text, the glossary, the landing bullet, the map key and the summary all say the same thing. The ▲ markers in the side views read "kingpin" (3 ft, where the drive tandem's load comes in) and "rear tandem" (42 ft). The old profile is kept as `van48_single` for reference.

## Contradictions (must be zero)
1. **Status lag fixed.** A forklift that drops and has no next trip is counted Waiting (or Done) on that same card: status line, map and card agree. Before, it was still drawn at the OUT door and counted "working" for a move. (`crewOpStatus`: "dropping" only when it has a next trip; otherwise Waiting/Done.) Because of this the Quick tour's waiting stop is now at move 20, where Luis really starts waiting. Stop 4 names everyone waiting, with the real reason, at the top of the card ("Luis (FL 3): The next pieces for OUT 21 and OUT 23 are both at IN 3, where … are already pulling (2 per inbound door at most).").
2. **"2 forklifts on OUT 21" (v56, move 74) was a count bug, not just wording.** The banner counted the forklift that had just dropped plus the one bringing the next piece. Now only forklifts bringing a piece are counted, and the banner (only if the rule were really broken) says "more than one forklift bringing pieces to OUT d". The OUT pill reads "FL 3" (not "3 here"). Its aria says "FL 3 just dropped a piece in the OUT door 21 trailer; next: OUT 24". The 100-card test now fails on any text, aria-label or title that says 2+ forklifts are on/in one OUT trailer, or "N here".
3. **Map aria uses true numbers:** "Dock map: 5 inbound doors (5 with freight left) facing 5 outbound doors across the dock floor" (the busy count = the doors drawn busy; checked on all 100 cards).
4. **Plan size vs demo size:** the Crew screen said "Plan ready: 106 moves" while the tour ran 100. The 106 is the plan stored on this device (your own or generated freight), and the boss demo uses fixed sample freight. It now says: "Your current plan: N moves · not started (Crew (5) then Play runs it). Show boss demo uses its own fixed sample freight: 100 moves."

## Confusions
- **#3 Landing** names the limit: "65–68% of the 47,000 lb freight limit (80,000 lb gross minus about 33,000 lb assumed tractor + trailer weight), within the drive-tandem, rear-tandem and gross limits."
- **#4 Stop 1 shortened:** headline, one cross-dock line and 4 key rules show up front. All the rules, reading the map and how the run works sit under "More about the rules, the map and the times". The "more below" cue now sits in its own reserved row in the button bar, so it never covers text (390 and 1280).
- **Tour cards (critic #3):** every stop is a headline, one line of why, and the highlight. The piece, its trip and the reasons are under "More: the piece, its trip and why it goes here".
- **#5 Cross-dock** on the map key and Stop 1: "IN 1–5 (top) face Doors 21–25 (bottom) across the dock floor; 'doors apart' = how far a forklift drives sideways."
- **#6 Sizes:** the 1,450 lb "tote" is now a "steel parts skid" (only the name changed, the plan is the same). Cards say "pallet, 48×40 in footprint, 47 in tall". The glossary says "sizes are footprint L × W, then height".
- **#7 Stop 5:** "Since the last stop:" shows one line per forklift ("Maria (FL 2): OUT 23 → OUT 24, because OUT 24 is free now: Ray just dropped there (move 23).").
- **#8 Stop 6:** "on the 399 lb drum on Deck 2 (loaded earlier this run, at move 44)". Pieces from before the run say "loaded by the earlier shift".
- **#9 Stop 7** explains 7:51 PM: "OUT 23 gets 21 pieces this run at about 4.7 min each (handling + travel) = 99 min of forklift work, one forklift at a time … for 12 of those minutes no forklift was on it … 6:00 PM + 111 min = 7:51 PM."
- **#10 Summary time:** "6:00 PM → 7:55 PM (sample shift): ~115 min from the first move to the last piece on board, with 5 forklifts working at once". The labor line reads "9.6 forklift labor hours · 6:00 PM to 7:55 PM (sample shift)".
- **Summary (nice-to-have, done):** short headline "All 5 trailers out full, within every weight limit, and on time." Then 3 big numbers (5/5 out with the floor full · 5/5 within every weight limit · 5/5 on time), the labor line, and everything else under "Details: times, cost, every trailer, forklifts, compare with your dock". The open/closed state survives re-renders.
- **#11 Destinations:** "Missoula, MT" style on cards and panels. City codes (SLC, DEN, SAT, MSO, RAP) on the map chips, with a code line in the map key.
- **#12 1280 pill:** same reserved row, so it never covers the last line.
- **#13 1280 mini side view:** when the big side view panel is open beside the card (wide screens), the card drops its tiny copy and says "Side view of this trailer: the big panel on the left, under the map". Phones keep the mini view.
- **#14 Exit:** the bottom "Demo closed" toast is gone. The inline notice at the top of Log freight says it (role=status), and nothing covers the Piece field.
- **Resize:** 390→1280→390 mid-tour (Quick and Every move) stays on the same card. Crossing the breakpoint re-scrolls so the lit doors are in view. At the summary it stays on the summary.

## Critic v56 items
- **A.** Count bug, fixed (contradiction 2 above), and added to the 100-card test.
- **B.** The Top-down tab was not empty. The grid (Floor/Deck 2/Deck 3 with jump buttons) was drawn below the long weight check, off screen on a phone. It now comes right under the tabs, with the weight check after it.
- **5.** Phone auto-scroll: the map is pinned at the top, and the lit IN door, OUT trailer and Waiting forklift sit above the card on every stop at 390 (the walk records any lit target hidden under the card: none).
- **6.** The phone OUT panel chips are "D21 SLC 50/66" style, 3 per row (they were 5 rows of full names).
- **7.** 106 vs 100 and the map aria: fixed (contradictions 3–4).
- **8.** Desktop: the pre-tour Crew map takes the full row, centered (920 px, was ~580 px left-aligned). Log freight cards are 900 px wide (≥1200 px screens). The app column grows to 1440 px on ≥1500 px screens. Log/Dock/Plan already used the full 1156 px column at 1280. The narrow look in the critic's shots was a ~1920 px window with the old 1180 px cap.
- **9.** Phone wraps: the Crew screen's "Show boss demo (8 key moments)" button is now "▶ Show boss demo" on one line (the 8 key moments are explained in the text under it). The big side view drops the "Supports" label that collided with "▲ kingpin". Plan "Saved" shows "8:38 AM today" (the date only for other days).
- **10.** First tap in Watch every move: reproduced. A tap on the Move 1 card soon after Start was dropped by the 400 ms double-tap guard. 250 ms still dropped a tap that came 165–185 ms after Start. The guard is now 150 ms: the second tap of a fast double tap (20–60 ms apart in the stress test) is still ignored, and any separate tap 150 ms or more after the last one always advances. The gap is now timed from the moment the finger touched (the tap's own time stamp), not from when the page got round to it. At 1280 a card can take a moment to draw, and the second tap of a double tap waited in line long enough to look like a new tap. That let one double tap skip a card in Watch every move (1 of 3 stress runs). New test tapevery57.js measures the real gap in the page. A tap under 150 ms counts as the second half of a double tap, so it must be ignored and the next tap must work.
- **Double tap on "Continue to summary" (1280), found by the stress test, fixed:** the first tap closed the last card and opened the summary. The second tap, about 100 ms later, landed on the summary's "Exit demo (bring back my freight)" button, which sits right under that spot at 1280. That threw the boss out to Log freight. It happened in 5 of 20 runs, every one of them a double tap. Now the tap that ends the tour blocks any tap on the same spot for 0.5 s, so the summary stays. At 390 nothing tappable sits under that spot, which is why the phone never showed it.

## WANTS (not built)
Hot-load / priority override and exceptions are now on the "Coming in the real version" list (with the tare setting).

## Tests (390×844 and 1280×800)
Scripts: /workspace/v57work/test (runA.sh, runB.sh, runC.sh; walk57, consist57, tap57, tapevery57, test57, resume57/q/w, resize57, stress57, stack57, contrast57, expand57, stats57, dumpplan57, order57.py). Results: /workspace/v57work/test/results.
- Plan: seeded plan md5 3bdfe0a2... identical to v56 (100 moves, same order, same slots, 156,379 lb, Unplaced 0). order check: 100 compared, 0 different.
- Walks at 390x844 and 1280x800: quick 8 cards and every-move 101 cards, 0 errors, stamp v57.
- Stress: quick 390 and 1280, 20 runs each, 0 bad. Every-move 390 8 runs and 1280 3 runs, 0 bad (a double tap never skips a card or leaves the tour).
- tapevery (first tap after Start, both sizes): all ok. test, tap, consist, resume (quick and every), resize 390-1280-390: all ok, 0 errors.
- Two bugs found by the stress runs and fixed: (1) at 1280 a double tap on "Continue to summary" could hit "Exit demo" under it (ghost-tap shield); (2) at 1280 a queued second tap could skip a card (taps are timed from the finger touch, not from when the page got to it).
- node --check passes on every JS file.
