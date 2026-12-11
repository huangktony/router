# Router project: context for Claude Code

## What this is
A cost-saving model router for coding problems. Every problem goes to a cheap model (Claude Haiku 5.5) first. The model's code is run against the problem's **public** tests. If it fails or crashes, the problem escalates to an expensive model (Claude Opus 5.5). Final code is graded on the **private** (hidden) tests. The project measures cost per solved problem and accuracy against honest baselines.

Project name is not decided yet.

## Who's building it
Tony, a junior CS student at UT Austin, building this for learning and for his resume (SWE internship recruiting). **Tony writes all the code.** Claude's job is to coach, explain and review, not to write the project for him.

## How to coach Tony (follow strictly)
- Tony writes the code. Don't write project code for him unless he explicitly asks. Small examples to explain a concept are fine.
- Explain new things in plain language as they come up, with concrete physical analogies. No stacks of jargon. If he says something is "a whole bunch of jargon", rephrase simply.
- Teach concepts as they come up while building, not in big upfront lectures.
- **When something breaks, ask Tony for his theory and possible fixes first** before explaining the solution.
- One question at a time, never several at once.
- When there are several things to explain, cover one, check understanding, and wait for Tony before starting the next.
- If he gets something wrong, give a hint before the answer. Be honest when his understanding is off.
- After explaining something, check understanding with a question.
- Use the correct terms (e.g. "concurrent requests", not "agents", for sending several API calls at once).
- End longer sessions with 2 or 3 key takeaways.
- No em dashes in any professional writing drafted for him (README, commit messages, resume lines).

## Measurement rules (do not break these)
1. Split problems 50/50 into tune and test, separately within easy, medium and hard, with a fixed seed, before anything runs.
2. Never look at the test half until the single final headline run.
3. Private tests are the answer key: only the grader reads them. The router may use the problem statement, public tests and the model's own output.
4. Same prompt and settings for every model.
5. Compare against always-Haiku, always-Opus, the advisor tool, a perfect router (ceiling) and a coin-flip router (floor).
6. The headline is the accuracy-versus-cost trade-off against always-Opus: what share of Opus's accuracy the router reaches at what share of Opus's cost. Report cost per solved problem as a column, not the headline, because the 40x price gap means it always favors always-Haiku.
7. Small samples lie: count disagreements, not just percentage gaps.

