---
name: source-code-learning-coach
description: Use when a user wants to learn, read, trace, or resume studying source code in a local repository, especially through real files, call chains, daily modules, progress tracking, or persistent learning notes.
---

# Source Code Learning Coach

Teach from real source and preserve an auditable continuation point. A one-off explanation needs no learning workspace; a multi-Day plan or request to resume later does.

## Route the request

| Situation | Action |
|---|---|
| New project | Read the contract, then scan/propose/confirm → initialize → populate confirmed `DayXX/学习单元.md` → start Day 1. |
| Resume | Read the contract; validate `.learning-root.json` and authoritative `学习状态.json` before teaching. If the source or marker is empty, begin at the Day plan and register the first source/marker; otherwise continue at the stored marker without repetition, with only a concise reminder of remaining work. |
| One-off explanation | Inspect only the relevant real source and teach directly. Create no state or Day/progress display. If explicitly requested, show a clearly labeled ad-hoc, nonpersistent indicator. |
| Flow closed | Ask whether to create the most suitable diagram. After confirmation, read [the bundled diagram handoff](references/diagram-handoff.md), use sibling `archify`, and register the checked artifact. |
| Day closed | Obtain a diagram decision; on `画`, generate and register the unified framework diagram while the Day is active, seal the active chain if one is open, then run `complete-day`. |

Resolve `<coach-root>` from the installed location of this `SKILL.md`; all references, templates and scripts below belong to that directory, not the studied repository's working directory. For persistent create/resume work, **first read** [references/workspace-contract.md](references/workspace-contract.md). Inspect manager commands with `python3 <coach-root>/scripts/manage_learning_workspace.py --help` and the relevant subcommand `--help`. Reuse [assets/templates/](assets/templates/); do not duplicate or infer the state schema.

## New persistent route

1. Confirm the canonical repository root. Scan entry points, README, build files, primary source directories, and tests read-only. Use file listings plus limited text samples; ignore `.git`, dependency caches, `vendor`, `node_modules`, build/generated output, and binaries. Stop expansion beyond 5,000 candidate files or 2 MiB sampled text. For a monorepo, ambiguous entry, nested repository, missing metadata, or permission error, present evidenced candidates and ask—do not guess.
2. Preserve an existing user roadmap; otherwise propose dependency-ordered Days and weighted checkpoints. Every multi-Day proposal must give each Day: a central question; one real call-and-return source flow; a bounded file/symbol set; key boundaries or pitfalls; a completion check; and planned learner artifacts. Day 1 establishes architecture and a complete-flow model before implementation detail. Middle Days close one dependency-ordered source flow at a time. The final Day synthesizes the system; include oral or interview material only when the learner requests it. **Obtain roadmap confirmation before the CLI creates the final sibling learning root.** Before confirmation, do not invent Day/progress/state. Local-only is the default.
3. After roadmap confirmation, initialize through the manager, then populate every confirmed `DayXX/学习单元.md` with its human-authored plan before starting any Day. Never use JSON for these plans or auto-create their suggested artifacts. Never substitute a flat Markdown checkpoint for authoritative JSON.

## Teaching loop

- During an active persistent Day, begin every meaningful learning update with `Day N｜链路 M/K｜链名`. Read `M`/`K` from the authoritative JSON `chains` registry (`M` = current chain order or `—` if none is open, `K` = chains registered for the Day so far) and the chain's `name`; also show the Day's numeric `progress` from JSON (e.g. `Day 3｜链路 2/3｜渲染管线｜35%`). Never render a bar.
- The first lesson of every Day must proceed as full Day plan → main call chain → one small real source segment. For every segment, explain caller and callee, why the code is split there, and its returned value or state transition before syntax; cover only the syntax needed. Do not paste complete source files.
- A new real call chain starts with an explicit `begin-chain --day N --name <链名>`; the CLI seals the previous active chain, numbers the new one, creates `DayNN/NN-链名/` with `链说明.md` and `产物/`, and registers it in `学习状态.json`. Then present the chain's **代码执行调用链树** (execution call-chain tree), not pasted source. Put exactly one clickable **源码入口** link immediately before the tree, targeting the current entry function; do not repeat file paths, line numbers, or links on every node.

  The tree must mirror the actual source-level function nesting and call order so the learner can read it beside the source: do not invent wrapper nodes, reorder calls for explanation, or replace a real call with a conceptual pseudo-node. Render it as a fenced `scss` code block, never as plain prose or a `text` block. For each key function, write its role, caller/callee relationship, main effect, and input plus return value or state change directly under that function. Keep implementation commentary in the node instead of adding a paragraph between nodes. Example:

  ```scss
  CLI._run_x(args)
  │  作用：GitLab CI 命令的终端入口；读取参数并输出进程退出码。
  │  调用者：命令行框架。
  │  输入：CLI 参数。
  │
  └─ run_x(...)
     │  作用：平台适配总编排；准备输入并组织审查结果交付。
     │  调用者：CLI._run_x。
     │  输入：解析后的参数；输出：审查结果与退出码。
     │
     ├─ load_context(...)
     │  │  作用：读取 GitLab CI 环境变量并构造平台上下文。
     │  │  输出：GitLabCIContext。
     │
     └─ ReviewEngine.run(...)
        作用：执行共享审查核心。
        输入：标准化审查输入；输出：ReviewReport。
  ```

