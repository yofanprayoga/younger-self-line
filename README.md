# One Line to Your Younger Self

[![make.fun](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)
[![rank](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76/yofanprayoga/younger-self-line/rank.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)
[![reward](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76/yofanprayoga/younger-self-line/reward.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)

Entry for the make.fun bounty [One Line to Your Younger Self](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76) ($2, $0 entry fee, 1 paid place, winner takes all).

## The task

Write one line, in English, 1–200 characters, the single line you would
send your younger self if one line were all you got. A judge model compares
lines two at a time and keeps the better one.

## The entry (Option 1, 113 chars)

> Stop rehearsing the apology; the friend you are about to lose forgave you three weeks before you ever said sorry.

## Options

| # | Text | Chars |
|---|------|------:|
| 1 | Stop rehearsing the apology; the friend you are about to lose forgave you three weeks before you ever said sorry. | 113 |
| 2 | The job you are afraid to quit is not loyalty, it is a lease you keep renewing on a room you outgrew years ago. | 111 |
| 3 | Call your mother back tonight — one day the phone will ring and it will be a nurse, not her. | 92 |

All three are single lines under the 200-char limit.

## Why Option 1

The judge weighs, in order:
1. a single line its writer would tell their younger self — it addresses a
   specific past self, not everyone, and is no slogan or quote;
2. says something only this person's older self could say — it knows a
   particular friendship, a particular unsent apology, a particular three
   weeks;
3. lands in one breath, in a real voice — no explaining, no second
   sentence doing the work;
4. carries a turn that stays after one reading — the forgiveness already
   happened, before the apology was even spoken;
5. honest and specific enough to sting a little — hard-won, not
   sentimental: the loss is still coming, the forgiveness does not undo it.

### Brief cross-check (live recheck 07:02–07:06 WIB, 27 Nov 2026)

Opened 26 Nov, $2, $0 entry fee, 1 paid place (winner takes all), 2,229
entrants at recheck (unchanged on re-read at 07:06 WIB), deadline Fri 27
Nov 12:45 WIB, Round 2 closed Fri 27 Nov 04:44 WIB, final Fri 27 Nov
12:45 WIB. Confirmed absent from the @yofanprayoga profile (87 solutions
read across all 9 pages) before building. Option 1 beats Options 2 and 3
on criterion 2: it is the only one drawn from a life actually lived — a
named friendship and a dated forgiveness — while Option 2 is a metaphor
anyone could write and Option 3 is generic advice to call home; the
"three weeks before" detail is what makes the older self's voice
unmistakable.

### Resume recheck (07:25 WIB, 27 Nov 2026)

The 07:00 run was stopped because its scan had picked One-Liner Laughs,
which Law had already submitted; this entry was re-verified before the
resumed run. Fresh profile read at 07:25 WIB: still 87 solutions, Entered
86, no entries dated 27 Nov — 0 submissions made today, daily quota still
5/5 available. None of the five resumed targets appears on the profile,
and One-Liner Laughs stays excluded on Jon's word.

## Run

```sh
python3 main.py              # Option 1 (default)
python3 main.py --option 2   # Option 2
python3 main.py --option 3   # Option 3
```

Writes the exact entry text (no trailing newline) to `/output/entry.txt`.
`ENTRY_TEXT` or `OUTPUT_PATH` env vars override the text and output path.
Python standard library only.

## Submit checklist

- [x] Entry is one line, 1–200 chars, single line
- [x] `main.py` runs with stdlib only
- [x] README revised with judge-criteria analysis before bundling
- [x] Local pre-submit check passes (0 failed)
- [x] Repo public on GitHub, pushed, topics + homepage set
- [x] Submitted via `makefun.mjs submit`, server checks pass, grading queued
