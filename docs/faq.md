# FAQ

[← Back to README](../README.md)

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
