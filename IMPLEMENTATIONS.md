# Ways to run the loop

The Compound Marketing loop is tool-agnostic. PLAN reads the records, WORK drafts
from them, REVIEW captures what happened, COMPOUND writes the lesson back. There
are only two questions: **which agent drives it** and **where the records live**.

Pick by the stack you already work in. Do not adopt a new tool to start. The
worst implementation you actually use beats the best one you admire.

---

## The short answer

| You are... | Use | Why |
|------------|-----|-----|
| A solo operator who wants to start today | **Claude Project or Custom GPT** | Paste the ledgers in as knowledge, ask before you plan. Zero setup. |
| A team already living in Notion | **Notion databases + Notion AI Q&A** | Native. Q&A reads across all three ledgers with citations. |
| Drowning in structured records (tests, calls, results) | **Airtable + AI fields** | Relational, high-volume, AI auto-tags on write. |
| Sitting on a pile of call transcripts | **NotebookLM** | Source-grounded answers with citations, free to start. |
| Comfortable in a repo and building agents | **Markdown + Claude Code** (this repo) | Version-controlled, composes into bigger agent systems. |
| Ready for the grown-up version | **Obsidian vault** | One connected graph an agent reads across. Where it all ends up. |

---

## First, pick the agent that drives the loop

The kit is three markdown records plus four prompts. Every agent runtime below
uses the same two primitives: a place for the prompts (its "skill" format) and a
place for the one rule that matters (its always-on instructions file). So the kit
ports to all of them with almost no rework, and **you do not need to be a Claude
Code user.**

| Runtime | Drop the 4 prompts in as | Put "Compound is non-negotiable" in | Best for |
|---------|--------------------------|-------------------------------------|----------|
| **Claude Code** | `/prompts/*.md` | `CLAUDE.md` | Terminal-comfortable, building agent systems |
| **Claude Cowork** | skills in the desktop app | the plugin's plain-language setup | **Non-technical marketers, no command line** |
| **OpenAI Codex** | a `SKILL.md` skill per prompt, called with `/skills` or `$` | `AGENTS.md` at the root | Codex / ChatGPT users |
| **Google Antigravity** | markdown skills (desktop app or `agy` CLI) | custom instructions | Gemini users |

Notes that actually matter:

- **Cowork is the one to hand a non-technical teammate.** Anthropic pitches it as
  "Claude Code for the rest of your work": same agent, graphical app, reads and
  writes your local folders, you talk to it in plain English. Point it at the
  folder holding your three records, describe the loop in a sentence, and let it
  assemble the skills. No repo, no terminal.
- **Codex** reads `AGENTS.md` before every task, so that file is where the rule
  lives. Each prompt becomes a skill folder. You can even use Record & Replay to
  have Codex draft a skill from watching you run the loop once.
- **Antigravity** defaults to Gemini 3.5 Flash and runs your markdown skills
  natively. Add an Anthropic API key if you want Claude driving instead. Free to
  download; you pay only for model calls.
- The records stay plain markdown in every case, so you can switch runtimes later
  without rewriting a thing.

---

## Then, pick where the records live

## 1. Claude Project or Custom GPT — the fastest start

Keep the three ledgers as plain docs. Drop them into a [Claude Project](https://claude.ai)
or a Custom GPT as knowledge files. Before you brief anything, ask "what do we
already know about selling to this segment." After a campaign, paste the review
in and have it rewrite the ledger rows.

- **Best for:** solo operators, first-timers, anyone who wants to feel the loop
  this afternoon.
- **The catch:** the two engines retrieve differently, and it matters.
  - **Claude Projects** load every file into context and reason across all of it
    at once, so cross-ledger questions ("compare what messaging won with what
    customers actually said") work natively. The cap is roughly 500 pages of
    total knowledge.
  - **Custom GPTs** use retrieval (RAG): they pull the chunks that match your
    question. This scales to far more documents but can miss a relevant row, and
    cross-document reasoning is weaker.
- **Rule of thumb:** while your ledgers are small, Claude Projects give more
  reliable answers. Once you have a large archive, Custom GPT retrieval scales
  better.
- **Cost:** included in a Claude Pro or ChatGPT Plus seat.

## 2. Notion databases + Notion AI Q&A — for teams already in Notion

Make each ledger a Notion database. Notion AI Q&A reads across your whole
workspace in natural language and returns answers **with source citations**, so
the PLAN step becomes a question you ask Notion, and it can even pull from
connected Slack and Google Drive.

- **Best for:** marketing teams whose knowledge already lives in Notion.
- **The catch:** Q&A is a paid add-on (about $10 per member per month), and
  Notion's database layer strains past a couple thousand rows if you lean hard on
  relations. Keep individual ledgers lean.
- **Cost:** Notion seat plus the AI add-on.

## 3. Airtable + AI fields — for high-volume structured records

If you generate a lot of records (every messaging test, every call logged, every
campaign result), Airtable is the stronger home. Its **AI fields** auto-
categorize, summarize, and extract sentiment the moment a record is created, so
half the COMPOUND step happens on write. Native automations can trigger the rest.

- **Best for:** ops-minded operators, RevOps-adjacent teams, anyone feeding the
  ledger from forms, Zapier, or transcripts at volume.
- **The catch:** Airtable is a database, not a writing surface. It is weak for
  long-form knowledge and you will want to pair it with a doc tool for narrative
  lessons. Pricier than Notion.
- **Cost:** Team plan and up.

## 4. NotebookLM — for a pile of call transcripts

Upload your call transcripts, win/loss interviews, and campaign reports as
sources. NotebookLM answers questions **grounded only in those sources, with
citations back to the exact line**, which makes it the cleanest way to build and
query a voice-of-customer ledger without fabricating a thing.

- **Best for:** the voice-of-customer ledger specifically, and any
  research-heavy, transcript-heavy operator.
- **The catch:** the free tier caps at 50 sources per notebook, and sharing is
  closer to "share a Google Doc" than real team collaboration. Great for solo or
  read-only team use, weaker as a shared writing system.
- **Cost:** free to start; Plus and Ultra raise the source limits.

## 5. Markdown + Claude Code — this repo

Flat markdown ledgers in a git repo, read and written by Claude Code with the
four prompts in `/prompts`. Version-controlled, diff-able, and it composes into
bigger agent systems later.

- **Best for:** technical operators and anyone building a fleet of agents around
  the loop.
- **The catch:** assumes comfort with a repo and a terminal. That narrows the
  audience, which is exactly why the five options above exist.
- **Cost:** a Claude seat.

## 6. Obsidian vault — the grown-up version

Once you have a year of rows, move the ledgers into an Obsidian vault where every
quote, result, and campaign links to the others, and an agent reads across the
whole connected graph before drafting. This is where the loop ends up. You do not
need it to begin.

When you get here, don't design it from scratch. The full blueprint is open-
sourced as **[Governed Second Brain](https://github.com/raven-sourav/governed-second-brain)**:
a five-layer model for running a whole team on one shared, agent-operated vault,
with the governance rule that keeps it honest (agents capture freely, humans
ratify what becomes customer-facing truth). Fork it.

- **Best for:** operators and teams ready to run a real second brain.
- **The catch:** more setup and discipline than any single-tool option. It needs
  Obsidian, a sync layer, git, and an MCP server wired up. It's the destination,
  not the on-ramp.
- **Cost:** Obsidian is free; AI access via plugins or MCP.

---

## The one thing that does not change

Whichever you pick, the COMPOUND step is non-negotiable and the ledger is the
asset. The tool is just where the asset lives. Start in the one you already open
every day, and move up the list only when the ledger outgrows it.
