# Frontira Agent Mode

Companion materials for reading Frontira articles with an AI agent.

This repo is not the Frontira website codebase. It is an agent-readable knowledge pack for turning Frontira insights into concrete business workflow analysis, AI adoption decisions, and pilot plans.

## How to Use

Paste this into Codex, Claude Code, ChatGPT, or another agent:

```text
You are helping me use a Frontira article.

Use this companion GitHub repo as your source of truth:
https://github.com/Frontira/frontira-agent-mode

Start with:
- README.md
- AGENTS.md
- frontira-principles.md
- prompts/business-problem-audit.md
- prompts/pilot-plan.md
- prompts/workflow-classification.md

Then open the article folder that matches the Frontira article I am reading.

Do not just summarize the article. Help me apply it to my organisation, workflow, or decision.

First return:
1. the cleanest version of the article's argument;
2. the business problem this is most relevant to;
3. one workflow or pilot I should inspect next.
```

## Structure

```text
frontira-agent-mode/
  README.md
  AGENTS.md
  frontira-principles.md
  prompts/
  articles/
  case-studies/
  sources/
```

## Article Folders

- `articles/stop-chasing-tech-and-start-solving-problems`
- `articles/the-convergence-of-ai-language-models-and-automation`
- `articles/from-guidelines-to-growth-how-orf-can-leverage-ai-automation-without-compromising-quality`
- `articles/from-paper-to-people-from-strategic-vision-to-organizational-fitness`
- `articles/managing-expectations-is-the-silver-bullet-to-cx`
- `articles/we-broke-our-own-model-before-helping-others-break-theirs`
- `articles/disposable-software`
- `articles/agentic-transformation`

## What Agents Should Produce

Good outputs from this repo are practical:

- a business problem audit;
- a workflow classification;
- a pilot plan;
- a review loop;
- a workshop agenda;
- a reusable artifact the user can keep improving.

Bad outputs are generic:

- trend summaries;
- tool lists before problem definition;
- vague "AI strategy" advice;
- automation recommendations without owners, inputs, metrics, and review loops.
