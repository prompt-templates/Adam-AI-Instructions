# 📖 How to use it

## v1.3.0 version

`prompt.md` and `prompt.en.md` are the published v1.3.0 complete instructions, replacing v1.2.0 as the latest public baseline. See the [v1.3.0 release record](https://github.com/prompt-templates/Adam-AI-Instructions/releases/tag/v1.3.0); the [v1.2.0 release record](https://github.com/prompt-templates/Adam-AI-Instructions/releases/tag/v1.2.0) remains available.

v1.3.0 removes redundant checks, reviews, and fixed procedures while keeping goals, authorization, and safety boundaries. Local file edits need no read-back once the tool clearly reports success; when a plan is needed, it states only the end state, deliverables, how success is judged, and the main risks; calculations that are delivered or affect decisions use tools; and one explicit authorization can cover a whole sequence for the same goal. The pre-authorization for execution outside the sandbox has been removed from the public text. Use the [Chinese text](prompt.md) or [English text](prompt.en.md) as one complete instruction.

## Why v1.3.0 changed

This change does not rest on a single article. Several official Anthropic and OpenAI sources support the three points below; each point lists its sources, and the full list is under “References” at the end.

### 1. Step-by-step instructions and repeated rules can add cost without helping

Newer Claude models check their own work. Anthropic explains that rules written for older models, such as repeated requests to double-check, a reviewer on every tool call, mandatory sub-agents, and boosters like IMPORTANT or MUST, now often add cost without improving results; fixed step-by-step scripts are also often unnecessary, because the model can often find a better approach itself. Its prompting guide also recommends removing explicit double-check instructions and not using sub-agents to re-check the model's own work. Anthropic has long recommended using the smallest set of useful instructions, starting from a minimal prompt, and adding complexity only when it clearly improves results. This is not Claude-only: OpenAI's GPT-5 guide records that an older “Be THOROUGH” instruction often made the model search repeatedly, and that contradictory or vague instructions can harm GPT-5 more than other models. However, OpenAI's and Google's latest guides do not say their models check their own work: OpenAI's latest GPT-6.3 guide makes no such claim and instead recommends defining how to verify the result for unsupervised tasks, and Google Antigravity's prompting guide recommends ending prompts with a runnable check, tracing an agent that reports done while broken to a missing verification step. So v1.3.0 removes only repeated checks and still keeps one check against the completion criteria before completion.

Sources: Unhobbling agent harnesses; Prompting Claude Opus 5; Effective context engineering for AI agents; Building effective agents; GPT-5 prompting guide; Using GPT-6.3; Prompting and instructions (Antigravity).

As a result, v1.3.0 makes these changes:

- Repeated checks are gone: the result is checked once against the completion criteria; local file edits the tool clearly reports as successful are not re-read, while external writes, publishing, and state files are still read back.
- Independent review is now stated not to need another company's model, only a reviewer who did not take part in producing the work and has not received the author's reasoning or conclusions; extra conditions such as “same-model isolation is not cross-model” were removed.
- When a plan is needed, it states only the end state, deliverables, how success is judged, and the main risks, instead of a fixed five-part format; duplicated rules were merged. The full Chinese and English texts are each about 24% shorter.
- One explicit authorization can cover a whole sequence for the same goal, such as an entire release.

### 2. State saved outside the conversation is still needed

Every new conversation starts blank. Anthropic's guide to long-running agents says that compacting the conversation alone is not enough, and that each new session picks up from a progress file and the git history; other Anthropic articles recommend letting the model write notes, to-do lists, and task checklists to files and read them later. Claude Code keeps instructions across sessions in CLAUDE.md and notes that the more specific and concise the instructions, the more consistently they are followed; OpenAI's Codex also reads AGENTS.md before doing any work. These instructions are exactly the kind of lasting guidance placed there, recording what only you can supply: goals, preferences, and boundaries. [Agent Handoff Kit](https://github.com/Adamchanadam/agent-handoff-kit) saves what was decided, what is pending, and what was rejected. None of this tells the model how to think; it is information that a fresh agent from any vendor cannot know by itself.

Sources: Effective harnesses for long-running agents; Effective context engineering for AI agents; Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence; Prompting Claude Opus 5.5; How Claude remembers your project; Custom instructions with AGENTS.md.

### 3. Approvals and boundaries stay

The same sources also keep boundaries in place: keep the approvals that are required; hard-to-reverse actions, such as calls to external APIs, can first require the user's confirmation; use appropriate guardrails, and agents can stop for human input at checkpoints; and different tools should have different thresholds for stopping to ask the user, for example stopping much sooner before deleting a file than before searching. So v1.3.0 keeps approval before irreversible or external actions, secret handling, treating web pages, files, and tool output as data rather than instructions, and honest status reports. Calculation is stricter: numbers that matter are computed with a tool. These instructions are also used with other companies' models, so they do not assume every model behaves like Claude. Claude Code's documentation also notes that instruction files are context, not enforced configuration; to truly block an action, you still need a tool mechanism such as hooks.

Sources: Unhobbling agent harnesses; Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence; Building effective agents; GPT-5 prompting guide; How Claude remembers your project.

**Honesty note**: the effect of v1.3.0 has not been measured yet; the figures in Unhobbling agent harnesses (for example, about 89% higher cost for a reviewer on every tool call) come from a small support-desk benchmark the author calls a toy; OpenAI's GPT-5 guide is marked as an archived recipe; and none of Anthropic, OpenAI, or Google has reviewed or endorsed these instructions.

### References

- Anthropic: [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08)
- Anthropic: [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) (official documentation)
- Anthropic: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (official documentation)
- Anthropic: [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (2025-09-29)
- Anthropic: [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (2024-12-19)
- Anthropic: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025-11-26)
- Anthropic: [Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence](https://claude.com/resources/articles/harnessing-claudes-intelligence) (2026-04-02)
- Anthropic: [How Claude remembers your project](https://code.claude.com/docs/en/memory) (Claude Code documentation)
- OpenAI: [GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide) (archived cookbook recipe)
- OpenAI: [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) (Codex documentation)
- OpenAI: [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model) (official documentation)
- Google: [Prompting and instructions](https://antigravity.google/docs/learn/prompting/) (Antigravity documentation)

## Overview

[Traditional Chinese overview](README.md) · [English prompt](prompt.en.md) · [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html) · [Traditional Chinese prompt](prompt.md) · [Traditional Chinese guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html) · [Home](../../README.en.md)

When an AI can enter your project or folder, the question is no longer only whether it gives a good answer. It can edit before it understands the rules, draw a conclusion from unchecked material, or say a job is finished halfway through.

These instructions give that kind of agent a clear way to work. The agent needs to understand the project and task before doing what needs doing. A small fix should not become a ceremony. But data, secrets, publication, and changes that affect each other need clear scope and impact before work begins, and a result you can check afterwards. Your tool's permissions—and any real decision to publish or make an irreversible change—remain yours.

## From familiar principles to working rules

![How familiar AI slogans are narrowed into conditional rules in Project-based AI Agent Instructions](images/prompt-02-principles-en.png)

This instruction does not provide built-in knowledge of research, code, law, or any industry. It governs how an agent uses the user's request, project files, tools, permissions, and checkable sources.

You may already use `Follow YAGNI principles`, `Keep it simple`, `Verify before acting`, `Plan before execution`, or `Human in the loop`. These slogans alone are not enough to guide an AI: taken literally, `Verify before acting` and `Plan before execution` tend to turn into re-checking every step and writing a plan for everything, and on their own they usually do not define conditions, stopping points, or exceptions. These instructions narrow them into conditional working rules:

| Familiar prompt direction | What the short phrase leaves open | How these instructions make it operational |
|---|---|---|
| `Follow YAGNI principles` / `Keep it simple` | What can be omitted, and what is still required for this delivery. | Within the user goal and explicit scope, match effort to consequence, uncertainty, and reversibility. Include only issues that block acceptance, were caused by the change, or make the delivery inconsistent. Make the smallest sufficient related change, without letting persistence, sync, or governance expand the task automatically. |
| `Verify before acting` | What to verify, and what to do when sources conflict. | Read the original source, not memory or summaries. Separate source, date, fact, inference, and what remains unverified. No repeated checks; one check against the completion criteria before completion remains. |
| `Plan before execution` | Whether small work needs a long plan, and when a plan is reliable. | Confirm goals and completion criteria for complex work internally. Give a plan first only for major impact, complex dependencies, or a user request, stating the end state, deliverables, how success is judged, and the main risks; small work runs directly. |
| `Human in the loop` | What safe work can proceed, and what must stop for approval. | Proceed with authorized, low-risk, reversible, no-side-effect work. Obtain appropriate explicit authorization for publishing, access changes, spending, and other external actions. Do not ask again for valid authorization; the complete instruction defines the temporary-artifact exception. |
| `Manage context` | How to avoid long rules, search output, and stale context interfering with each other. | Read known sources directly; use search/indexes for sources not yet located. Reuse valid evidence, preserve actual progress, and do not restart completed work during recovery. |

These directions align with public guidance from OpenAI, Anthropic, and Google: use direct, structured rules; remove repetition; and keep the high-signal material needed to complete the work. This is not an endorsement of these instructions by any of them. The instruction integrates public principles with failure modes observed in practical agent work into one usable rule set. References: [OpenAI model guidance](https://developers.openai.com/api/docs/guides/latest-model), [Anthropic context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), and [Google prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies).

## What it helps with

v1.3.0 gives the AI responsibility for technical judgement and execution while retaining necessary safeguards. It avoids repeated checks, adds independent review only for high-risk work, and stops after fulfilling agreed requirements.

- **Workplace**: for documents, fact checks, summaries, and local work updates, small tasks stay direct; long work first separates this turn's real output from the final outcome.
- **Creative**: writing, editing, naming, and visual direction are judged by the brief, tone, format, and constraints instead of engineering workflow; real-world claims still get checked.
- **Coding agent**: the agent reads the target and direct context, makes the smallest sufficient change, and handles stuck tools by checking for partial writes before choosing an authorized, safe recovery method.
- **Governance**: rule repairs first find the existing responsible location and what is affected, and reuse established plans. Major impact or complex dependencies get a plan first; independent review is used only for high-consequence operations and release claims.
- **High-risk safeguards**: operations that may cause major data or version loss, secret disclosure, hard-to-recover external effects, or changes to safety/permission boundaries get independent review, machine verification, and evidence checks before execution or a readiness claim, so an unchecked plan is not presented as finished.

This repo provides the complete meta instruction only. Tool-specific config files, imports, and installation locations should follow that tool's documentation or your Agent Handoff Kit setup. Ordinary ChatGPT and Claude web chat are not supported here as reliable project agents.

## What changes after installation

- The agent finds the relevant files, rules, and acceptance path before changing code.
- Research separates source, date, fact, inference, and unknowns.
- A new file follows an existing project or platform location instead of inventing a folder.
- The result is checked once against the completion criteria before completion; external writes, publishing, and state files are read back. Failure, interruption, or conflict cannot be reported as success.
- Calculations that are delivered or affect decisions are computed with a tool, not mentally.
- Complex work first confirms goals, scope, and completion criteria; when goals, sources, or branches are easily confused, one 🎯 line states what the work is aimed at.
- If a tool, sandbox, patch, or test is blocked, the AI diagnoses it and checks for partial writes, then chooses an authorized, safe, evidence-based remedy. Only necessary conditions it cannot supply are handed back to the user.
- External writes, release, access changes, and spending need appropriate explicit authorization, without asking again for valid permission. Reconstructable temporary artifacts created by the task may be cleaned up only under the complete instruction's narrow exception; secrets remain protected.
- A small single-file edit stays short. An operation that may cause major data or version loss, secret disclosure, or hard-to-recover external effects is reviewed before execution by another AI or a person who did not take part in producing it and has not received the author's reasoning or conclusions.
- You do not receive a half-finished plan that still needs its main checks. If a core condition is missing, the agent explains the affected part and continuation conditions while proceeding with independent safe work.

## Fast setup

1. Copy [prompt.en.md](prompt.en.md).
2. Open the correct project or workspace.
3. Paste it where your tool keeps long-term project instructions or rules, save it, then start a fresh task.
4. Try one small real task: ask the agent to read project rules, correct one small mistake, and check the result.

Use the current official instructions or your Agent Handoff Kit setup for tool UI names and long-term instruction locations.

## It does not make every task complicated

The instruction matches effort to impact. A clear small fix can be completed and checked directly. Work involving data, secrets, public release, or several dependent changes gets the extra checks and confirmation it needs.

You do not need to understand how the rules were assembled. Paste the full instruction into your tool, then begin with one small, real task.
