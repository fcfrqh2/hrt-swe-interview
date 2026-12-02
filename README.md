# HRT Software Engineer Interview: What's on the Coding Test, How the Phone Screens and Onsite Rounds Work, and How to Prepare (With a Real CodeSignal Walkthrough)

HRT's software engineer interview runs in three stages: a CodeSignal coding test, one or two technical phone screens, and a multi-round final interview. HRT's own FAQ sums it up as "a coding test, 1-2 technical phone screens, and an onsite multi-round final interview," with length and topics varying by role. The most recent candidate reports (November 2026) put the coding test at four questions in 70 minutes, each phone screen at 45 to 60 minutes, and the final round at three to five back-to-back sessions in a single day, conducted on site since September 2026. Before that, HRT's student page described the final round as virtual.

That's the skeleton. This guide fills in what each stage actually contains: the three exact problems from a 2026 SWE candidate who converted the coding test into an onsite invite, the criteria HRT's interviewers officially grade, when C++ beats Python (and when it doesn't), which salary numbers you can trust, and your realistic odds coming from a non-target school.

> **Where to spend your prep time:** timed algorithm drills in your stronger language (C++ if you can write it cleanly), plus OS and C++ internals for the onsite. For structured practice on the patterns this test recycles, 👉 [AlgoMonster's coding interview prep](https://algo.monster?fpr=li69).

## The process at a glance

| Stage | Latest reported format | What it covers |
| --- | --- | --- |
| Coding test | CodeSignal, usually 4 questions / 70 min (some cycles: 3 questions / 90-150 min) | Algorithm problems; all questions open from the start; language picked at the start; AI tools banned |
| Phone screens | 1-2 rounds, 45-60 min each, on CoderPad | Live programming in C++ or Python; Algo Dev candidates also get probability and stats |
| Onsite | 3-5 rounds in one day (SWE candidates in 2026 report 3); on site since Sept 2026 | Low-level systems, OS, computer architecture, more programming, systems design |

HRT's 2021 official guide for campus SWE candidates described the same shape: a timed take-home test on HackerRank or Codility (reference materials allowed, code style not heavily weighted), roughly two 45-minute phone interviews, then a full day of 3-5 onsite rounds. The company says it iterates on the process constantly, so treat that breakdown as the shape of the funnel rather than a contract.

One genuine relief from the internship posting: "You do not need to know anything about trading." SWE candidates are hired on computer science fundamentals. The 2027 full-time SWE posting is a single requisition covering both C++ and Python, asking for solid CS fundamentals and Linux.

## Stage 1: the CodeSignal coding test

The most recent and most consistent reports (November 2026) describe CodeSignal's General Coding Assessment: four questions, 70 minutes, all four unlocked from the start so you choose your own order. You pick your language when you begin and write code in CodeSignal's own editor, which has no autocomplete and enforces the timer. AI tools are off the table entirely; HRT's internship posting calls their use in interviews or assessments "strictly prohibited."

The format drifts by role and cycle, and you should know the range:

- April 2026, SWE new grad: 3 questions in 90 minutes
- 2027 cycle, Algo Dev: 4 questions in 70 minutes
- 2024 full-time: 3 questions in 150 minutes (a "fancy number" counting problem, a union-find problem, a tree merge)
- 2023 interns: LeetCode medium/hard algorithm questions; one London report included a pandas question
- SWE interns generally: around four LeetCode-style problems in 70-90 minutes

Grading looks at correctness plus clean, edge-case-safe code, and hidden test cases matter beyond the visible samples. Then a reality check on what a good score buys you. In late 2024 the test arrived automatically after US applications. In the 2025 and 2026 cycles, candidates have reported rejections before the test, rejections after perfect scores, and a second resume screen after the test. The coding test is one filter in the funnel, and a strong score is a signal, not a guarantee.

## A real SWE coding test, question by question

The single most useful recent data point comes from a 2026 master's graduate with a year of systems-heavy C++ internship experience. Applied in early February; coding test invite arrived four days later with a seven-day window; onsite invite came eight business days after submitting. Application to onsite: about three weeks. The test was three questions on CodeSignal in 90 minutes, C++ or Python, and as the candidate put it, every question had just enough trading flavor to sound intimidating while hiding a classic interview pattern underneath.

**Problem 1: Order book matching.** Given orders with price, quantity, and side, match a buy against a sell whenever the buy price is at least the sell price, and return total executed volume. Example: `[[100,5,'B'], [90,3,'S'], [95,2,'S'], [105,4,'B']]` returns 5. Sort buys descending and sells ascending, then run two pointers in O(n log n) plus O(n). The trap is partial fills: when a match exhausts one side's quantity, advance only that pointer. A priority queue also works but is strictly slower, and the candidate who graded this round confirmed that two-pointer submissions outscored heap submissions. It's a style test. The sorted-array shortcut is the point, and overengineering costs points. This problem carried the most weight.

**Problem 2: Minimum transformations for unique substrings.** For `s = "aabbcc"` and `k = 3`, the answer is 2. Slide a window across the string with a character count and pay one replacement each time a window still contains a duplicate. The subtlety is that a single replacement can clear duplicates across several overlapping windows, so naively summing the "extras" in every window overcounts; you need a running counter of unresolved duplicates. O(n).

**Problem 3: Optimal trade execution**, which is Best Time to Buy and Sell Stock IV with different clothes. For `prices = [3,2,6,5,0,3]` and `k = 2`, the answer is 7. Two branches: when k ≥ n/2, take every positive price difference greedily because the transaction budget never binds; otherwise run a hold/cash dynamic program over k transactions, O(nk) time and O(k) space if you roll the arrays. In Python, initialize hold to negative infinity so the first day's buy is forced. This problem was the tiebreaker, and the same report advises reserving at least 35 minutes for it, because a half-correct problem 3 beat a perfect problem 2 with a blank problem 3.

Two practical notes from that report. Use the STL freely; CodeSignal's C++ runner supports all of it, and candidates who hand-rolled things like `std::accumulate` burned minutes for nothing. And practice in CodeSignal itself rather than only on LeetCode, because the UI differences (no autocomplete, strict timeout enforcement, stdin input format for array problems) cost real time the first time you meet them.

## Stage 2: phone screens

Officially (2021 guide), expect about two 45-minute calls: one discussing systems, data structures, or problem solving, and one programming round specific to the team. Some roles fix the language at C++ or Python; others let you choose. Third-party reports put the programming screen at 45 to 60 minutes on CoderPad, in C++ or Python, and every track gets this round.

For contrast, the Algo Dev track runs its screens differently: probability and statistics mixed with coding. A recurring format is to answer a probability question and then write a small Python simulation to check your own answer; some candidates were asked to build an estimator and say whether it's biased. The coding portion sits around LeetCode medium. One New York Algo Dev intern candidate in October 2026 got a coding question plus a market making game with follow-ups, and 2027-cycle Algo Dev first screens run 60 minutes (40 to 45 in the 2026 cycle). SWE candidates mostly skip the stats material, but if you're targeting Algo Dev instead, that's the difference.

## Stage 3: the onsite

HRT's 2021 guide listed 3-5 rounds in one day, over Zoom or in person, covering low-level systems knowledge, operating systems, computer architecture, programming fundamentals, systems design, and more programming. That's still the best available topic list. Current structure: the student page described the final round as virtual until September 2026 and as on site since then, and 2026 SWE candidates report around three rounds.

Recurring prep targets for SWE candidates: how C++ behaves under the hood, OS fundamentals, and easy-to-medium array, string, and matrix problems practiced under a four-questions-in-70-minutes timer. For contrast, an Algo Dev intern onsite reportedly ran four one-hour rounds: extending a C++ trading codebase, pandas data analysis in a notebook, systems design, and math. Full-time Algo Dev onsite reports are scarce, and the claim that those rounds specifically test cache behavior and latency is unconfirmed.

HRT's engineering blog adds a useful signal about question selection: the firm avoids "burst of insight" LeetCode puzzles and prefers problems that reward clean, correct code you can extend and debug, plus systems design specific to trading infrastructure, such as order books, market data handlers, and real-time risk systems.

## What HRT's interviewers actually grade

HRT's own prep guide (2021) lists the criteria, and they're broader than raw algorithm speed:

- **Programming:** idiomatic code with modern syntax, optimal resource use, good encapsulation, readable and commented.
- **Systems fundamentals:** memory, I/O, process management, and understanding what happens under the hood.
- **Problem solving:** breaking down an unfamiliar problem, working incrementally, tracking progress, and communicating when you change approach.
- **Collaboration, teachability, communication:** taking hints well, staying open to other approaches, applying ideas from earlier rounds to later questions, and explaining your projects to a non-expert while checking they're following along.

The same guide is explicit that needing help is normal: "We also think it's ok for candidates to need hints, guidance, and to make mistakes!" It even lists situations where you should over-communicate: needing quiet think time, thinking aloud, switching approach, backtracking, having seen the problem before, not understanding a term, or being stuck and wanting a hint. All of these are reasons to say so out loud rather than silently struggle.

## C++ or Python in the interview?

If you can write idiomatic C++17 without fumbling the STL, use it. The 2026 SWE candidate was told by recruiters directly that clean C++ in the coding test acted as a tiebreak signal, since the onsite is C++-heavy. The logic tracks with how HRT's engineering teams are split: Trading Tech runs about 70% C++ (latency-focused) and Research & Development about 70% Python (scale-focused). If your C++ is shaky, Python is fine, and a clean Python submission beats a rough C++ one. Rust appears in some newer projects and kdb+/q is a plus for some teams, but neither is required for interviews.

## Application rules, timeline, and odds from a non-target school

HRT allows you to apply to only one posting and asks for up to two weeks to review your application. The form asks for GPA (US or UK degree class), earliest full-time start date, preferred office, visa sponsorship, and deadlines on any other offers you're holding; GitHub is optional. SWE candidates state a Python or C++ preference on the form, while Algo Dev candidates choose at interview.

End to end, third-party summaries put application review at up to two weeks, the screen stage around three weeks, and the whole process at four to eight weeks.

On school pedigree: HRT does hire from non-target universities, though less often than Jane Street or Citadel. Non-target candidates need strong signals, such as Codeforces 2400+, ICPC World Finals participation, or open-source work with real impact. The coding test itself is widely regarded as meritocratic; candidates scoring in the top few percent commonly receive interview invitations, though nothing is guaranteed.

## What HRT pays: official numbers vs. self-reported

| Figure | Track / level | Source |
| --- | --- | --- |
| $300,000 base | Algorithm Developer (Quant Research & Trading), 2027 new grad | HRT's own posting, July 2026 |
| $5,800/week (NY), £4,350 (London), S$7,650 (Singapore) | 2027 interns, plus signing bonus and company housing | HRT's 2027 internship postings |
| $750k-$900k total comp | Algo Dev new grad (BS/MS) | Candidate self-reported |
| $500k-$650k total comp | Core Developer new grad | Candidate self-reported |
| $800k-$1.4M total comp | Algo Dev / Core Dev, 3-5 years | Candidate self-reported, performance-tied |
| $700k-$1.0M first year | AI/ML researcher (PhD) | Candidate self-reported |

Only the base salary and the intern weekly figures are HRT's own posted numbers; everything in the lower half of the table circulates as candidate self-reports (some sources label theirs "illustrative estimates"). No official SWE-specific base has been posted for 2027, so treat the Core Developer range as the closest proxy for that track and the official Algo Dev base as the floor anchor.

## How to prepare for the HRT software engineer interview

Map your prep to what the process actually tests, in order:

1. **Drill the three patterns from the real OA until you can write them cold:** two-pointer greedy after sorting in opposite directions, sliding window with character counts, and the stock-with-k-transactions DP including both the k ≥ n/2 shortcut and the hold/cash recurrence.
2. **Practice in CodeSignal, not just LeetCode.** Run at least three timed mock sessions to absorb the no-autocomplete editor, strict timeout, and stdin input format before they cost you points.
3. **Write the drills in C++ if it's your tiebreak language,** using real STL rather than hand-rolled primitives.
4. **For the onsite:** OS fundamentals (memory, I/O, processes), how C++ works under the hood, and timed easy-medium array/string/matrix problems.
5. **Practice narrating your work:** approach changes, backtracking, and asking for hints out loud. HRT grades all three officially.

For step 1 specifically, a pattern-based drill resource beats random problem grinding, because HRT's test recycles a small set of structures under different trading narratives. 👉 [Practice these patterns on AlgoMonster](https://algo.monster?fpr=li69).

Before you apply, three things worth confirming. Pick your single posting carefully, since you only get one. Decide your language deliberately, because it follows you from the form through the OA to the onsite. And block out the coding test window properly: the invite typically gives you about a week, and the candidates who do best treat it as a scheduled, rested, 70-to-90-minute performance rather than something squeezed between classes. When you're ready to start drilling, 👉 [AlgoMonster's coding interview prep](https://algo.monster?fpr=li69) is a reasonable place to begin.
