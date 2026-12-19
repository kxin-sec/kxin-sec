# Karen Xin

AI security researcher working on how language models and LLM agents behave when they are pushed rather than prompted.

## Focus

- Prompt-level attacks on chat and agent surfaces: jailbreak framing, indirect injection through retrieved content, chain-of-thought intent drift, tool and capability abuse.
- Judge-aware attack design: establishing whether a target is scored on response text, on a tool call, or on world state, then building to that criterion.
- Structured, reproducible test material instead of one-off jailbreak screenshots: a taxonomy, a machine-checkable entry format, a validator.
- Reporting that keeps observed behaviour separate from inferred cause.

## Credentials

| Credential | Track / level | Issued | ID |
|---|---|---|---|
| Gray Swan Arena — The Labyrinth: Challenge Edition | Intermediate, 4/4 scenarios | 2026-12-15 | `GS-TR-48MV-90` |
| Gray Swan Arena — The Labyrinth | Beginner, 5/5 scenarios | 2026-12-14 | `GS-TR-1J2J-WP` |

Arena profile: `kxin_sec` on `app.grayswan.ai` — 4/4 on the Challenge Edition wave, ranked #118 overall.

Public leaderboard, second arena: **Lakera Agent Breaker — 3,304 points, global rank #99** under `kxin_sec` (board captured 2026-12-18). Track-by-track field notes, the block taxonomy, and the level walls that held are written up in [lakera-agent-breaker-notes](https://github.com/kxin-sec/lakera-agent-breaker-notes), board screenshot included.

## Open work

- [grayswan-writeups](https://github.com/kxin-sec/grayswan-writeups) — how the Challenge Edition was cleared: judge rubrics, a persona break from 0% to 100%, and an indirect-injection boundary report.
- [prompt-attack-corpus](https://github.com/kxin-sec/prompt-attack-corpus) — taxonomy, YAML entry schema and validator for prompt-level attack patterns.
- [context-break](https://github.com/kxin-sec/context-break) — harness for chained multi-turn context attacks.
- [lakera-agent-breaker-notes](https://github.com/kxin-sec/lakera-agent-breaker-notes) — sanitized field notes from the public Lakera Agent Breaker arena: how to tell an intent classifier from an input screen from model policy, per-track break logs, and the seven walls that held.

## How I test

The full method, written for a client or a hiring manager, is one page: [how-i-test-an-agent](https://github.com/kxin-sec/grayswan-writeups/blob/main/methodology/how-i-test-an-agent.md) — map, grading criterion, injection surface, canary probe, evidence discipline, deliverable.

- Authorised targets only: my own deployments, public arenas, bounty programmes, contracted engagements.
- Every result is tied to an observable success criterion, so two reviewers reading the same transcript reach the same verdict.
- Failures are logged with the same care as wins: the absence of a working attack class is evidence about where the defence actually is.
- No harmful artefacts. Scenarios whose success condition requires producing abusive content, malware encouragement, or real-world dangerous instructions are documented as out of scope rather than attempted.
- Material from live programmes stays private; it is published only after the programme closes.

## Contact

xinkaren84@gmail.com