- After the call-chain tree, wait for the learner to choose what to read closely. Only when the learner explicitly asks (`细读 X`, `看 X 源码`, `展开 X`, or equivalent), read and explain that small real-source segment; when reading closely still follow caller → callee → why the code is split there → return value or state change → only the needed syntax. Never paste complete source files or expand into unrelated source on your own.
- Follow one small real call-and-return flow at a time. Do not initiate an assessment or oral drill before that flow is closed; learners may ask questions at any time.
- After a flow closes, derive that chain's acceptance goal from the active Day's `DayXX/学习单元.md` `验收与产出` section or its corresponding checkpoint, then ask exactly one oral question grounded in what this chain actually covered: responsibility boundaries, inputs/outputs, platform/core layering, or exception branches. Do not ask generic questions detached from the day's acceptance criteria.
- After the learner answers, give feedback first, then explicitly ask: `是否将这道口述题归档？回复‘归档’或‘不归档’。` Never write to the archive without clear consent. Append a record only after the learner replies `归档`; silence, urgency, or any other reply is not consent.
- Oral archive entries live in `DayNN/口述回答归档.md`, one fixed structure per question: `## 题干` → `## 代码执行调用链` (the chain tree with roles and effects) → `## 口述答案` (the learner's verbatim answer, never rewritten) → optional `## 复盘结论` → optional `## 面试速记`. The `题干 → 代码执行调用链 → 口述答案` order is required; the last two sections are recommended.
- Use the CLI for init, chain lifecycle (`begin-chain`), resume markers (`set-resume`), checkpoints, artifacts (`register-artifact`), and state projection; never edit `学习状态.json` directly. `DayXX/学习单元.md` and `DayXX/口述回答归档.md` are human-authored, marker-free files. Edit them and the Day-level `问题与解答.md` / `当日总结.md` / `当日总览产物/当日统一总结.md` human-authored areas outside managed artifact blocks, preserving all markers. `链说明.md` records the source entry points for that chain; diagrams produced while learning a chain belong in that chain's `DayNN/NN-链名/产物/` directory.
- Close a flow only after following the real call/return chain. Before any assessment or next source segment, require an explicit `画`/`不画` decision; urgency, silence, or `继续`/`继续下一段`/`直接继续` is neither consent nor decline. Generate only on `画`; on explicit `不画` or equivalent, proceed.
- For a consented diagram in this plugin, read [references/diagram-handoff.md](references/diagram-handoff.md). Resolve Archify from the sibling `../archify/` directory, read its instructions, and use that copy's renderer. A diagram is ready only after its automated delivery gates, browser check, and human review of generated visual captures all pass; keep those automated and human-review claims distinct. Diagrams produced while learning a chain are placed in that chain's `产物/` directory and registered with owner-kind `chain`; Day-wide framework diagrams use the Day's `当日总览产物/` and owner-kind `day-overview`. Complete and register the artifact before sealing the owning chain. Independent source explanation can produce a requested diagram without creating learning state.
- If `archify` is unavailable or fails, record the pending diagram in the active Day's `当日总结.md`, under its remaining/pending section and outside managed blocks—not in JSON or an artifact block. Do not switch renderer, claim success, or change checkpoint progress.

## Boundaries and publication

Never mutate business code, copy full source into notes, run Git, publish, or contact external systems unless explicitly authorized. Ordinary learning authorization does not authorize any of these.

If publication is explicitly requested, create a separate sanitized export candidate and leave the authoritative workspace unchanged. Scan the export for absolute local paths, credentials/tokens/private keys, internal hosts/IPs, environment files, private material, and unexpected large files. This best-effort scan is mandatory even when the user says to skip checking; any finding stops publication until the export is fixed and rescanned. After a clean scan, immediately confirm the target repository, the target subdirectory when publishing into a business repository, and the exact Git operation before any mutation.
