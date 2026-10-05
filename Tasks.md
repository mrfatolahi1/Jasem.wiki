# Tasks (`jasem todo`)

`jasem todo` is the task manager. A task has a **title**, and optionally a
**deadline**, **priority**, and **tags**, each set with an option; everything
else is for viewing, searching, completing, and editing.

> `task` and `tasks` are accepted as aliases for `todo`, so
> `jasem task "…"` works too.

## Adding a task

Anything that isn't a known view or verb is a new task's title:

```text
$ jasem todo "pay rent" -d "next friday" -p high -t finance
✓ added #1: pay rent
  priority=high  deadline=2026-06-19  tags=finance

$ jasem todo review Ali PR -d tomorrow -t work
✓ added #2: review Ali PR
  priority=medium  deadline=2026-06-17  tags=work
```

| Option | Sets | Values |
|--------|------|--------|
| `-d`, `--due`, `--date` | deadline | a date (`fri`, `tomorrow`, `+3d`, `june 20`, `2026-07-01`, …) — see [[Dates and Values]] |
| `-p`, `--priority` | priority | `high` · `medium` (default) · `low`, or `h` · `m` · `l` |
| `-t`, `--tag`, `--tags` | tags | repeat (`-t work -t urgent`) or comma-separate (`-t work,urgent`) |

* The **title is stored exactly as typed** — nothing is read out of it, so
  `"call the friday team"` gets no deadline.
* Unquoted words are joined into the title, and options can go anywhere.
* A bad value (an unknown priority, an unreadable date) is reported and the task
  is **not** added.

### Titles that start with a command word

If your task literally starts with a word like `list`, `done`, `edit`, or `rm`,
jasem would treat it as a verb. Quote the whole title, or use `add`:

```sh
jasem todo add done the dishes -d tonight    # adds "done the dishes"
jasem todo "list everyone for the party"     # quoted: adds, doesn't list
jasem todo -- -v flag is broken              # -- ends options
```

Quoting also keeps shell metacharacters (`& ! * ( )`) literal.

## Viewing tasks

A bare `jasem todo` shows open tasks, soonest deadline first:

```text
$ jasem todo
 Open tasks ──────────────────────────────────────────────
 ●  1  ⚑ high  in 4d  pay rent      #finance  today
 ●  2    med   today  call dentist  #health   2d
 ──────────────────────────── 2 open  ·  1 due today
```

The columns are: bullet, id, priority, **relative deadline**, title, tags, and
**age** (how long ago it was created). Deadlines render as `today`, `tomorrow`,
`in 4d`, `in 2w`, `overdue`, etc.

