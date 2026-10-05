# Command Reference

A one-page cheat-sheet of every jasem command. For the same thing inside your
terminal, run **`jasem help`**.

## Top level

```text
jasem                      the dashboard (no args) — offline summary
jasem help                 the full built-in reference   (-h, --help)
jasem version              the installed version          (-v, --version)
jasem <todo|track|acc> …   the three namespaces (below)
```

`todo` also answers to `task` and `tasks`.

## Tasks — `jasem todo`

```text
jasem todo "<title>" [-d DATE] [-p PRIO] [-t TAG]...   add a task
jasem todo add "<title>" [options]   add a title that starts with a command word

jasem todo                     open tasks, soonest deadline first
jasem todo list [-t TAG]...    same; keep tasks with all the tags   (alias: ls)
jasem todo today               due today
jasem todo week                due within the next 7 days
jasem todo overdue             past deadline, not done (red)
jasem todo all [-t TAG]...     everything, including completed
jasem todo tags                categories in use (open tasks), with counts
jasem todo find "<text>"       search titles & tags          (alias: search)

jasem todo done <id>…          mark task(s) complete   (also: done @<list> <id>…)
jasem todo rm <id>…            delete task(s)        (aliases: remove, del, delete)
jasem todo edit <id> [--title T] [-d DATE] [-p PRIO] [-t TAG]...   change fields
```

**Options:** `-d` (`--due`, `--date`) deadline · `-p` (`--priority`)
`high`·`medium`·`low` or `h`·`m`·`l` · `-t` (`--tag`, `--tags`) tag, repeatable
or comma-separated · `--title` (edit only).

```text
jasem todo "pay rent" -d fri -p high -t finance
jasem todo edit 3 -p high
jasem todo edit 3 -d "next friday"
jasem todo edit 3 -d none                 # clear it
jasem todo edit 3 -t work -t finance      # replace tags
```

### Named lists

```text
jasem todo @<list> …           run any todo command above against a named list
jasem todo lists               every list, with open counts
jasem todo move <id>… <list>   move task(s) to another list      (alias: mv)
jasem todo @default            the unnamed list                  (alias: @-)
```

The `@<list>` selector is always the **first** argument. `JASEM_LIST` sets the
list used when it is omitted. See [[Tasks]].

```text
jasem todo @work "ship the release" -d fri -p high
jasem todo @work overdue
jasem todo @work move 1 2 personal
```

## Time — `jasem track`

```text
jasem track <duration> "<work>" [-d DATE] [-t TAG]   log time (prints the id)

jasem track list [period] [-t TAG]     logged entries        (default period: all)
jasem track tags                       categories in use, with counts
jasem track report [period] [-t TAG]   totals · by-tag · timeline · top activities
                                                             (default period: week)
jasem track rm <id>…                   delete entries   (remove, del, delete)
jasem track edit <id> [--time D] [--work W] [-d DATE] [-t TAG]   change fields
```

```text
jasem track 1h30m "code review" -t work
jasem track 45m emails -d yesterday
jasem track edit 3 --time 1h30min
jasem track edit 3 --work "reviewing the PR" -t personal
```

## Spending — `jasem acc`

```text
jasem acc <amount> "<title>" [-n NOTE] [-d DATE] [-t TAG]   record spending

jasem acc list [period] [-t TAG]       recorded spending     (default period: all)
jasem acc tags                         categories in use, with counts
jasem acc report [period] [-t TAG]     totals · by-tag · timeline · top spends
                                                             (default period: week)
jasem acc rm <id>…                     delete record(s)  (remove, del, delete)
jasem acc edit <id> [--amount A] [--title T] [-n NOTE] [-d DATE] [-t TAG]
```

```text
jasem acc 50k "lunch with the team" -t food
jasem acc edit 3 --amount 60k
jasem acc edit 3 --title "dinner out" -n "team celebration"
jasem acc edit 3 -d yesterday -t food
```

## Options in general

* Options go anywhere after the subcommand; each takes one value
  (`-d "next friday"`, or `--due="next friday"`).
* `--` ends the options, so the rest is text.
* `-h` / `--help` after a namespace (`jasem todo -h`) shows the full reference.
* Any unknown option or unreadable value is reported and nothing is saved.

## Periods (for `list` / `report`)

```text
today    just today
week     last 7 days
month    last 30 days
all      everything (anchored at your earliest entry)
```

`list` defaults to **all**, `report` defaults to **week**.

## Clear-words (to empty a field)

`none` · `no` · `clear` · `remove` · `-` · `n/a` · `na` · `null`
(`todo -d`/`-t` clear; `track -t` → `work`; `acc -t` → `general`;
`acc -n` → empty).

## Dates (a sampler)

```text
today · tomorrow · yesterday · fri · next fri · last mon · +3d · -2d · +2w ·
+1m · in 3 days · next week · eow · june 20 · 2026-07-01 · none
```

Full grammar: [[Dates and Values]].

## Key environment variables

```text
JASEM_DIR        data directory (default ~/.jasem)
JASEM_LIST       default task list
JASEM_JALALI     true → Persian calendar
JASEM_ACCENT     accent colour name or r,g,b
NO_COLOR         force plain text
```

Full list: [[Configuration]].
