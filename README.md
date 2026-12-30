# Chaneui Jung

Chemical & Biological Engineering undergraduate at Sogang University, Seoul. I build research workflows on Claude Code and use them daily: for a review paper, for a wet-lab project, for a paper-reading app, and for an experimental trading system. The five main repositories are documented in English and Korean, and everything below was written with Claude Code as the pair programmer.

주요 저장소의 한국어 소개는 각 저장소의 `README.ko.md`에 있습니다.

## Main repositories

| Repository | What it is | What Claude Code did |
|---|---|---|
| [claude-harness](https://github.com/steven0224-glitch/claude-harness) | The configuration layer under everything else: routing contract, hooks, skill scoping, lessons log, model-tier subagents | Co-designed and implemented every hook; the lessons log is the record of what we got wrong first |
| [review-paper-workflow](https://github.com/steven0224-glitch/review-paper-workflow) | A Claude Code Skill that audits an academic manuscript on 8 axes in parallel, plus the playbook that stopped recurring defects, from a 26-page review iterated v85 → v237 | Ran 19 audit rounds, applied 1,847 paragraph edits through change-spec files, re-verified numbers against source PDFs |
| [lab-research-workflow](https://github.com/steven0224-glitch/lab-research-workflow) | How a patent-pending polymer project was run from 525 references to approved run sheets, chemistry withheld | Literature harvest, drafting, five audit rounds, cross-model review, meta-review, decision ledger |
| [achird](https://github.com/steven0224-glitch/achird) | A local paper-reading app on the Claude Code CLI: summaries, evidence highlighting, mind maps, reference verification, citation graph, Zotero and Obsidian integration, 232 tests | Wrote most of the 14k lines with me; each feature went through spec, implementation, and regression test |
| [ustrade-showcase](https://github.com/steven0224-glitch/ustrade-showcase) | An experimental trading framework: 7 strategy personas, three backtest engines, paper/live broker abstraction, kill switch, five "desks" with their own memory. Paper trading only, no real capital | 195 commits of pair programming, dual-team code reviews, and a house rulebook compiled from the code |

## Also here

| Repository | What it is |
|---|---|
| [process-lab](https://github.com/steven0224-glitch/process-lab) | A Korean-language virtual lab for chemical engineering students: level control, reactor and membrane experiments plus 79 calculation lessons, all in the browser |
| [claudex-workbench](https://github.com/steven0224-glitch/claudex-workbench) | A local macOS workbench that connects the Claude Code and Codex CLIs: one takes the job, the other reviews it, with requests, activity and results on one screen |
| [chan-mods](https://github.com/steven0224-glitch/chan-mods) | Three Claude Code mods I use every day: open-work board, model-tier guard, lesson recall |
| [toefl-2026-study](https://github.com/steven0224-glitch/toefl-2026-study) | Offline study app for the 2026 TOEFL iBT ([open the app](https://steven0224-glitch.github.io/toefl-2026-study/)) |
| [energy-house](https://github.com/steven0224-glitch/energy-house) | A 3D web app on household resources and energy for a 5th-grade science class ([open the app](https://steven0224-glitch.github.io/energy-house/)) |

## How I work with Claude

Skills are stateless and models forget between sessions, so most of the work is building the memory around the model. The short version, expanded in [claude-harness](https://github.com/steven0224-glitch/claude-harness):

- **A routing contract** (`CLAUDE.md`) that says which layer owns what, so the output style, the vocabulary plugin, the design plugin, and the procedure skills never fight.
- **Hooks that enforce what prompts cannot**: a Stop-time gate that blocks a "done" claim until a verification command was actually observed; a regex rule guard that hard-blocks known-bad tool calls; a session-start injector for open work items and past lessons.
- **A learning law**: after any non-obvious fix, one lesson file, or the fix is not finished. About 160 so far; 58 reusable ones are published.
- **Author is not reviewer**: completion claims on anything external or destructive go to a fresh-context verifier agent. Domain judgment accumulates in desk or playbook files, not in chat.
- **Cost-tier routing**: Opus for architecture and hard debugging, Sonnet for implementation, Haiku for chores. Delegate only where the work really forks.

## Numbers at a glance

| | |
|---|---|
| Review paper | v85 → v237, 231 archived versions, 263 change-specs, 19 audits |
| Lab project | 525 references, 250 full texts, 197 paper notes, 10 research runs, 43 logged decisions, 5 audit rounds |
| Achird | 232 regression tests, 14k lines, 40-item reference-verification benchmark |
| Trading system | 195 commits, 23 test suites, 10 personas (7 + 3 controls), paper trading since Aug 2026 |
| Harness | 20+ hooks, 187 skills installed with project scoping, 160 lessons, 4 hard rules |

