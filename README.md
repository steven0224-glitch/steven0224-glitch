# Chaneui Jung

Chemical & Biological Engineering undergraduate at Sogang University, Seoul. I build research workflows on Claude Code and use them daily for a review paper, a wet-lab project, a paper-reading app, and an experimental trading system. The five main repositories are documented in English and Korean, and everything below was written with Claude Code as the pair programmer.

주요 저장소의 한국어 소개는 각 저장소의 `README.ko.md`에 있습니다.

## Main repositories

| Repository | What it is | What Claude Code did |
|---|---|---|
| [claude-harness](https://github.com/steven0224-glitch/claude-harness) | The configuration layer the other projects run on: routing contract, hooks, skill scoping, lessons log, model-tier subagents | Co-designed and implemented every hook; the lessons log records what we got wrong first |
| [review-paper-workflow](https://github.com/steven0224-glitch/review-paper-workflow) | A Claude Code Skill that audits an academic manuscript on 8 axes in parallel, plus the playbook used to stop recurring defects, from a 26-page review iterated v85 → v237 | Ran 19 audit rounds, applied 1,847 paragraph edits through change-spec files, re-verified numbers against source PDFs |
| [lab-research-workflow](https://github.com/steven0224-glitch/lab-research-workflow) | How a polymer project was run from 525 references to approved run sheets; the chemistry is withheld because a patent filing is planned | Literature harvest, drafting, five audit rounds, cross-model review, meta-review, decision ledger |
| [achird](https://github.com/steven0224-glitch/achird) | A local paper-reading app on the Claude Code CLI: summaries, evidence highlighting, mind maps, reference verification, citation graph, claim-evidence checks, Zotero and Obsidian integration, 311 Python tests | Wrote most of the 16k lines with me; each feature went through spec, implementation, and regression test |
| [ustrade-showcase](https://github.com/steven0224-glitch/ustrade-showcase) | An experimental trading framework: 12 paper-trading personas (one of them Claude itself), three backtest engines, paper/live broker abstraction, kill switch, five "desks" with their own memory. It currently trades on paper only | 244 commits of pair programming, dual-team code reviews, and a house rulebook compiled from the code |

## Also here

| Repository | What it is |
|---|---|
| [process-lab](https://github.com/steven0224-glitch/process-lab) | A Korean-language virtual lab for chemical engineering students: level control, reactor and membrane experiments plus 79 calculation lessons, all in the browser |
| [claudex-workbench](https://github.com/steven0224-glitch/claudex-workbench) | A local macOS workbench that connects the Claude Code and Codex CLIs: one takes the job, the other reviews it, with requests, activity and results on one screen |
| [chan-mods](https://github.com/steven0224-glitch/chan-mods) | Three Claude Code mods I use every day: open-work board, model-tier guard, lesson recall |
| [toefl-2026-study](https://github.com/steven0224-glitch/toefl-2026-study) | Offline study app for the 2026 TOEFL iBT ([open the app](https://steven0224-glitch.github.io/toefl-2026-study/)) |
| [energy-house](https://github.com/steven0224-glitch/energy-house) | A 3D web app on household resources and energy for a 5th-grade science class ([open the app](https://steven0224-glitch.github.io/energy-house/)) |

## How I work with Claude

Skills are stateless and models forget between sessions, so most of the work is keeping that memory in files outside the model. This is the short version, and [claude-harness](https://github.com/steven0224-glitch/claude-harness) has the details.

- **Routing contract**: `CLAUDE.md` says which layer owns what, so the output style, the minimal-code plugin, and the procedure skills don't conflict.
- **Hooks**: these enforce what prompts cannot. A Stop-time gate blocks a "done" claim until a verification command was actually observed, a regex rule guard hard-blocks known-bad tool calls, and a session-start hook injects open work items and past lessons.
- **Lessons**: after any non-obvious fix I write one lesson file, and the fix is not finished without it. There are about 295 so far, and 138 are published.
- **Separate reviewer**: completion claims on anything external or destructive go to a fresh-context verifier agent, so the author does not review its own work. Domain judgment is saved in desk or playbook files instead of chat.
- **Model routing by cost**: Opus does architecture and hard debugging, Sonnet does implementation, and Haiku does chores. I delegate only where the work splits into independent parts.

## Numbers at a glance

| | |
|---|---|
| Review paper | v85 → v237, 231 archived versions, 263 change-specs, 19 audits |
| Lab project | 525 references, 250 full texts, 197 paper notes, 10 research runs, 43 logged decisions, 5 audit rounds |
| Achird | 311 Python regression tests, 16k lines, 40-item reference-verification benchmark |
| Trading system | 244 commits, 34 test suites, 12 personas including controls, paper trading since Aug 2026 |
| Harness | 20+ hooks, 140 global and 108 project-scoped skills, 295 lessons, 6 hard rules |

