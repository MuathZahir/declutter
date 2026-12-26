# Results

Six cluttered screens and two new ones, tried on 25 December 2026 with Claude Opus 5.6 in Claude Code. In this round each screen was run once, so nobody picked the best of several. It was the third round: see [how it was done](#how-it-was-done). The products are invented.

## Six cluttered screens

Each screen went to two fresh agents. One got `/declutter`, the other "Make this cleaner". Counts are for the whole page as it first opens: before, then plain, then the skill.

| Screen | Boxes | Boxes inside boxes | Words | Two blind votes |
|---|---|---|---|---|
| [Vaultrow, nightly server backups](examples/backups) | 36 → 15 → 4 | 20 → 4 → 0 | 890 → 620 → 535 | skill, clearly; skill, clearly |
| [Kilnhand, pottery kilns](examples/kiln) | 20 → 11 → 3 | 8 → 1 → 1 | 954 → 661 → 518 | skill, clearly; skill, clearly |
| [Paydrum, payroll](examples/payroll) | 26 → 10 → 6 | 12 → 1 → 3 | 847 → 459 → 447 | skill, clearly; skill, clearly |
| [Hushcast, podcast settings](examples/podcast) | 50 → 16 → 11 | 31 → 4 → 0 | 1246 → 863 → 706 | skill, clearly; skill, clearly |
| [Tidewick, ferry travel](examples/ferry) | 20 → 11 → 3 | 9 → 2 → 0 | 534 → 298 → 179 | skill, clearly; skill, clearly |
| [Loopmile, learning to run 10 km](examples/run) | 24 → 8 → 6 | 10 → 0 → 0 | 557 → 329 → 272 | plain, a little; skill, a little |

The skill's version got 11 of 12 votes.

A separate agent then compared the code of each result with the original, fact by fact:

| | Plain | Skill |
|---|---|---|
| Facts and actions gone, out of about 1104 | 20 | 11 |
| Places where something now needs a click | 3 | 26 |
| Small things added or changed that nobody asked for | 1 | 14 |
| Average time | 3.8 min | 5.2 min |
| Average price at list prices | $1.27 | $1.65 |

What the skill lost:

- Kilnhand: Queue rule: check the note on each firing before its load day
- Paydrum: Taxes include employer as well as employee social contributions (now only "social contributions")
- Hushcast: Explanation that a digest groups non-urgent emails into one message
- Hushcast: Note that ticking a checklist item does not change the show
- Hushcast: Directories and apps pull the RSS feed automatically
- Hushcast: Description is shown in directories and on the show page
- Hushcast: Show type meaning: stand-alone (Episodic) or heard in order (Serial)
- Hushcast: Listener comments appear on the show page (location dropped)
- Hushcast: Storage counts audio and transcripts (only original masters are mentioned)
- Hushcast: Wrenfield's rejection message saying the cover art is 1,400 px wide (it contradicted the 1,200 px copy in the original)
- Tidewick: Why to arrive early: time to park, collect the boarding pass and reach gate B4

## Two new screens

Built from a request, with and without the skill. No original to compare with.

| Screen | Boxes | Words | Two blind votes |
|---|---|---|---|
| [Combwell, beekeeping](examples/hive) | 5 → 1 | 167 → 148 | skill, a little; skill, a little |
| [Cueline, cues in a theatre](examples/cues) | 1 → 0 | 302 → 246 | skill, a little; skill, clearly |

## Changed after this round

The round above showed three weak spots: a quieter warning, lost explanations and a big thing that was too big. So eight lines of the skill were tightened. Consent wording, limits and what an option does now count as facts. Stop, cancel and undo stay out of menus. A warning keeps its colour and weight. The big thing has an upper size.

The file in this repository is that newer version. It ran once on the three screens where the weak spots showed, against the same plain results. The pictures and tables above are from before the change.

| Screen | Boxes | Words | Facts and actions gone | Two blind votes |
|---|---|---|---|---|
| [Kilnhand](examples/kiln/declutter-now.html) | 3 → 2 | 518 → 609 | 1 → 0 | skill, clearly; skill, clearly |
| [Hushcast](examples/podcast/declutter-now.html) | 11 → 5 | 706 → 395 | 8 → 1 | skill, clearly; skill, clearly |
| [Loopmile](examples/run/declutter-now.html) | 6 → 8 | 272 → 275 | 0 → 0 | skill, a little; skill, a little |

Each arrow goes from the version tested above to the one here.

- The kiln's door warning is back at the top of the page. Both judges now call that first window dense, and both still say the warning reads less like one without its banner.
- On the running app both judges still said the plain version makes the purpose clear sooner.
- The podcast settings now start with seven sections closed. That run also took longest, 8.5 minutes and $2.56.
- The other five screens were not run again.
- The fact check is not exact. The same plain podcast page was said to lose 6 things the first time and 9 the second.

## How it was done

- **The cluttered screens.** Claude Haiku 5.5 built each one from a feature list. Then it got one round of "customers asked for" changes: explain each section, show every status, add a summary. So they are cluttered on purpose. Both requests are below, and each ended with "Invent every name: no real companies, brands, ships or places." Claude Opus 5.6 tried first, but its screens were tidier and used real company names, so they were not used.
- **The agents.** Each run was a new Claude Code session in an empty folder, with no personal settings. It had the screen, a command that takes a picture of it and, in one of the two, this skill.
- **The votes.** Another fresh Claude Opus 5.6 saw pictures of the original, A and B, and was not told what made them. It was asked what it sees first, which one makes the purpose clear sooner, which one is better made, what is wrong with each, what a user would miss, and which one it would ship and by how much. The vote is the last answer. A second judge got them the other way round. On the two new screens there was no original to show.
- **All numbers and votes** are in [results.json](results.json). In its fact check, A is the plain result and B is the skill's.
- **A box** is an element of at least 60 by 28 pixels with a visible edge, fill or shadow. Buttons and fields do not count, and neither does the page itself.
- **Three rounds, then a check.** The skill was changed after the first two, each time on what these same six screens showed, and the tables here are from the third. So the skill was tuned on the screens it is tested on, and "make this cleaner" was not. It won all 12 votes in both earlier rounds too. Round one hid facts, made buttons look like plain text and lost the scales of charts. Round two added advice the screen never had. The plain results are from round one and were not run again.

## The requests

<details><summary>Vaultrow, nightly server backups</summary>

> Build the overview page of Vaultrow, a web app that watches the nightly backups of a company's servers (1280 px wide). Light theme, slate and cobalt blue. It should have: overall health, how many backups succeeded, warned and failed last night, storage used, a table of 14 servers with last backup, duration, size, retention, next run and status, two failed backups with their error and a retry button, a chart of the last 30 nights, filters and search, the recent activity log, restore and run-now actions, and navigation. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: new admins were unsure, so explain each section in a line; show the status of every server clearly with its type and location; make retry, restore and run now easy to find; add a summary of the key numbers at the top, a tip about testing restores and the time of the last check. Keep everything that is there.

</details>

<details><summary>Kilnhand, pottery kilns</summary>

> Build the dashboard of Kilnhand, a web app that watches the kilns of a pottery studio (1280 px wide). Dark theme with ember orange. It should have: the kiln that is firing now with its temperature, target, program, current segment and time left; the firing curve, planned against real; hold, skip segment and stop controls; the other two kilns and their state; the firing queue; alerts, one of them a thermocouple reading that drifts; energy used and its cost; recent firings with results; who is on duty; and navigation. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: volunteers did not know what each panel is for, so explain each one in a line; show the status of every kiln, segment and firing clearly; make hold, skip and stop easy to find; add a safety reminder, the kiln door state and a summary of today's numbers at the top. Keep everything that is there.

</details>

<details><summary>Paydrum, payroll</summary>

> Build the "Run payroll" page of Paydrum, a web app small companies use to pay their staff (1280 px wide). Cream background with a deep green accent. It should have: the steps of the run, the pay period and pay date, the total to be paid with the breakdown into net pay, taxes and pension, the bank account it comes from, a table of 9 employees with hours, gross, deductions, net and status, two warnings to look at (a missing bank account and unusual overtime), changes since last month, notes, the deadline for approving, and buttons to approve, save a draft, export and preview payslips. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: first-time users were unsure, so explain each section in a line; show the status of every employee and step clearly; make approve, save draft, export and preview easy to find; add a summary of the key numbers at the top, a reminder that approval cannot be undone and who approved last month. Keep everything that is there.

</details>

<details><summary>Hushcast, podcast settings</summary>

> Build the show settings page of Hushcast, a web app for hosting podcasts (1280 px wide). Soft plum on a warm grey background. It should have: the show's cover, title, description, category, language and explicit content switch; the web address and RSS feed with copy buttons; where the show is distributed (4 directories, one with a problem); default episode settings; ads and monetisation switches; team members with roles; email notifications; the plan with its usage; and a danger zone to transfer or delete the show. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: new hosts were unsure, so explain each setting in a line; show the status of every directory, team member and switch clearly; make save, preview and copy easy to find; add a checklist of what is still missing, a tip about cover art and a summary of the show's numbers at the top. Keep everything that is there.

</details>

<details><summary>Tidewick, ferry travel</summary>

> Build the home screen of Tidewick, a phone app for people who travel by ferry (390 px wide). Navy with a signal orange accent. It should have: the next crossing with route, departure time, gate and a countdown; the boarding pass with its QR code; the car booked on it; a notice that the crossing runs 15 minutes late; sea conditions; the next two bookings; loyalty points and tier; quick actions to change the booking, add a passenger, add a vehicle and contact the port; the latest receipts; a help section; and a tab bar. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: people did not understand what each section is for, so explain each one in a line; show the status of every booking, the car and the passengers; make change booking, add passenger and contact port easier to find; add a reminder to arrive early, and the price paid. Keep everything that is there.

</details>

<details><summary>Loopmile, learning to run 10 km</summary>

> Build the Today screen of Loopmile, a phone app that trains people for their first 10K (390 px wide). Bright and sporty, coral and yellow. It should have: a greeting, the streak, today's run with its intervals and a start button, progress in the 10 week plan, this week's distance against the goal, a chart of the last 7 days, recent badges, a coach tip, the shoes and how worn they are, the weather for the run, friends' activity, options to swap or skip today's run, and a tab bar. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Make it look modern and professional.

> The page in screen.html was shown to a few customers. Change it in place with what they asked for: new runners did not know what the words mean, so explain intervals, pace and streak; show the status of every day; make start, swap and skip easy to find; add calories, a heart rate zone and a weekly challenge; make the badges stand out. Keep everything that is there.

</details>

<details><summary>Combwell, beekeeping</summary>

> Build the hive screen of Combwell, a phone app for hobby beekeepers (390 px wide). Honey yellow and charcoal. It should have: the hive's name and place, its weight and how it changed over the last 14 days, the temperature inside, the queen's age and when she was last seen, the last inspection with notes, a warning that the hive may swarm soon, tasks due this week, the honey harvested this year, the weather for opening the hive, a button to start an inspection, buttons to log feeding and treatment, photos, and a tab bar. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Invent every name: no real companies, brands or places.

</details>

<details><summary>Cueline, cues in a theatre</summary>

> Build the live show page of Cueline, a web app a theatre stage manager uses to run the cues during a play (1280 px wide). Dark, with a green accent. It should have: the cue that is next with its number, department and instruction, a GO button, the cues before and after it, the script line it hangs on, the running time and time to the interval, the state of each department (lights, sound, fly, stage crew) with one not ready, a hold and a back button, notes for tonight, the calls to actors that are due, a log of what has been fired, and navigation. One self-contained file, screen.html: inline CSS, a little inline JS if it needs it, no external files, fonts or images. Fill it with realistic data. Invent every name: no real companies, brands or places.

</details>
