# CoC Raft Race Automator

Tools for Clash of Critters' Raft Race event. The first piece is a small calculator page. I type how many rafts
I have, and it shows how far they'll take me on average and how far off that I could land at each multiplier.
Then it says it all in plain words and tells me what to do.

[The bot itself isn't being built. My call, 28 Nov 2026: the multiplier can't raise the average, so a bot pressing
for me adds little. The repo name keeps that door open. The whole talk is in the diary:
`../mAI-Diary/docs/repos/ideas/coc-raft-race-automator.md`.]

**Purpose** [25 Dec 2026, my words]: "just be a fun informational stats calculator and for people to know how much
multiplier is recommended for them to use." It's for other players too, not only me. Check new features against this.

- I might evolve this repo into something more later. So don't treat the calculator as the final shape, but don't
  build ahead for it either. If it grows, write down the new purpose first.
- A target distance box (chance of reaching X metres) came up 25 Dec 2026. Left out, cause it's for someone chasing
  a number, which isn't this purpose. It could come back if the purpose changes.

- Went over the whole page 25 Dec 2026, with Impeccable too: no redesign needed. "Chasing a miracle?", "Being
  responsible?" and "What you'll get" repeat some numbers, but they stay, cause they're the fun stats part.

## How to work on this

[General working rules live in `~/.claude/CLAUDE.md` and the AI Behaviour Augments
output style. Only rules specific to this project go here.]

- **One file: `index.html`** at the repo root. Plain HTML, CSS and JavaScript all in that one file. No libraries,
  no build step, no internet. I open it by double-clicking. It also works on my phone if I copy the file over.
- **Live at https://hwatprogramming.github.io/CoC-Raft-Race-Automator/** (GitHub Pages, from `main`). Every push
  to `main` updates it in about a minute. [Since 18 Dec 2026. The repo is public for this, cause free GitHub
  Pages needs a public repo. So nothing private goes in here.]
- **Playwright can't open `file:` pages.** To check the page, serve the folder first
  (`python -m http.server 8765 --bind 127.0.0.1`) and open `http://127.0.0.1:8765/index.html`.
- **Keep it plain and easy to scan.** It's a tool screen (Impeccable's Operate mode), not a design project. Small
  window: one column, fits about 420px wide, works on a phone too.