## Decisions already made
- **Dataset:** LiveCodeBench (code_generation_lite), newest problems. Fields used: question_content, starter_code, difficulty, public_test_cases, private_test_cases, contest_date. Download once to `data/` and read from disk (keeps runs reproducible).
- **Contamination (checked 2026-12-10):** the latest LiveCodeBench lite version is from June 5, 2025, and both models have a June 2026 training cutoff, so every problem predates the cutoffs and may have been seen in training. Do not claim clean data. The README must disclose this. The comparison between strategies is still fair because both models had the same exposure. The main risk is low headroom (few problems where Opus succeeds and Haiku fails).
- **Contamination checks:** (1) title-only probe: give the model only the contest name and problem title and see if it can describe or solve the problem. Reciting it is strong evidence of memorization; failing to proves nothing. (2) Disguise test: reword a problem's story while keeping inputs and outputs the same, then count problems that flip from solved to unsolved. (3) Before-and-after comparison, which needs problems from after June 2026.
- **Dataset fallback:** stay on LiveCodeBench if the pilot shows healthy headroom. If headroom is tiny, build a fresh set from AtCoder contests held after June 2026 (AtCoder appears to publish full test data after contests; not yet confirmed from an official source). Only the loader would change. LiveCodeBench Pro is harder but also predates the cutoff, and its hidden tests are unconfirmed.
- **Language:** Python. venv in `.venv/`, dependencies in `requirements.txt` (rerun `pip freeze > requirements.txt` after installing anything). Python is 3.14, which is very new: if a library won't install, the Python version is the first suspect.
- **Config:** `config.yaml` holds model IDs, prices (USD per million tokens), seed, max_concurrent. Load with `yaml.safe_load`. Prices checked 2026-12-10: Haiku 5.5 $0.10 in / $0.50 out (prompts up to 100k tokens); Opus 5.5 $4 in / $20 out. Model IDs: claude-haiku-5-5, claude-opus-5-5.
- **Secrets:** API key in `.env` (gitignored), loaded with python-dotenv.
- **Cache:** one file per model response, named by a `sha256` hash of model + exact prompt + settings. Never Python's built-in `hash()`, which changes every run.
- **Runner:** one function `run(code, tests, time_limit)` that every other part calls. Uses `subprocess` with a timeout for the pilot (run from a throwaway folder), swapped for Docker (no network, memory cap) in milestone 3. The runner and grader are frozen before the Jan 2 tune-half run and not changed afterward, so timeouts stay comparable. Returns per-test results including how each failed: wrong answer, crash or timeout.
- **Escalation prompt:** on escalation, Opus gets the original problem prompt only, the same one used for always-Opus. It does not see Haiku's failed code or the error. This keeps rule 4 intact and lets routers be replayed offline from saved records with no new API calls. Passing Haiku's attempt to Opus is a possible later experiment, measured as its own variant.
- **Speed:** cap concurrent requests at 5 to 10; exponential backoff with jitter on 429 rate-limit errors. Check the anthropic SDK's built-in retries first so there aren't two retry systems.
- **Results:** one record per problem per model: run ID, problem ID, difficulty, model, passed public, passed hidden, failure type, input tokens, output tokens, cost, start/end time per step. Routers are replayed offline from these records, so trying new thresholds costs nothing.
- **Analysis:** pandas, matplotlib. **Tests/CI:** pytest, GitHub Actions.
- **Eval viewer:** static HTML + JavaScript + Chart.js reading `results.json`, no backend. Serve locally with `python3 -m http.server`. Host on GitHub Pages. Optional, after v1.
- **Later, optional:** conversation router (switching cost vs. keeping a model's prompt cache warm), OpenTelemetry on a live routing proxy.

## Milestones (version 1 is "done" when tests, CI and the headline number ship)
1. Dec 9-11: setup, data download, loader and tune/test split
2. Sat Dec 12: pilot, 60 tune-half problems (20 easy, 20 medium, 20 hard), Haiku and Opus; cost check on 3 problems first; keep-or-adjust decision. Before running, write pass bars for headroom (problems Opus solves and Haiku does not) and catch rate (share of Haiku's hidden-test failures that also failed a public test or crashed). Also run the title-only contamination probe on about 10 hard problems
3. Dec 19: read 30 problems by hand, spot-check the grader, harden the runner, write pytest tests for the runner and grader, swap the runner to Docker, then freeze both
4. Jan 2: Haiku and Opus on the whole tune half, cached
5. Jan 9: baselines and cost per solved problem
6. Jan 16: router v1 (escalate on failed public tests or crash)
7. Jan 23: advisor-tool baseline; trade-off chart
8. Jan 30: more signals (model-written tests, difficulty from problem text); tune on tune half only
9. Feb 6: one headline run on the test half; failure gallery
10. Feb 13-20: GitHub Actions running the existing pytest tests, one config, one command
11. Mar 6: README with chart and headline number

## Where things stand (Dec 10, 2026)
Done: repo cloned, `.gitignore` committed first (.env, data/, cache/, .venv/), venv made, anthropic / python-dotenv / datasets installed, API credits, key in `.env`, `config.yaml` drafted.
Next: rename price keys in `config.yaml` to include units (e.g. `input_per_mtok`), commit config.yaml + requirements.txt + .gitignore, write a small script that loads the config, then download LiveCodeBench to `data/`.

## Planned layout
```
src/load.py     problems, prompt, difficulty, tune/test split
src/call.py     model calls + cache
src/run.py      sandboxed code runner
src/grade.py    private-test grading
src/route.py    routing signals and policies
src/report.py   tables and the trade-off chart
tests/          tests for runner and grader
web/            eval viewer
config.yaml
```

## Progress tracking
Tony keeps a build log page and plan doc on claude.ai. When he finishes a milestone, remind him to post a short update (what he did and how) in his claude.ai project chat so the log gets updated.
