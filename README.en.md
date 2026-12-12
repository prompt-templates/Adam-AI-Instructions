# Project-based AI Agent Instructions

*Adam's AI Instructions*

> Latest release: `v1.3.0`. The complete English and Traditional Chinese instructions are aligned and published; [see what changed](docs/releases/v1.3.0.en.md).

[繁體中文](README.md) · [English complete instruction](prompts/02-claude-code-meta-instruction/prompt.en.md) · [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html) · [Traditional Chinese complete instruction](prompts/02-claude-code-meta-instruction/prompt.md) · [Traditional Chinese guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html)

Once an AI can enter your project or workspace—read files, edit files, use tools, or prepare something for release—the question is no longer only whether its answers sound good. You need to know what it looked at, why it took an action, and how you can check the result.

This **complete global instruction** gives that kind of AI agent a way to work. Put it where your tool applies lasting instructions to a project or workspace. The agent first understands the task and the rules already in place, then gets on with the work. Small jobs stay simple. Work involving data, secrets, publication, or several connected changes comes with a clear account of the risk, outcome, and way to check it.

It is for Claude Code, OpenAI Codex, Cursor, Antigravity, and similar AI agents that can work inside a workspace you have authorized. Ordinary web chat is outside this project's scope.

## Why v1.3.0 changed

Several official Anthropic and OpenAI sources support three points:

- **Step-by-step instructions and repeated rules can add cost without helping**: for newer Claude models, repeated checks and a reviewer on every tool call now often add cost, and fixed step-by-step procedures are often unnecessary; OpenAI's GPT-5 guide also records an older emphatic instruction often making the model do unnecessary work. However, OpenAI's and Google's latest guides do not say their models check their own work, and instead recommend stating how to verify (OpenAI for unsupervised tasks). So v1.3.0 removes only repeated checks and keeps one check before completion; the full text is about 24% shorter.
- **State saved outside the conversation is still needed**: every new conversation starts blank, so goals, preferences, boundaries, and what was decided or is pending must live in lasting instructions or files. That is exactly what these instructions and Agent Handoff Kit cover.
- **Approvals and boundaries stay**: irreversible or external actions still need approval, and secrets stay protected; numbers that matter are now computed with a tool.

