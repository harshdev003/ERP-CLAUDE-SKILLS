---
name: token-budget
description: Spread the weekly Claude usage limit evenly over days and hours so one 5-hour window never burns the whole week. Reads current usage with get_usage, computes a daily and hourly allowance from what is left of the week, says whether I am ahead of or behind pace, and tells me how hard to work for the rest of the day (full speed / lighter / pause). Can also act as a pace guard during long tasks. Trigger on "token budget", "check my tokens", "how much usage is left", "divide my tokens per hour", "daily token limit", "am I over pace", "can I keep working", "usage pace", "budget my week", "/token-budget". Do NOT use for a breakdown of where this session's tokens went (use explain-usage).
---

# Token budget: spread the weekly limit over days and hours

Goal: the weekly limit should last the whole week. One heavy 5-hour window must not
eat most of it. This skill turns "% of the week used" into a daily and hourly
allowance, and checks whether I'm on pace.

## 1. Read usage

Load and call `mcp__ccd_session_mgmt__get_usage` (load via ToolSearch
`select:mcp__ccd_session_mgmt__get_usage` if deferred). From the result take:

- weekly window: `% used` (W) and its reset time (`weekly_reset`)
- 5-hour window: `% used` (F) and its reset time
- `extraUsage.spent` (credits)
- any per-model weekly window (e.g. Opus) — budget it the same way if present

If the tool is unavailable, ask me for the numbers shown in Settings → Usage
(weekly %, weekly reset, 5-hour %) and continue with those.

## 2. Settings (defaults, I can override in the request)

| Setting | Default | Meaning |
|---|---|---|
| `active_hours` | 10 per day | hours I actually work each day |
| `rest_days` | none | days with zero budget (e.g. "Sunday off") |
| `reserve` | 10% | weekly % kept back for emergencies, never planned |
| `start_hour` | 10:00 local | when the working day starts |

## 3. Compute the budget

All numbers are **percent of the weekly limit**.

```
remaining      = 100 - W - reserve           (floor 0)
days_left      = working days from now until weekly_reset (count today as a
                 fraction: remaining active hours today / active_hours)
daily_budget   = remaining / days_left
hourly_budget  = daily_budget / active_hours
5h_cap         = hourly_budget * 5           (max weekly % one 5-hour window should use)
```

Pace check — the ideal line is a straight line from 0% at the week start to
(100 - reserve)% at the reset:

```
elapsed_frac = time elapsed in the week / 7 days   (working-hours based if rest_days set)
ideal_used   = elapsed_frac * (100 - reserve)
pace         = W - ideal_used     (+ ahead = spending too fast, - = have spare)
```

Today's spend: if I have a note from earlier today (see §5), today_used = W - W_at_day_start.

## 4. Report (short, a table + a verdict)

```
Weekly used:   42%  (resets Thu 09:30, 3.4 days left)
Reserve:       10%
Left to plan:  48%
Daily budget:  14.1%   Hourly: 1.4%   One 5-hour window: ≤ 7.0%
Today so far:  9%  of 14.1%
Pace:          +6% ahead of the line  → slow down
5-hour window: 71% used, resets 15:20
```

Verdict, pick one:
- **Full speed** — pace ≤ 0 and today_used < daily_budget.
- **Lighter** — pace 0–5% ahead, or today ≥ 80% of daily budget: prefer Sonnet/Haiku
  subagents, low effort, no fan-outs, no long background jobs.
- **Pause** — pace > 5% ahead, or today ≥ daily budget: stop heavy work for today;
  only quick answers. Say when tomorrow's budget starts.
- **Stop** — any window ≥ 95% or `extraUsage.spent` rose: follow the credit rule in
  `rules/personal.md` (stop jobs, tell me the limit and reset time).

Also give one concrete tip if useful (e.g. "a 5-hour window at your current rate would
use ~20% of the week — split this task across two days").

## 5. Keep a daily log (optional, local only)

Append one line per check to `~/.claude/token-budget/log.csv`:
`timestamp,weekly_pct,five_hour_pct,extra_spent`. Use the first line of the day
as `W_at_day_start`. Create the folder if missing. Never commit this file.

## 6. Pace guard during a long task

If I say "guard my budget" (or invoke this skill before heavy work):
- record `W` at start and the allowed amount for the task (default: what is left of
  today's budget);
- re-check `get_usage` at checkpoints (after a build, after a subagent returns,
  every ~10 tool calls);
- when the task has used 80% of its allowance, tell me in one line and switch to the
  **Lighter** mode; at 100%, finish the current step, save a handoff note
  (`~/.claude/handoffs/`), and stop with what is left.

Never spend extra-usage credits; never change my plan, model or settings on my behalf
without asking.
