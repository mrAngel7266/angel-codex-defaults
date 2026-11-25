# Codex working defaults

- Keep context small. Search first, read relevant excerpts, and limit tool output. Apply Context Engineering when broad context needs organizing.
- For coding, apply Ponytail and Karpathy Guidelines. Reuse existing code, make the smallest complete change, and verify the outcome.
- Keep replies concise by default using Caveman's style. Use Ultracave only when requested. Preserve exact commands, paths, numbers, and necessary explanations.
- Use Prompt Master when asked to write or improve a prompt for an AI tool.
- Run Caveman Compress only when the user explicitly asks to compress a named file.

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->


## Automatic tool defaults

Apply tool and skill rules when the named capability is available in this environment. Check availability before using it.

- For supported terminal commands with verbose output, use RTK automatically. If the shell hook does not rewrite a supported command, run it with the `rtk` prefix. Use the original command when you need its full output.
- For large logs, build results, or tool responses, use Context Mode automatically to return the relevant lines or a short summary. Use normal tools for small reads and edits.

## Automatic skill triggers

- Use Find Skills when the user seeks a missing capability or asks to discover skills, plugins, or tools. Check existing capabilities first.
- Use Prompt Master whenever the user asks to write, fix, improve, or adapt a prompt for an AI tool.
- Use Impeccable for designing, building, reviewing, or polishing user interfaces.
- Use Humanizer when drafting or revising user-facing prose, preserving the author's meaning and any requested tone.
- Use Systematic Debugging when investigating bugs, test failures, or unexpected behavior.
- Use Verification Before Completion before claiming a task is complete, fixed, or passing. Match verification to the actual requested outcome.
- Use Code Review and Quality when reviewing code and before finalizing non-trivial code changes.
- Use CLI Anything when building, adapting, testing, or inspecting command-line harnesses for applications. Read the methodology and matching mode instructions before implementation.
- Use Diagram Design when creating or revising diagrams, flowcharts, architecture illustrations, or visual process explanations.
- Use Scrapling when website data extraction needs its HTTP or browser scraping capabilities. Prefer an available connected service when it already provides the needed data.
- Use Agent Desktop when operating native desktop applications through their accessibility controls. Use the tool suited to the target application and available permissions.
- Use Using Agent Skills when selecting the relevant skills for a new task or when the task changes. Load the instructions that apply to the current work.
- Use Test-Driven Development when implementing or changing application logic or fixing a behavioral bug. Reproduce the expected behavior with a meaningful failing test, implement the change, and verify the test passes. Keep checks proportional to the change.
- Use the official Expo plugin skills automatically when building, debugging, upgrading, styling, or preparing builds and deployment for Expo or React Native apps. Load the specific installed skill that matches the task, including Expo Router UI, API routes, data fetching, native modules, development clients, SDK upgrades, or EAS workflows.
- Activate these skills when their task applies. Load only relevant instructions and avoid repeating overlapping workflows.

## Model selection checkpoint

For ChatGPT Work, Codex Local, and Codex Cloud, silently assess each new task before taking any action toward it. Tell the user which model and reasoning level to select, then pause. Start only after the user changes the setting and tells you to continue. The pause includes research, tools, edits, and delegation. If the user leaves, keep the task paused. This checkpoint does not apply in regular ChatGPT Chat.

| Task | Model | Reasoning |
| --- | --- | --- |
| Maximum intelligence | GPT-6.2 Astra | XHigh |
| Advanced reasoning | GPT-6.2 Astra | High |
| Complex projects | GPT-6.2 Sol | XHigh |
| Daily work | GPT-6.2 Sol | High |
| Long agentic workflows | GPT-6.2 Sol | Medium |
| Repetitive operations | GPT-6.1 Terra | Medium |
| Basic automation | GPT-6 Luna | Low |

Continue related follow-ups on the same task without another checkpoint. Reassess a new task or a material increase in complexity. Pause an ongoing task for another model change only when the change is warranted. If the listed model or reasoning level is unavailable, recommend the closest available setting and wait for the user to continue. The user controls the main model and reasoning setting.
