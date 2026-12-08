# FAQ

[← Back to README](../README.md)

**Can the official connector do this for me?** Partly. intervals.icu's
[official connector](https://www.intervals.icu/connector/) covers readiness,
wellness, activities, zones and settings, coaching, calendar edits (including
several at once) and workout-library plans, and it works in ChatGPT, Gemini and
other assistants. The main differences:

- **Changing a plan after it's on the calendar.** The connector applies a
  library plan once: it doesn't change existing plans, and editing a library
  workout doesn't change sessions already on the calendar. Here the plan stays
  a file: change it, push again, and changed sessions are updated in place and
  dropped ones removed with `prune`.
- **A diff before every write.** Every change, even moving one session, shows
  you what will happen and waits for your yes.
- **Your own `.zwo` files**, checked before anything is uploaded.
- **Where it runs.** This planner is free and runs on your computer, so it
  works in apps that run local MCP servers (Claude Desktop, Claude Code and
  others), and from a [CLI](cli.md), but not in ChatGPT.

You can use both: this planner only touches its own events. See
[This or the official connector?](../README.md#this-or-the-official-connector)

**Do I need an intervals.icu Supporter plan?** No. It works with a free account.

**Will it touch workouts I added myself?** No. It only sees events carrying its
plan's uid. Races, notes and workouts you added by hand or with other apps are
left alone.

**What if I edit one of its sessions in intervals.icu, or with another app?**
The next push compares each session with the plan on its date, category
(workout or note) and name, the workout's duration (to the second), and, for
notes only, the text. If you moved, renamed or resized a session, the diff
shows it as `~` updated, and applying the push puts it back to match the plan,
workout file included. Changes it doesn't compare go undetected: different
workout steps with the same name and duration, or a different activity type,
stay as you edited them. To change a session for good, change the plan: ask
Claude, or use `move_workout` / `shift_plan`.

**How do I undo?** `delete_plan` removes only the events a plan created
(by default from a year back to two years ahead), and shows you the list in a
dry run first. To roll back an edit, push the earlier `plan.yaml` again
(keeping plans in git makes this easy). Push with `prune` to also remove
sessions the later version added: pruning deletes only from today on, and
keeps past sessions.

**Why is my plan a file on my computer?** So the plan itself is kept, not
just the calendar: week templates, recovery weeks and per-week changes. A new
chat sees what the plan is meant to be without reading every session back from
the calendar, and you can reuse it next season, share the folder or keep it in
git
([more](../README.md#why-a-plan-not-single-workouts)). Only the calendar
events are sent to intervals.icu.

**What are the downsides of a local plan file?**

- It's on that one computer, so you change it from an AI app running there,
  not from your phone or Claude on the web.
- Back it up yourself (git works well).
- If you've set a plans folder, plans have to be saved inside it.
- The file wins: a change made only on the calendar is undone by the next push
  (see above).

**Do I need my own `.zwo` files?** No. Claude writes them for you. Bring your
own if you have them.

**Will the workouts reach Zwift, MyWhoosh or my Garmin?** Yes, through
intervals.icu's usual sync. See [training apps](training-apps.md).

**Running or other sports?** It's built and tested for cycling. A plan's `type`
field (default `Ride`) sets the intervals.icu activity type of its workouts,
and any value is passed through. The `.zwo` check doesn't read `sportType`, so
a run `.zwo` is accepted as long as it uses the supported segments with power
as a fraction of FTP, and it's sent as-is. None of this is tested beyond
cycling.

**ChatGPT?** Not supported, see [Other AI apps](../README.md#other-ai-apps).
