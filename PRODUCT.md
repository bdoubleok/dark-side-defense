# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
One player (the owner), using it **mid-game** while playing College Football / Madden. The playbook sits on a **phone beside the TV**, and they look at it between snaps with a controller in hand. Their job is to pick the right defensive call for the current down, distance, formation and hash in a few seconds, then go back to the game.

## Product Purpose
An interactive defensive playbook and in-game call sheet for the "Dark Side" defense (the Mike Macdonald scheme family). It turns real NFL scheme tendencies into concrete in-game play calls. Success means a correct, scheme-consistent call is found within one play clock, with no reading of long prose during the game.

## Positioning
It is scheme-faithful, not a generic "best plays" list. Calls come from a validated source of truth for the Macdonald defense (concept tokens like DANGER, 3 LOCK, POUND, STUFF, CLOUD, SQUAT and SAND DEUCE, plus coverage and pressure distributions and golden rules such as "never show the same look twice in a row"). Each concept is mapped onto the actual formations and play names available in the game.

## Operating Context
- Used live during games: quick glances, one hand free, a TV as the main screen, and a short window between plays.
- Inputs to a decision are situation (down and distance, red zone, two-minute), the offensive formation and personnel, and the hash.
- Study material (scheme docs and guides) exists in `docs/` and the root markdown files, but the primary product use is the live call sheet.

## Capabilities and Constraints
- Static site: plain HTML/CSS/JS with no framework or build step. `npm run dev` serves it with `python3 -m http.server 3000`, and it deploys to Vercel.
- Surfaces: `index.html` (the full game plan with situation tabs, formation and hash filters, the pressure decision tree, the success tracker and the DL alignment guide), `michigan-match-defense.html` (the in-game call sheet), `dark-side-defense-playbook.html` (the playbook reference) and `v4-data.js` (data).
- Tests live in `test/` (pressure decision tree, Cover 1 Spy alias), run with `npm test`.
- **Target game version: CFB '27 / Madden '27.** Existing '26 content is legacy and should be migrated. Play and formation names must match what exists in the '27 games.
- Scheme accuracy is governed by the Dark Side source-of-truth skill. Plays and percentages must not be invented.

## Brand Commitments
- Name: **Dark Side Defense**.
- Voice: a coach's call sheet. Terse, using football terminology, written to be acted on rather than explained.

## Evidence on Hand
- Scheme specs: `docs/dark_side_v4.md`, `docs/pressure_system_guide.md`, `docs/dl_alignment_guide.md`, `dark side v3 cfb26.md`, `dark_side_v3_madden26.md` and `seahawks checkdown loop reference.md`.
- The stats and tendencies cited in the README (scoring defense rank, blitz rate, coverage mix) come from the 2025 Seahawks. Do not add new stats without a source.
- No testimonials, users or community content exist. Do not fabricate any.

## Product Principles
1. **Glanceable first.** Every in-game view must answer "what do I call?" in one look on a phone.
2. **Situation drives the call.** Organize around down and distance, formation and hash, not around the play list.
3. **Scheme truth over volume.** A smaller set of correct, game-accurate calls beats a big list of guesses.
4. **Disguise discipline is built in.** The product should help vary looks, not just repeat the best play.

## Accessibility & Inclusion
Readability at arm's length on a small phone, possibly in a dim room next to a bright TV: large tap targets, strong contrast and no tiny text for critical call names.