| Command | Shows |
|---------|-------|
| `jasem todo` | open tasks (same as `list`) |
| `jasem todo list` *(alias `ls`)* | open tasks |
| `jasem todo today` | tasks due today |
| `jasem todo week` | tasks due within the next 7 days |
| `jasem todo overdue` | past deadline and not done — shown in **red** |
| `jasem todo all` | everything, including completed tasks |
| `jasem todo @work` | any of the above, in a named list — see [Multiple lists](#multiple-lists) |

### Filtering a view by category

Add `-t` to any view to keep only tasks that have **all** the tags given:

```sh
jasem todo list -t work            # open tasks tagged work
jasem todo list -t work -t urgent  # open tasks tagged BOTH work and urgent
jasem todo all -t finance          # all tasks (incl. done) tagged finance
```

### Listing categories

```text
$ jasem todo tags
Categories — open tasks
    3  #work
    1  #finance
    1  #health
```

Counts cover **open** tasks only.

## Searching

`find` (alias `search`) matches text in a task's **title or tags**,
case-insensitively:

```sh
jasem todo find rent
jasem todo find "ali pr"
```

## Completing tasks

Mark one or more tasks complete by id (the `#` shown in any view of that list):

```text
$ jasem todo done 1
✓ completed: #1 pay rent  · default

$ jasem todo done 2 3 5        # several at once
```

Every confirmation names the list it acted on. Ids restart in each
[list](#multiple-lists), so a task that is already complete is reported as
`already done:` rather than completed again — usually a sign the id belongs to
another list.

Completed tasks disappear from the open views but remain in `jasem todo all`.

## Deleting tasks

Permanently remove tasks by id (`rm`, or the aliases `remove`/`del`/`delete`):

```text
$ jasem todo rm 4
✓ removed: #4 renew passport  · default

$ jasem todo rm 4 5 6
```

> Deletion is permanent. If you only want it out of your open list, use `done`
> instead — or, because everything is plain text, recover the row from git or a
> backup of `~/.jasem/tasks.md`.

## Editing a task

`edit` takes a task id and the options to change — the same options as adding,
plus `--title`. Several fields can change at once:

```sh
jasem todo edit 3 -p high
jasem todo edit 3 -d "next friday" -p low
jasem todo edit 3 --title "pay rent and utilities"
jasem todo edit 3 -t work -t finance       # replaces the tag set
```

**Clearing a field** — `-d none` removes the deadline and `-t none` removes all
tags (`clear`, `-`, `n/a`, … work too):

```sh
jasem todo edit 3 -d none -t none
```

(`priority` can't be cleared — every task is `high`, `medium`, or `low`.)

Every value is checked before anything is saved, so if one is wrong
(`-p urgent`), the task is left exactly as it was.

> `set` has been replaced by `edit`; `jasem todo set …` now shows the new form
> instead of doing anything.

## Multiple lists

Tags group tasks by topic; **lists** keep them apart entirely. Prefix any `todo`
command with `@<list>` and it runs against that list alone:

```sh
jasem todo @work "ship the release" -d fri -p high
jasem todo @work                 # only work's open tasks
jasem todo @work overdue         # every view works the same way
jasem todo @work done 3
jasem todo @work edit 3 -p high
```

The selector is always the **first** argument, and never contains a space — so
`jasem todo "@ali review the PR"` still adds an ordinary task. The one exception
is `done` and `rm`, whose arguments are only ever ids, so the selector may also
sit among them: `jasem todo done @work 3`.

The selection lasts for that one command. `jasem todo @work` followed by
`jasem todo done 3` completes #3 in the **default** list — repeat the `@work`
(or set `JASEM_LIST`) to stay in a list.

A list comes into being with its first task, in its own file:

```text
$ jasem todo @work "ship the release" -d fri
✓ created list @work
✓ added #1: ship the release
  priority=medium  deadline=2026-09-04
```

Each list numbers its tasks from 1, independently — `#3` in `@work` and `#3` in
the default list are different tasks.

### Seeing your lists

```text
$ jasem todo lists
Task lists
  •   2 open  default         3 total
      5 open  @work           9 total
      1 open  @personal       1 total
  add to a list with jasem todo @work "…"
```

The `•` marks the list you're currently in. A name with no file yet is reported
rather than shown empty, so a typo doesn't look like an empty list:

```text
$ jasem todo @wrok
no list named 'wrok'
  see jasem todo lists  ·  a list is created by its first task
```

### Moving tasks between lists

```sh
jasem todo move 3 work           # from the default list into work
jasem todo @work move 1 2 home   # several at once
```

The task keeps everything but its id, which is renumbered for its new list.

### Choosing a default list

`JASEM_LIST` makes a list the one you get without typing `@`:

```sh
export JASEM_LIST=work
jasem todo                       # work's open tasks
jasem todo @personal             # still reachable per-command
jasem todo @default              # the original unnamed list
```

`@default` (or `@-`) always means the unnamed list. List names may contain
letters, digits, `-` and `_`.

## Where tasks are stored

The default list lives in `~/.jasem/tasks.md` as a Markdown table you can
hand-edit; each named list is a sibling file, `tasks-<name>.md`. See
[[Data Files]] for the exact column layout.

## See also

* [[Dates and Values]] — every date and option value jasem understands
* [[Command Reference]] — the one-page cheat-sheet
* [[Time Tracking]] and [[Spending]] — the sibling namespaces
