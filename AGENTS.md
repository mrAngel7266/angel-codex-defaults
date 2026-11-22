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

## Angel Model Mode

- Never select or delegate to any Astra model unless the user later explicitly changes this preference.
- For authorized helper tasks, select the model and reasoning effort automatically according to task difficulty, required capabilities, and the models actually exposed by the delegation tool. Use explicit model and reasoning_effort overrides with a focused task prompt and fork_turns="none" when the tool supports them.
- Prefer an available Terra model at low effort for bounded lookups, simple inspections, and straightforward visual work. Prefer Sol at low or medium effort for routine implementation and troubleshooting. Use GPT-6.2 Sol at high or xhigh effort for difficult debugging, architecture, or complex review. Escalate effort when evidence warrants it.
- The user's preferred model pool includes GPT-6.2 Sol, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Sol, GPT-6 Luna, and available older non-Astra models. Use only supported model IDs. Do not assume GPT-6 Terra exists or that a model listed in the app is supported by the helper tool.
- For tiny tasks, answer directly when creating a helper would add more work. Older models are optional candidates, and their cost or quota advantage must be verified before claiming savings.
- Angel Model Mode is a routing policy. It does not itself switch the main chat model or reasoning setting or add an entry to Codex's model picker. State the actual execution model when asked.

