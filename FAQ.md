# FAQ & Troubleshooting

## Do I need an internet connection?

No. jasem is fully offline: every command reads and writes the Markdown files in
`~/.jasem/` and nothing else.

## `jasem: command not found`

The script isn't on your `PATH`. If you used pipx, run `pipx ensurepath` and open
a new shell. If you used `pip install --user`, add your user-base bin directory
(e.g. `~/.local/bin`) to `PATH`. See [[Installation]].

## I typed the whole thing in one sentence and nothing was parsed

jasem no longer reads deadlines, priorities, or tags out of your text — the
text is stored exactly as typed and fields come from options:

```sh
jasem todo "pay rent" -d "next friday" -p high -t finance
jasem track 1h30m "code review" -t work -d yesterday
jasem acc 50k "lunch with the team" -t food
```

If a task went in with everything in its title, fix it in one go:
`jasem todo edit 3 --title "pay rent" -d fri -p high -t finance`. See
[[Dates and Values]].

## jasem says it couldn't read a date, duration, or amount

Nothing was saved. Check the value against [[Dates and Values]]:

* Dates with spaces must be quoted: `-d "next friday"`. One-word forms like
  `-d fri`, `-d +7d`, or an explicit `YYYY-MM-DD` need no quotes.
* `track` and `acc` start with the duration or amount **as its own argument**:
  `jasem track 1h30m code review`, not `jasem track "1h30m code review"`.

## My task starts with a word like "list" or "done"

That word is read as a command. Quote the whole title, or use `add`:

```sh
jasem todo "done the dishes" -d tonight
jasem todo add list everyone for the party
```

Time and spending entries start with a duration or amount, so they never clash
with a command. See [[Tasks]].

## Where did `set` go?

It became `edit`, which takes the same options as adding and can change several
fields at once: `jasem todo edit 3 -p high -d fri`,
`jasem track edit 3 --time 2h`, `jasem acc edit 3 --amount 60k`.

## I deleted something by accident

`rm` is permanent within jasem. But your data is plain text in `~/.jasem/`, so if
you version-control or back up that directory you can recover the row from git or
a backup. A periodic `git commit` in `~/.jasem` is the simplest safety net — see
[[Data Files]].

## How do I change where my data lives?

Set `JASEM_DIR` (or the per-file `JASEM_FILE` / `JASEM_TRACK_FILE` /
`JASEM_SPEND_FILE`). Point it at a synced or version-controlled folder to back up
or share. See [[Configuration]].

## Can I edit the Markdown files directly?

Yes — keep the column order and give each row an integer id. jasem reads your
changes on the next command. See [[Data Files]].

## How do I work in the Persian (Jalali) calendar?

`export JASEM_JALALI=true`. Dates are shown and typed in Jalali while staying
Gregorian on disk. See [[Jalali Calendar]].

## The output has no colour / too much colour

Colour is automatic on a terminal. Set `NO_COLOR` to force plain text, or
`FORCE_COLOR` to keep colour when piping. Recolour the accent with
`JASEM_ACCENT`. See [[Configuration]].

## What's the difference between `done` and `rm`?

`done` marks a task complete — it leaves the open views but stays in
`jasem todo all`. `rm` deletes it permanently. There is no "done" for time or
spending entries; correct them with `edit` or delete with `rm`.

## What currency does `jasem acc` use?

None — it sums plain numbers and never assumes a symbol. Pick a unit (toman,
dollars, cents) and stay consistent. See [[Spending]].

## Which version do I have?

```sh
jasem version
```

## See also

* [[Command Reference]] — every command at a glance
* [[Home]] — the wiki index
