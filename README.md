# Brand Builder: a self-learning content system

A multi-agent system that runs a personal brand like a small content team. It starts by interviewing you about **your** goal (clients, a job, hires, investors, users…) and audience, then studies what works for top creators in your space, works out post formats that fit that goal, drafts in your voice from your real stories, checks every draft like a PR lead would, and learns from your results every week.

It runs as an **Obsidian vault** driven by **Claude** agents, with **n8n** for ingestion. No app, no database: every agent is a markdown instruction file, and the system's "memory" is the notes it writes and the rules it refines.

> This repo is the framework only: the agents, templates, setup and workflows from the system I run day to day, with none of my data in it. It adapts to whoever sets it up, and ships with a **starter playbook**: 50+ principles the system learned from ~570 real LinkedIn posts, as a head start you test on your own account.

---

## What it does

```mermaid
flowchart LR
    You((You)) <--> Chief
    subgraph Learn
        Q[(00 Quarantine<br/>untrusted)] --> Researcher --> Library[(02 Library)]
        Library --> Analyst --> Playbook[(03 Playbook)]
    end
    subgraph Create
        Interviewer --> StoryBank[(01 Me<br/>Story Bank)]
        StoryBank --> Writer[LinkedIn / Substack Writer]
        Playbook --> Writer
        Writer --> BM[Brand Manager]
    end
    subgraph Improve
        Results[(Published posts<br/>+ your edits)] --> Learner
        Learner -->|refines| Playbook
        Learner -->|proposes changes| Agents[Agent files]
    end
    Chief --> Researcher & Analyst & Interviewer & Writer & Learner
    BM --> Chief
    n8n[n8n: RSS + scraper] --> Q
```

**10 agents, one point of contact.** You talk only to the **Chief**, which routes each request to a specialist and runs it as an isolated sub-agent (fresh context, one job), then checks the result before reporting back.

| Agent | Job |
|---|---|
| **Chief** | Routes requests, dispatches specialists, verifies their output |
| **Researcher** | The *only* agent that reads outside content. Turns posts and articles into structured breakdowns |
| **Analyst** | Finds *why* top posts work and writes per-platform playbooks with confidence levels |
| **Interviewer** | Runs the setup interview, then pulls real stories out of you and files them in a Story Bank |
| **LinkedIn / Substack Writers** | Draft from *your* words, modelled on proven post structures |
| **Brand Manager** | Final gate: fact-checks every claim, media-trains, scores voice, enforces anonymity |
| **Engager** | Drafts comments that add something, under strict guardrails |
| **Learner** | Reads results and your edits weekly, promotes or retires principles, proposes agent changes |
| **Designer** | Visuals (parked until the writing works) |

## Design decisions worth looking at

**0. It adapts to you, not a template.**
The first run is a setup interview: your goal, the audience that matters for it, what success looks like (calls, sign-ups, inbound, not likes), your topics, your voice, and what's off-limits. Every agent reads that. Formats aren't built in: the Analyst proposes them from top posts that fit your goal, you approve them, and the Learner retires the ones that don't bring the right people.

**1. It learns in two directions.**
*Outside-in:* top creators' posts become "structure skeletons" (the beats, never the wording), and the best are marked as exemplars. *Inside-out:* every published post logs its numbers and your edits, and the Learner gradually lets your own data override outside advice. Principles move `hypothesis → working → proven → retired`, so nothing is trusted until there's evidence for it.

**2. Prompt-injection defence by architecture, not by hope.**
Anything written by someone else is treated as hostile.
- One door in: all outside content lands in `00 Quarantine/`, and n8n's container can only see that folder.
- One reader: only the Researcher opens it, and it flags any instruction-like text.
- Clean hand-off: other agents only ever see the Researcher's own summaries (excerpts capped at 2 lines).
- A per-agent **access map** says exactly what each agent can read and write.

**3. A drafting gate.** No drafting until a platform has 10+ exemplars and working-level principles. The system has to learn before it's allowed to write.

**4. Owner-first writing.** Writers shape your raw words (voice notes, messy text) and may not invent sentences, stories or numbers. Every claim must trace to a Story Bank note, the Proof Bank or a cited source, and the Brand Manager checks each one.

**5. Optional anonymous second identity.** A firewall keeps an anonymous Substack Persona fully separate: separate source material, a "Do Not Reveal" list, no story overlap, and a deliberately different voice.

**6. Self-improving agents.** Each agent file ends with a *Changelog & Lessons* section it appends to after every run. Each week the Learner reads these and proposes concrete edits to the agents for you to approve.

## Repo layout

```
03 Playbook/Starter LinkedIn Playbook.md   Head-start principles from ~570 analysed posts
CLAUDE.md          System constitution: goals, rules, safety, access map (agents read this first)
START HERE.md      Phase checklist
Weekly Rhythm.md   The weekly loop (~3–4 h/week)
Agents/            One instruction file per agent
Templates/         Structured note templates every agent fills in
Setup/             Setup guide + two importable n8n workflows
00 Inbox/ … 05 Results/   Empty vault structure with starter notes
```

## Getting started

1. Clone this repo and open the folder as a vault in [Obsidian](https://obsidian.md).
2. Give Claude access to the folder (e.g. Claude desktop with folder access, or Claude Code), and start a chat with:
   > Read `CLAUDE.md` and `Agents/Chief.md`, act as the Chief, and set me up.
3. Answer the setup interview (~20–30 min). It fills in your goals, positioning, voice and watchlist.
4. Optional: follow `Setup/Foundation Setup.md` to run n8n in Docker, fenced to the quarantine folder, so posts and articles arrive automatically.
5. Work through `START HERE.md`, phase by phase.

**Requirements:** Obsidian · Claude (with file access to the vault) · Docker + n8n (optional, for automatic ingestion) · an Apify account (optional, for the LinkedIn watchlist workflow).

## Stack
Claude (multi-agent orchestration via sub-agents) · Obsidian (markdown knowledge base) · n8n (RSS + scraping workflows) · Apify · Docker

---

Built by **Eoin Lawless**. MIT licensed. Use it, fork it, make it yours.
