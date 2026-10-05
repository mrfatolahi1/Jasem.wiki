# Time Tracking (`jasem track`)

`jasem track` is a lightweight time log. Each entry has a **duration**, a
**work description**, a **date**, and a **tag**; you can then list and report
on them.

## Logging time

Give the duration first, then what you worked on, then any options:

```text
$ jasem track 1h45m "debugging the parser" -d yesterday -t work
✓ tracked #1 1h 45min · debugging the parser · 2026-06-16 · #work

$ jasem track 30m emails
✓ tracked #2 30min · emails · today · #work
```

| Option | Sets | Default |
|--------|------|---------|
| `-d`, `--date` | the day the work happened | today |
| `-t`, `--tag` | the category | `work` |

* The **duration** is its own argument: `2h`, `45m`, `1h30m`, `1.5h`, `"1h
  30min"`, or a bare number (minutes). See [[Dates and Values]].
* The **work** is stored exactly as typed; unquoted words are joined.
* For past days use `yesterday`, `-2d`, or `last mon` — a bare `mon` is the
  *next* Monday.
* Logging prints the new entry's **id**.

If the first argument isn't a duration, or there's no work description, jasem
says so and logs nothing:

```text
$ jasem track "1h30min code review, work"
couldn't read a duration from '1h30min code review, work'
  usage: jasem track <duration> "<work>" [-d DATE] [-t TAG]
```

## Listing entries

```text
$ jasem track list
 Time entries ────────────────────────────────────
  1  2026-06-16  1h 45min  debugging the parser  #work
  2  2026-06-17  30min     on emails             #work
```

`list` accepts an optional **period** and an optional `-t` **tag** filter:

```sh
jasem track list                    # all entries (the default period)
jasem track list week               # last 7 days
jasem track list month              # last 30 days
jasem track list today              # just today
jasem track list week -t work       # last 7 days, only #work
jasem track list -t personal        # everything tagged personal
```

**Periods:** `today` · `week` (last 7 days) · `month` (last 30 days) · `all`.
For `list`, the default is **`all`**.

## Listing categories

```text
$ jasem track tags
Categories — time
    5  #work
    2  #personal
```

## Reports

`report` aggregates a period into totals, a by-tag breakdown, a day-by-day
timeline, and your top activities — with a period-over-period trend:

```sh
jasem track report               # defaults to the last 7 days (week)
jasem track report month         # last 30 days
jasem track report today
jasem track report all
jasem track report week -t work  # last 7 days, only #work
```

**Periods** are the same as for `list`, but `report` **defaults to `week`**. The
trend compares the chosen window against the equally long window just before it
(an `all` report has no prior window, so no trend is shown).

## Correcting entries

### Edit an entry

`edit` takes an entry id and the options to change — `-d` and `-t` as when
logging, plus `--time` and `--work`:

```sh
jasem track edit 3 --time 1h30m
jasem track edit 3 --work "reviewing the PR"
jasem track edit 3 -d yesterday -t personal
```

`--time` is stored in the canonical `1h 30min` form. `-t none` resets the tag
to the default `work`. Every value is checked before anything is saved, so an
unreadable one leaves the entry unchanged.

### Delete entries

```text
$ jasem track rm 2
✓ removed 1 time entry

$ jasem track rm 2 3 4         # several at once
```

(`remove`, `del`, `delete` all work too.)

## Where time is stored

Entries live in `~/.jasem/timelog.md` as a hand-editable Markdown table — see
[[Data Files]].

## See also

* [[Dates and Values]] — durations and dates in detail
* [[Spending]] — the parallel `jasem acc` namespace works the same way
* [[Command Reference]] — the cheat-sheet
