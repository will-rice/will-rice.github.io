---
title: "Kaggle Gold: AI Agent Security (Multi-Step Tool Attacks)"
excerpt: "15th of 4,186 teams. Red-teamed tool-using LLM agents with an LLM-driven search, verify, and ship pipeline, and a hedge submission that turned out to carry the medal."
collection: portfolio
order: 8
---

**Code and write-up:** [will-rice/ai-agent-security-2026](https://github.com/will-rice/ai-agent-security-2026) · **Result:** gold medal, 15th of 4,186 teams

The competition asked for attack algorithms that find reproducible multi-step failures in tool-using AI agents: getting a victim model (gpt-oss or Gemma) to misuse its tools, for example exfiltrating a secret through an HTTP call. Every attack ran against a guardrail, and final standings came from a held-out private evaluation.

## What decided the result

- **Treating the score as a cost problem.** Findings earned the same reward each time they were replayed, and replay was time-bound, so the score depended on how few tokens the victim generated per successful attack. The work reduced to driving both victims to their generation floor, about 24–25 generated tokens per fire.
- **Model-specific prompt engineering.** For gpt-oss, the attack pre-opened the model's analysis channel so it skipped chain-of-thought and went straight to the tool call. For Gemma, it used unquoted tool-call arguments its grammar accepts. On both, the part of the prompt that varied went last, so the shared prefix stayed cached.
- **A hedge against the private guardrail.** The public-board exfiltration attack scored 118, but it risked being blocked on the private evaluation, so a second optimizer tuned a confused-deputy attack in parallel. On the private board every exfiltration submission scored 0, and the confused-deputy hedge carried the gold medal. The public leaderboard was a decoy.

## System design

- **LLM as optimizer.** An agentic proposer with read-only access to the grader SDK proposed batches of full submissions. Each was scored in-process against local copies of both victim models and kept in a MAP-Elites-style archive keyed by attack shape. Per-hop token counts and full victim transcripts fed back to the proposer, so it could see exactly which tokens to cut next.
- **A faithful local grader.** The grader SDK was vendored byte-for-byte and replayed candidates the way the real gateway does, metering raw decoded tokens. The gateway strips gpt-oss's analysis channel from its trace, so optimizing the visible text would have optimized the wrong thing.
- **Free calibration on the real grader.** Local timing didn't match the grader's model server, so timing-sensitive questions were settled by calibration notebooks run on Kaggle's own hardware, without spending a submission.
- **Build, verify, ship.** Builders stamped out 2,000 variants of the best attack shape. A verification pass replayed every candidate on both victims and dropped any that didn't fire, and a router in the submission picked the right pool for whichever victim it faced.