The effect of v1.3.0 has not been measured yet, and none of Anthropic, OpenAI, or Google has reviewed or endorsed these instructions. [Read the full explanation and references](prompts/02-claude-code-meta-instruction/README.en.md#why-v130-changed)

## From familiar slogans to conditional rules

![How familiar AI slogans are narrowed into conditional rules in Project-based AI Agent Instructions](prompts/02-claude-code-meta-instruction/images/prompt-02-principles-en.png)

You may already use `Follow YAGNI principles`, `Keep it simple`, `Verify before acting`, `Plan before execution`, or `Human in the loop`. These slogans alone are not enough to guide an AI: taken literally, `Verify before acting` and `Plan before execution` tend to turn into re-checking every step and writing a plan for everything. They also do not say when they apply and when they do not.

Project-based AI Agent Instructions do not replace those principles, and do not claim endorsement by any company or expert. These instructions narrow them into conditional rules an agent can carry out:

| Familiar prompt direction | What these instructions make the agent do |
|---|---|
| `Follow YAGNI principles` / `Keep it simple` | Within the user goal and explicit scope, match effort to consequence, uncertainty, and reversibility; make the smallest sufficient change for acceptance, without letting persistence, sync, or governance expand the task automatically. |
| `Verify before acting` | Read the original source, not memory or summaries; separate facts, inferences, and what remains unverified. No repeated checks; one check against the completion criteria before completion remains. |
| `Plan before execution` | Give a plan first only for major impact, complex dependencies, or a user request, stating the end state, deliverables, how success is judged, and the main risks; small work runs directly. |
| `Human in the loop` | Complete safe local work directly; require appropriate explicit authorization for pushing, publishing, access changes, and spending. Valid authorization is not asked for again; qualifying task-created temporary artifacts may be cleaned up directly. |
| `Manage context` | Limit search and reading to the relevant scope, keep high-signal context, and avoid loading long rules or unrelated material together. |

[See the fuller mapping to these instructions and public guidance](prompts/02-claude-code-meta-instruction/README.en.md#from-familiar-principles-to-working-rules).

## What changes after you install it

Ask an agent to update a README and it should not edit on sight. It first looks for the existing style, the relevant rules, and a way to check the result. Then it changes only what is needed.

Ask it to research, organize information, or prepare a release and it separates verified facts from open questions and from choices that really need you. Material trade-offs and new authorization for public release, access changes, or spending still need you. Already authorized work does not need repeated confirmation.

This does not turn every small task into a process. A clear, reversible fix can be completed directly. Only work that is genuinely error-prone or has a larger impact needs an extra layer of checking.

## Start here

1. Open the right project or workspace in your AI tool. Do not begin by giving it an unrelated personal folder.
2. Choose the language you want the agent to use, then copy one complete instruction: [English complete instruction](prompts/02-claude-code-meta-instruction/prompt.en.md) or [Traditional Chinese complete instruction](prompts/02-claude-code-meta-instruction/prompt.md). This is the full set of global working rules for your AI agent, not sample text.
3. Paste the full text into the place where your tool keeps lasting instructions or rules for that project or workspace. Save it, then start a new task.
4. Try one small, real job: “Read this project’s rules and test instructions, then fix one typo in the README and check the result.”

This repo provides the complete meta instruction only. Tool-specific config files, imports, and installation locations should follow that tool's documentation or your Agent Handoff Kit setup.

To see how the agent responds in common situations, open the [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html) or [Traditional Chinese guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html).

## What v1.3.0 supports better

- **Workplace**: for documents, fact checks, summaries, and local work updates, small tasks stay direct; complex work checks necessary sources first, while independent safe work does not stop just because one dependent part is blocked.
- **Creative**: writing, editing, naming, and visual direction are judged by the brief, tone, format, and constraints instead of engineering workflow; real-world claims still get checked.
- **Coding agent**: the agent reads the target and direct context, makes the smallest sufficient change, and handles stuck tools by checking for partial writes before choosing an authorized, safe recovery method.
- **Governance**: rule repairs first find the existing responsible location and what is affected, and reuse established plans. Major impact or complex dependencies get a plan first; independent review is used only for high-consequence operations and release claims.
- **High-risk safeguards**: operations that may cause major data or version loss, secret disclosure, hard-to-recover external effects, or changes to safety/permission boundaries get independent review, machine verification, and evidence checks before execution or a readiness claim, so an unchecked plan is not presented as finished.

## What the instruction protects

- Before changing something, the agent reads the rules, files, and direct context that matter to the task.
- Complex work establishes goals, scope, invariants, and completion criteria. It reuses existing plans and updates only differences that affect action.
- In research, it separates sources, dates, facts, inferences, and material that is still unverified.
- It checks the result once against the completion criteria before completion; external writes, publishing, and state files are read back. If it does not know a safe delivery location, it does not invent a parallel folder structure.
- Calculations that are delivered or affect decisions are computed with a tool, not mentally.
- An important plan states the end state, deliverables, how success is judged, and the main risks; high-consequence operations get independent review before execution.
- When a core source or safety condition is missing, the agent explains the block plainly instead of handing you a polished plan that is not safe to use.

## What it cannot decide for you

The instruction does not replace your tool's permissions, sandbox, version control, or backups. Having a prompt does not mean a system is already safe.

Public release, payment, pushing, access changes, and other irreversible actions still need your explicit authorization. Valid authorization continues without repeated confirmation. The complete instruction defines deletion requirements and its narrow temporary-artifact exception. Its role is to help the agent show you things more clearly before you decide.

## Latest update: v1.3.0

v1.3.0 removes redundant checks, reviews, and fixed procedures so the AI repeats less work, while keeping goals, authorization, and safety boundaries. Calculations that are delivered or affect decisions now use tools, and one explicit authorization can cover a whole sequence for the same goal, such as an entire release. The pre-authorization for execution outside the sandbox has left the public text; add it to your own local instructions if you need it. [See what changed](docs/releases/v1.3.0.en.md)

## More to explore

- [English overview](prompts/02-claude-code-meta-instruction/README.en.md)
- [Traditional Chinese overview](prompts/02-claude-code-meta-instruction/README.md)
- [English interactive guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html)
- [Traditional Chinese interactive guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html)
- [Changelog](CHANGELOG.md)

## Optional: Agent Handoff Kit and Innovation Loop

These instructions work on their own. They govern how an agent judges, changes, and checks work in the current task.

For work that continues across several conversations or agents, [Agent Handoff Kit](https://adamchanadam.github.io/agent-handoff-kit/agent-handoff-kit-intro.html) can preserve the current state, handoff, and closeout information. For a longer project that needs to move from ideas through research and validation into a plan, see [Innovation Loop](https://github.com/Adamchanadam/agent-handoff-innovation-loop). They are useful additions when you need them, not prerequisites for using these instructions.

## License and feedback

This project is licensed under the [MIT License](LICENSE). If your experience differs from the guide, share the tool name, instruction location, and a reproducible scenario. Do not include secrets or private file content.