- **Look: themed on the game's own art.** [18 Dec 2026, my ask.] Sea-blue background, cream cards with a navy
  outline, orange "What to do" header, yellow for the pick, dark multiplier badges like the game's x100 button.
  Headings in Fredoka, body text in Nunito (I didn't want it looking like a default font). Both are built into
  the file as base64 so it stays offline. The game's art isn't on the page, except the tab icon: the game's raft, cut out of its spin button, on a
  sea-blue circle (my ask, 18 Dec 2026). It's a 64px PNG built into the page.
- **The odds go in a clearly marked table at the top of the script**, so I can edit them in Notepad if the next Raft
  Race changes them. Same for the default multiplier list. Work out everything else from the table. Never type
  6.47 or 5.61 into the code.
- **After building**, open it with Playwright CLI in its own session (`-s=raft`), enter the check values below and
  compare. Fix what's off, then show me.
- No `doc/` folder yet (no repo journal or backlog). That's fine for something this small.

## How the event works

- You collect rafts. A multiplier sets how many rafts one press uses: at x5, one press costs 5 rafts.
- **Multipliers the game has:** x1, x2, x3, x5, x10, x20, x50, x100, x150, x200, x500. [My list, 18 Dec 2026.]
- Each press lands on one space and moves you that many metres, times the multiplier.
- One space is "5m + 1 free spin". The free spin uses the same multiplier as the press that won it, can't be
  changed, and costs no rafts. It can land on the free-spin space again, and chain.
- My goal: as much distance as possible from a fixed number of rafts.

**Odds**, from the game's own Rules screen (point 7), 18 Dec 2026:

| Space | Metres | Chance | Free spin? |
|---|---|---|---|
| 1m | 1 | 2% | no |
| 2m | 2 | 20% | no |
| 3m | 3 | 12% | no |
| 4m | 4 | 12% | no |
| 5m | 5 | 22% | no |
| 5m + 1 free spin | 5 | 10% | yes |
| 8m | 8 | 12% | no |
| 20m | 20 | 10% | no |

The chances add up to 100%. Check that in code and show a warning if an edit breaks it.

**Play it safe**, a footer card at the very bottom. [18 Dec 2026, my ask.] Four short points (set a limit, a higher
multiplier never raises the average, don't chase losses, take a break), then "Need someone to talk to?" with
Befrienders Worldwide's "Find support now" page (a charity listing free helplines by country) and Gamblers
Anonymous (free support groups, no fees), each with a line on what it's for. A note under them says both are free
and non-profit, the page isn't linked to them or paid to list them, and they're there cause I care about the
people who play. [I don't want it to look like I'm promoting a business.] [Gambling Therapy was there first. I
swapped it, cause I wanted something like an SOS or suicide hotline that reads as trustworthy, not a service.
I picked the worldwide finder over Singapore or Malaysia lines, 18 Dec 2026.]

## The maths

**Per raft at x1**, counting the free spins one paid press chains into. With `p` = chance and `v` = metres:

- `pFree` = total chance of free-spin spaces = 0.10
- `meanSpin` = Σ p·v = 5.82
- **`mean`** (per raft) = meanSpin / (1 − pFree) = **6.4667m**
- `EX2` = Σ p·v² = 59.5
- `EXfree` = Σ p·v over free-spin spaces only = 0.5
- `ES2` = (EX2 + 2 · EXfree · mean) / (1 − pFree) = 73.296
- **`sd`** (per raft) = √(ES2 − mean²) = **5.6106m**

**For N rafts at multiplier m:**

- **Plan:** as many presses as fit at m. Then spend what's left by stepping down my list: as many as fit at the
  next lower multiplier, and so on, down to x1. Every raft gets used. x1 always counts as available.
  - Example: 1,234 rafts at x5 is 246 presses at x5, then 1 at x3, then 1 at x1. 248 presses.
- **Average total = mean × N, the same at every multiplier.**
- **Spread** `s` = sd × √(Σ mᵢ × raftsᵢ), summed over each multiplier the plan uses (raftsᵢ = rafts spent at
  mᵢ). With no leftover that's sd × √(m × N). The multiplier only changes the spread.
- At a confidence level with value z, I land within ± z·s of the average.
  - As a %: ± 100 · z · s / (mean · N).
  - In metres: from mean·N − z·s to mean·N + z·s. The low end can't go below N × the smallest space (1m), so
    clamp it there.
- **Highest multiplier that keeps me within ±e** (e = 0.10 for 10%) at z: about N × (e · mean / (z · sd))².
  The page doesn't show this number. [It did, as "the limit would be about x9.09". Dropped 25 Dec 2026, cause nobody
  can pick x9.09.] Pick the actual answer by running the plan for each multiplier in my list,
  and taking the highest one whose ± % stays within ±e.
- **The two luck cards simulate real spins instead** (plans under 300 presses). [18 Dec 2026.] The normal curve is
  symmetric, so it always says half land below the average. Real spins are skewed: most land on 2-5m and rare 20m
  spaces and free-spin chains pull the average up. At x500 with 1,852 rafts you end up under the 11,976m average
  about 6 times in 10, and the usual result is about 10,610m. The risk card leads with that. Same settings always
  give the same numbers (seeded). Everything else, and the check values, still use the normal curve.
- This uses the normal curve, and it's close. In a simulation, 100 rafts at x1 landed inside the 90% band 90.2% of
  the time, and 1,000 rafts at x3 landed within ±10% 96.7% of the time. If the plan has under 30 presses, add a
  small note that the numbers for that row are rough.

## What the page does

**Inputs.** Remember all of them between visits with `localStorage`.

- **Rafts I have**: a whole number.
- **Distance I've already travelled**: metres, optional. [25 Dec 2026, my ask.] A line under it estimates the rafts
  already used (distance / `mean`, so 5,000m is about 773 rafts). "What to do" gets one more step with the total:
  this distance plus the average, and plus each end of the range. Blank or 0 hides both. It doesn't change the pick
  or any other card.
- **Multipliers the game has**: a short list, filled in with the game's list above. I can edit it if an event
  changes it.
- **How close to the average**: ± %, default 10. The label shows the average once rafts are in ("How close to the 11,976m
  average"), with a line under it turning the ± into metres ("±10% means landing between 10,779m and 13,174m").
- **How sure I want to be**: plain names, with the % in small text next to each:

| Name | Means | z |
|---|---|---|
| Fairly sure | 8 times out of 10 (80%) | 1.2816 |
| Pretty sure | 9 times out of 10 (90%) | 1.6449 |
| Very sure | 19 times out of 20 (95%) | 1.9600 |
| Almost certain | 99 times out of 100 (99%) | 2.5758 |
| Dead certain | 999 times out of 1,000 (99.9%) | 3.2905 |

Default: Pretty sure.

"How close" and "How sure" are folded into one Settings line ("±10%, Pretty sure"), closed on every visit. [25 Dec
2026, my pick from the Impeccable review, so "What to do" shows without scrolling.] A mistake in "How close" opens it.

**Outputs**, updating as I type:

1. **What to do.** Right under the inputs, cause it's what I'll look at mid-game. See "Recommended action" below.
2. **What you'll get.** Under "What to do". Average distance, then a box with fixed lines so it doesn't
   reflow when settings change: "With 1,852 rafts, you're 90%
   sure to get between 11,579m and 12,373m if you play at x1." A button per multiplier changes which one the
   sentence and the sure-level table under it are for (starts at x1, remembered). Buttons with too few rafts are
   off. [Was "At x1", fixed to x1. Moved above "What to do", then back under it, 18 Dec 2026, my ask.]
3. **Chasing a miracle?** [18 Dec 2026, my ask, reworked same day.] "Pick the highest multiplier you can", then
   multiplier buttons with the highest one I have rafts for picked (others tappable to compare, not remembered).
   Under one header, "There's a … chance you'll get:", rows 0.1%, 10%, 20% … 90%, 99.9%, each "Xm+" with
   "1 in N". No 0 or 100, cause free spins can chain forever. Chances live in `LUCK_LEVELS`, shared with the next card.
4. **Being responsible? Understand the risk.** [18 Dec 2026, my ask.] Same buttons as the miracle card. Under
   "There's a … chance you'll end up with:", rows from 99.9% at the top down to 0.1%, each "less than Xm". One extra
   row, highlighted, shows where the average falls (at x500: "59%: 11,976m, the average"). If a row already has that
   exact chance it gets the tag instead. Amounts under the average are red. Ends with "You can't get less than
   1,852m: that's 1m from every spin." [Tried and dropped: a range per row ("1,852m to 5,495m"), and a lead box
   ("Most of the time you'll get less than the average… 10,610m"). Not what I meant: the rows themselves had to say it.]
5. **Chances on the wheel.** At the bottom, under the multipliers box, read-only, straight from the odds table. Both
   sit in one folded card, "Multipliers and wheel chances". [Folded 25 Dec 2026.] A bad multiplier opens it.
6. **Table.** One row per multiplier in my list. Columns: presses, leftover plan, then the ± % and metre range at
   the sure level I picked. Highlight the recommended row. If I have fewer rafts than a multiplier, show
   "not enough rafts" in that row.
7. **Summary in words.** Plain sentences. No symbols like σ or z, no "standard deviation". Use "9 times out of 10",
   not "90% confidence". Example with 1,000 rafts, ±10%, Pretty sure:
   - "1,000 rafts take you about 6,467m on average, whatever multiplier you use. A higher multiplier only finishes
     faster and swings more."
   - "At x1, 9 times out of 10 you'd land between 6,175m and 6,759m (within ±4.5%)."
   - "To stay within ±10% of the average, 9 times out of 10, the highest multiplier you can use is x3."
   - Then one line per multiplier, grouped under "Steady enough: within ±10%" and "Too swingy: over ±10%", each
     line a badge, the range and the ± %. [Was one long sentence per multiplier. I found eleven of those messy, so
     18 Dec 2026 it changed to this. The separate "At x1, ..." sentence went too, cause the x1 line says it.]
     [Tried dropping this list 25 Dec 2026, cause the table above has the same ranges. I wanted it back the same day.]
   - If even x1 can't stay within ±e, say so plainly: "Even at x1 you can't be that sure of landing within ±10%.
     At x1 it's ±14.3%."

### Recommended action

What playing it best means, from the maths: every multiplier gives the same average distance. A higher one gets
there in fewer presses, with bigger swings. So the best play is the **highest multiplier my comfort with swings
allows** (fewest presses, same average), and **using every raft**. Write it as steps I can follow:

1. "Use x3. Press 333 times." Under it, small: "Why x3? It's the fastest one that still lands within 10% of the
   average, 9 times out of 10." [25 Dec 2026, so other people get why.] Left out when even x1 can't stay within ±e.
2. "Then use up the rest: 1 press at x1." (Leave this line out if nothing's left over.)
3. "That's about 6,467m on average. / 9 times out of 10 you'll land / between 5,961m and 6,972m." Three fixed lines,
   so changing the sure level doesn't move the numbers to a different row. [18 Dec 2026, my ask.]

Then these lines, always:

- "Don't raise the multiplier after bad spins. Each spin is random on its own, so bad luck doesn't make a good
  spin more likely."
- "Spend every raft before the event ends. Each raft left over is about 6.5m you don't get."

Edge cases:

- If even x1 can't stay within ±e: "Use x1 for all of them. That's the steadiest it gets, and it's still ±14.3%."
- If I don't mind swings (Fairly sure with a wide ±), the answer can be a big multiplier with only a few presses.
  That's fine, show it, with the rough-numbers note.

## Check values

With the odds and multiplier list above:

| Rafts | Multiplier | Plan | Sure level | Range | ± % |
|---|---|---|---|---|---|
| 1,000 | x1 | 1,000 at x1 | Fairly sure | 6,239m to 6,694m | 3.5% |
| 1,000 | x1 | 1,000 at x1 | Pretty sure | 6,175m to 6,759m | 4.5% |
| 1,000 | x1 | 1,000 at x1 | Very sure | 6,119m to 6,814m | 5.4% |
| 1,000 | x1 | 1,000 at x1 | Almost certain | 6,010m to 6,924m | 7.1% |
| 1,000 | x3 | 333 at x3, 1 at x1 | Pretty sure | 5,961m to 6,972m | 7.8% |
| 1,000 | x3 | 333 at x3, 1 at x1 | Very sure | 5,865m to 7,069m | 9.3% |
| 1,000 | x5 | 200 at x5 | Pretty sure | 5,814m to 7,119m | 10.1% |
| 1,000 | x10 | 100 at x10 | Pretty sure | 5,544m to 7,390m | 14.3% |
| 1,000 | x500 | 2 at x500 | Pretty sure | 1,000m (clamped) to 12,992m | 100.9% |
| 1,234 | x5 | 246 at x5, 1 at x3, 1 at x1 | Pretty sure | 7,256m to 8,704m | 9.1% |
| 1,234 | x10 | 123 at x10, 1 at x3, 1 at x1 | Pretty sure | 6,956m to 9,004m | 12.8% |
| 10,000 | x20 | 500 at x20 | Pretty sure | 60,539m to 68,794m | 6.4% |
| 100 | x1 | 100 at x1 | Pretty sure | 554m to 739m | 14.3% |

- 1,000 rafts: average 6,467m, spread at x1 177.4m.
- Highest multiplier as a plain number, 1,000 rafts, ±10%: Fairly sure 8.09, Pretty sure 4.91, Very sure 3.46,
  Almost certain 2.00.
- **Recommended multiplier for ±10%:**

| Rafts | Fairly sure | Pretty sure | Very sure | Almost certain |
|---|---|---|---|---|
| 1,000 | x5 | x3 | x3 | x2 |
| 1,234 | x10 | x5 | x3 | x2 |
| 10,000 | x50 | x20 | x20 | x20 |

## Next

1. **Plan for the whole event, not just the rafts I have now.** [Asked 18 Dec 2026. Ask me more before starting.
   On hold since 25 Dec 2026: it's more for my own planning than for the purpose at the top. Not started.]
   Count what I've saved up and what I mean to spend over the whole event. Dailies give about 1,400 a day if I
   finish them all. Estimate how many rafts I'll have by the end of the event, then run the calculator on that.
   - To ask when I start: what pinballs are and how they turn into rafts, how long the event runs, and whether
     1,400 a day means rafts or pinballs.

## Offline notes

[Keep this section last. I type here when I'm offline or out of usage. Claude works through
the notes next session and takes out the done ones.]
