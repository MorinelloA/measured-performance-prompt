# Measured Performance Prompt

Ask an agent to make an app faster and it will read the code, rewrite what looks slow, add a cache and report a
speedup it never measured. Some of those changes do nothing, and the cache changed what the app returns.

Measured Performance makes an app faster without changing what it does. It measures first, with a harness that knows
its own noise, then profiles and fixes only what the profiler ranks. Each fix is one commit with its before and
after numbers, and a change that isn't clearly faster is reverted, not claimed. Anything that would change what the
app returns or stores (a cache, pagination, an index) is put to you as a decision, with its measured gain.

The prompt is [prompt.md](prompt.md). Nothing to fill in: the agent finds what it needs in your repo and asks you the
rest.

## Use it

1. Create an empty folder beside your repo for the run's tooling and evidence: `../my-app-perf`, where `my-app` is
   your repo's folder name.
2. Start your agent in the repo with the setup below.
3. Paste all of [prompt.md](prompt.md), appendices included, as your first message. Optionally add a line after it
   naming budgets ("orders list under 200 ms"), scenarios to do first, areas to leave alone or a time budget.
4. Answer its questions and approve its plan. It stops twice more: after the first fix, with the baseline, the
   budgets it proposes and the ranked list of what is slow; and before the end. It commits on your current branch,
   never pushes on its own, and checks CI after you push.

If a run stops (a crash or a usage limit), start it the same way and it resumes from the progress log.

You can keep using your computer while it runs. Each measurement runs the old and new builds side by side, two
copies of each, taking turns a few seconds apart, so whatever else you're doing slows them alike. A busy machine
only means fewer small gains can be claimed, and slower measuring. A full run takes a day or more, nearly all of it
measuring that needs nothing from you: proving the harness takes a few hours, and measuring one fix takes a few
minutes for a route and up to an hour for a slow job.

## Setup

Last checked November 2026. Run it locally: it needs your app, its database and a profiler on your machine.

| | Claude Code | OpenAI Codex |
|---|---|---|
| Model | Opus 5.5 (Fable 5.2 for the most thorough run) | GPT-6.1 Sol |
| Effort | `xhigh` | Extra High, including Plan mode |
| Plan phase | Plan mode | `/plan` |
| Long run | Approve with "Yes, and use auto mode" | `/permissions`, then Approve for me |

```bash
claude --model opus --effort xhigh --permission-mode plan --add-dir ../my-app-perf --disallowedTools "Bash(git push *)"
```

```bash
codex -m gpt-6.1-sol -c model_reasoning_effort=xhigh -c plan_mode_reasoning_effort=xhigh -c sandbox_workspace_write.network_access=true --add-dir ../my-app-perf
```

If you've run Zero-Drift Upgrade on this repo, also pass `--add-dir ../my-app-upgrade`, so the agent can reuse its
oracles. If you've run the UI/UX prompt, pass `--add-dir ../my-app-ui-audit` for its screen harness.

The Claude command blocks `git push`, which auto mode would otherwise allow. In a desktop app, make the same choices
from its menus. A full run outgrows Claude Pro and ChatGPT Plus limits; Claude Max, ChatGPT Pro or an API key suits it.
If Codex on Windows kills background dev servers, run it in WSL2.

## What you need

- A clean checkout whose dependencies install and whose tests and CI checks run locally.
- Docker or a local database, if the app uses one.
- Nothing to prepare on the machine itself: keep working on it while the agent measures.
- A rough idea of how much data production holds: row counts for the main tables. An N+1 doesn't show on ten rows.
- Optional: your own budgets. Without them, the agent proposes some from what it measures and asks.

## What you get

- In the repo: one commit for each proven fix, with its before and after numbers in the message; one for each
  decision you approved; regression tests on query counts, if you agreed to them; and a "Performance" section in the
  README with the budgets and how to re-run the measurements.
- In the perf folder: the plan, a progress log, `budgets.md`, `measures.md` (every metric, its noise and the proof
  that the harness fires), `oracles.md` (the behavior check), `targets.md` (everything the profiler ranked, and how
  each ended), `attempts.jsonl` (every try, kept or undone), `inventory.md` (problems found along the way, none
  fixed), the harness, the raw samples and profiles, the checkpoint pages and a README on re-running it all. At the
  end the agent deletes what it can rebuild, unless you ask it to keep everything.
- A final report: baseline against final for every scenario, each budget's result, what was tried and undone, the
  decisions you made, and a deploy checklist for any database change.

## How a gain is proven

- **Counts first.** Queries, rows read, calls and bytes are exact, and nothing else on your machine changes them. A
  fix proven only by a count is reported as a count ("203 queries to 3"), never as a speedup.
- **Side by side.** Two copies of the old build and two of the new run at once and take 30 turns, a few seconds
  apart. The two copies of each build show how far the machine's noise moves one build against itself, in the same
  minutes.
- **A clear bar.** A time gain counts only when the new build wins at least 23 of the 30 turns and is at least 10%
  faster, or more when the copies of one build disagree. Anything smaller is "not measurable here", and undone.
- **The harness is tested first.** Before any fix, it measures a build against itself, which must come back "not
  measurable", and a copy slowed by a known amount, which it must find at about its true size.
- **Once.** The agent can't measure the same change again until it passes.
- **Declared first.** Each fix names the number it should move before it is measured. A gain that turns up somewhere
  else is reported and not claimed.
- **Undone attempts are listed.** A fix inside the noise never reaches your history. Its patch and its numbers stay
  in the perf folder.
- **The total is measured.** The headline compares the first commit with the last, on inputs held back until the
  end. Nobody adds up the fixes.

These are numbers from one machine with synthetic data. They say which build is faster and by about how much; they
don't say what production will measure.

## Works with the other three

- [Audit-to-A](https://github.com/MorinelloA/audit-improvement-prompt): its entry-point inventory and critical flows
  pick the scenarios, and its performance findings join the list of suspects. Each is measured before anything is
  fixed. Re-run Audit-to-A afterwards to close them.
- [Zero-Drift Upgrade](https://github.com/MorinelloA/zero-drift-upgrade-prompt): its oracles become the check that
  nothing but speed changed. A hot spot that only a newer version would fix is reported as a lead for it.
- [UI/UX Audit and Fix](https://github.com/MorinelloA/ui-ux-audit-and-fix-prompt): its harness and mock drive the
  screen timings.

The agent reads all three and writes into none.

## What it doesn't cover

Hardware and infrastructure scaling, rewrites and framework swaps, load testing at production scale, UI layout,
version upgrades and feature work. It doesn't fix the bugs it finds; it logs them. It measures one request at a
time, so it claims nothing about throughput. It has appendices for .NET, Node and TypeScript, web front ends, Python,
Java and Kotlin, React Native / Expo, and databases (PostgreSQL, SQL Server, MySQL, SQLite); other stacks work with
adaptation.

## License

[MIT](LICENSE)
