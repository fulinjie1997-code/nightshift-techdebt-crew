# NightShift Tech-Debt Crew

A small team of AI agents that works the night shift on a boring developer
chore: tech-debt triage.

- **Scout agent** (Omega) reads open SonarQube issues and outdated
  dependencies for this repo, ranks the safe, mechanical ones, and writes a
  timestamped plan to `runs/`.
- **Fixer agent** (Omega) hands each approved item to **Tirion**
  (`tirion --prompt`) to draft the fix, then re-checks the SonarQube quality
  gate before anything is accepted. Nothing is merged while the gate is red.
- Progress is checkpointed to disk after every step, so if the process is
  killed mid-job (the pull-the-plug test), a restart resumes from the last
  saved step instead of redoing finished work.
- Every run ends with a **morning report**: what was found, what was fixed,
  what failed, and what needs a human.

Built for the WeMakeDevs **Night Shift** hackathon (Dec 17-23, 2026):
built with Tirion, agents run on Omega, main branch checked by SonarQube
Cloud.

## Status

Kickoff day (2026-12-17): repository created inside the hackathon window.
Agent code is being built with Tirion; setup and run instructions will land
here as the crew comes online.

## Tools used

- Tirion (Sonar) — main coding agent that writes this project, connected to
  SonarQube so its code is checked as it is written.
- Omega (Future AGI) — `@future-agi/omega-core`, `@future-agi/omega-sdk`,
  `@future-agi/omega-memory`; the agents run on it.
- SonarQube Cloud — quality gate on `main`.
- Muse — planning/orchestration assistant for the human operator (listed per
  hackathon FAQ; project code is built with Tirion).

## License

MIT — see `LICENSE`.
