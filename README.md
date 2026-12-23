# Project Timeline (Gantt)

**Current version:** 1.7 (2026-12-22). Each file shows its version, release date and what changed on the ReadMe tab (VERSION section).

A dynamic Gantt chart in plain Excel. Type tasks, their level, durations and predecessors: WBS numbers, dates, summary bars, milestones and the timeline draw themselves.

A free tool from **[Stronghold Consulting Group](https://strongholdconsulting.group/)**. No macros, licensed under CC BY 4.0.

## Downloads

Click a file name to download it. These links always give the newest version.

| File | What it is |
|---|---|
| [`Project_Timeline_Gantt_BLANK.xlsx`](https://github.com/StrongholdConsultingGroup/project-timeline-gantt/raw/main/Project_Timeline_Gantt_BLANK.xlsx) | Empty file: start here |
| [`Project_Timeline_Gantt_EXAMPLE.xlsx`](https://github.com/StrongholdConsultingGroup/project-timeline-gantt/raw/main/Project_Timeline_Gantt_EXAMPLE.xlsx) | The same file filled in with a fictional plant control system upgrade, to explore |

## What it does

- **Like MS Project:** columns in MS Project's order, and predecessors in the same style: 5, 5+3 (lag), 5-2 (lead) or 5,7. Each task keeps a fixed ID, so you can add tasks in the middle (right-click the row that should end up below > Insert, copy any task row, paste into the blank row, type over) without breaking any links.
- **Automatic WBS** up to five levels; any row with deeper rows under it becomes a summary that rolls up dates and % complete.
- **Dynamic:** change one duration and every task after it moves; weekends and public holidays are skipped (Alberta, Quebec, Massachusetts, Ohio, Rhode Island or Virginia calendars, plus your own days off). Successors list automatically, and a task waiting on an unfinished predecessor says so.
- **Timeline** in days, weeks, months or quarters (each year shown as one labelled block), with today highlighted, month lines and big milestone diamonds.
- **Baseline and progress:** % complete shades each bar, a line shows the baseline, and Days late counts the slip.
- **Portfolio view:** one project per row with a typed start (Start no earlier than) and a Fixed finish date, Duration left blank, to see several projects' timelines together.
- **Milestone View:** level-1 phases and every milestone by month on one page, for steering committees.

Every file has a **ReadMe** tab, a step-by-step **How To** tab, a choice of colour scheme and entry-cell colour, column labels (required, optional, if needed, automatic), notes on every column heading, an open Schedule tab (insert, delete and format rows freely; a typed-over formula turns its row red), and protected guide and settings tabs (no password).

## Four ways to use it

1. **Project with phases.** Level 1 rows are phases (Design, Build, Test) with no dates of their own; they become summary bars over the rows beneath. Level 2 rows are tasks with a Duration and Predecessors (5, 5+3 or 5,7). Gates are Type = Milestone with 0 days. The Milestone View shows phases and milestones on one page.
2. **Simple project, no phases.** Every row at Level 1: tasks with a Duration and Predecessors, milestones with 0 days.
3. **Program of several projects.** Level 1 rows are the projects; Level 2 rows under each are its phases, key tasks or milestones, so each project rolls up to one bar. Link across projects with Predecessors. Where a project only has agreed dates, use Start no earlier than and Fixed finish instead of durations.
4. **Portfolio timeline (dates only).** One row per project, all at Level 1, Duration blank. Type the start in **Start no earlier than** and the end in **Fixed finish**. Put the earliest start in Settings > Project start date, choose **Quarters** or **Months**, and set **Colour bars by progress = No** so the bars show timing only. Blank rows between groups are fine.

**Copying data in:** always use **Paste Special > Values** (Ctrl+Alt+V, V, Enter). A normal paste brings the other file's formatting and named settings, and Excel asks "The name ... already exists" (click Yes to All). Type dates, not formulas, in the table: a formula typed into a table column fills the whole column (click the lightning-bolt icon > Undo Calculated Column).

## Requirements

Microsoft 365, or Excel 2021 or later, on Windows or Mac. Excel for the web works for viewing and typing. No macros, nothing to install.

## Quick start

1. Download `Project_Timeline_Gantt_BLANK.xlsx`.
2. Open it and follow the **How To** tab.

## Licence

© 2026 Stronghold Consulting Group. Created by Marshall Stawart.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt these files, including commercially, if you credit Stronghold Consulting Group, link to the licence, and say if you made changes. The files are provided as is, without warranty.

## Version history

| Version | Date | Notes |
|---|---|---|
| 1.0 | December 2026 | First release. |
| 1.1 | December 2026 | New Fixed finish column (start and end dates can drive a bar, for portfolio views). Bars have a small gap between rows. Fixed: a task with 0% complete no longer shows a dark "done" block at its start. |
| 1.2 | December 2026 | New Quarters timeline view (15 years across, with the year above each Q1). |
| 1.3 | December 2026 | Settings: Colour bars by progress (Yes/No) for timing-only views. ReadMe and How To: four ways to use the tool, and Paste Special > Values guidance. |
| 1.4 | December 2026 | Timeline header: years (Months and Quarters views) and months (Days and Weeks views) now show as shaded bands that span their columns, with a dark line at each new year. Months view starts at a quarter, Quarters view at January. |
| 1.4 fix | December 2026 | Fixed: month and year divider lines and the baseline line under each bar now draw (they were missing in Excel). Year lines show in every view and run through the bars. |
| 1.4 fix 2 | December 2026 | Days and Weeks views: month names now sit in the column headings where each month starts (the shaded band only appears in Months and Quarters views, where it lines up with whole years). |
| 1.4 fix 3 | December 2026 | Legend is now a single compact picture above the timeline, with space between it and the year band. Month lines are lighter so the black new-year line stands out. |
| 1.4 fix 4 | December 2026 | Months and Quarters views: each year is one boxed, shaded block with the year centred across it, and the year line runs from the band down through the bars. Both views now start in January. |

| 1.5 | 2026-12-17 | Year blocks line up with the year line in Months and Quarters views (also when no start date is set), in one band row right above the months. Help text under the title on one line. Holiday calendars for Alberta, Quebec, Massachusetts, Ohio, Rhode Island and Virginia (2026 to 2030) on a new Holidays tab: pick one or two on Settings and add your own days off. New VERSION section on the ReadMe. |
| 1.6 | 2026-12-22 | Rows can be added in the middle of the plan, like MS Project: each task now keeps a fixed ID (filled in 1 to 150) that never changes when rows move, and predecessors look tasks up by ID. Copy a row and use Insert Copied Cells; the next free ID shows above the table. New red flags for a duplicate or missing ID, a predecessor ID that does not exist, and a row typed without its formulas. |
| 1.6.1 | 2026-12-22 | Fix: WBS numbers and summary rows now stay right when a row is inserted directly above or below them (rows no longer point at the old neighbouring row). Insert instructions corrected for Excel: Insert a row, then copy the row above and Paste Special > Formulas (Excel does not allow Insert Copied Cells in a table). Next free ID now in orange above the table. |
| 1.6.2 | 2026-12-22 | Level 1 milestones (key gates, project end) are now shaded blue like phases. A milestone with rows under it is flagged red, since a milestone cannot be a summary. |
| 1.6.3 | 2026-12-22 | New Gate type: a key decision milestone that is shaded blue at any level, so gates inside a phase stand out without breaking the phase (a level 1 row always starts a new top-level section). |
| 1.6.4 | 2026-12-22 | Rows can now be inserted above the first task: formulas, colours and drop-downs all include the new row. Instructions simplified: insert, copy any neighbouring task row, Paste, type over. |
| 1.6.5 | 2026-12-22 | New Phase type for heading rows. A Phase with no rows under it is flagged red, as is a milestone or gate with rows under it. |
| 1.6.6 | 2026-12-22 | Predecessors, Start no earlier than and Fixed finish typed on a phase row now turn red: phases take their dates from the rows under them, so these belong on the first task of the phase. |
| 1.6.7 | 2026-12-22 | How To rewritten for building the plan: what makes a row blue and why to outline phases first, Gates for decisions inside a phase, links on tasks not phases, adding a row anywhere (including above the first task) step by step, and adding at the end. |
| 1.6.8 | 2026-12-22 | Fix: inserting a blank row directly under a phase no longer causes a circular reference (the phase now finds the row below it by position). Insert steps reworded: right-click the row number of the task that should end up below the new row > Insert; copy any task row; paste into the blank row; type over it. |
| 1.7 | 2026-12-22 | Schedule tab no longer protected: insert, delete and format rows freely (typed-over formulas still turn the row red). New How To step for deleting rows; tasks left with no phase after a delete are flagged. A link to the phase a row sits in is ignored and shown red instead of causing a circular reference. Tested: 192 insert combinations (every type into every type, top/middle/end, levels 1 and 2) and 5 delete cases. |
