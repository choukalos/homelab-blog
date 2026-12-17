---
title: "The 40x Marketer: How to Name the AI Agent You Already Built"
date: 2026-12-17
slug: "you-built-an-ai-agent"
draft: false
tags: [ai, agents, career]
summary: "She was laid off after building an AI-driven marketing organization that multiplies her output by something like 40x. Here's the anatomy of a work agent — and the industry vocabulary for what you built."
---
# The 40x Marketer: How to Name the AI Agent You Already Built

My wife has a friend who works in marketing. She was laid off last spring, but in the months leading up to that, she had quietly built something remarkable. She didn't just build a tool or a helpful script; she essentially constructed an AI-driven marketing organization with herself as the human in charge. 

Instead of spending her day executing repetitive tasks, she spent it acting as the CEO and final approver for a suite of automated systems. By her own estimate, this setup multiplied her output and time efficiency by something like 40x. She went from being a practitioner to being a manager of an AI workforce.

One of the core workflows in her "organization" was a review-monitoring agent. It watched Reddit, G2, and Capterra for mentions of her company, drafted responses, and posted them to Slack for her to approve before anything went public. 

She described it simply: "I got Claude to read a file I wrote and it messages us on Slack."

That description undersells it badly. What she built has an industry name, an architecture, and a set of patterns that companies are actively hiring people to design. Here is the vocabulary for those patterns—and a blueprint you can reuse.

## The Anatomy of a Work Agent

Let's use her review-monitoring project as our running example. It watches review sites for mentions of your company, competitors, or product category, drafts responses, and waits for a human okay before anything goes out.

Every agent you'll ever build—marketing or otherwise—is composed of these five pieces.

### 1. The Instruction File — who the agent is

At the root of her project was a plain-English markdown file (in the Claude Code world, it's often called `CLAUDE.md` or `AGENTS.md`). It described the agent's job, its rules, and—most importantly—what it could do alone versus what required a human.

Think of it as the job description plus employee handbook for a new hire. The AI reads it before every task. This is the file where the critical rule "never post anything publicly without approval" lives.

### 2. The Tools — what it can touch

On its own, an AI can only talk. Tools let it act: read a website, call a service, or post a message to Slack.

In the Claude and MCP world, these plug-ins are called MCP servers. MCP stands for Model Context Protocol—an open standard for connecting AI tools. You can think of it like USB for software peripherals: one standard plug, many devices. Slack has an official MCP ecosystem. Review-site access varies—some sites offer APIs or partner programs (G2 and Capterra have them), others need more care, so check each site's terms before promising access.

Without tools, the agent chats. With tools, it works.

> **A note on the tool landscape:** An LLM without tools is limited; at a bare minimum, for an agent to be truly usable, it needs access to the filesystem and web search. Beyond that, MCP tools exist for GitHub, Slack, email, and dozens of other services. I'll cover the broader tool landscape in a separate post.

### 3. The Process (or "Skill") — how the work gets done

This is the part she already knew how to do. Her file spelled out the procedure step by step: check these sites, find relevant mentions, judge whether it's worth a response (based on specific criteria), draft a reply in the company's voice, and send the draft to a human.

That's an SOP—a standard operating procedure. You've written these your whole career. The only difference now is that the employee who executes it reads plain English and never takes a break. In agent-speak, these written procedures are sometimes called "skills."

### 4. The Trigger — what starts the work

Agents don't run themselves. Something has to poke them: a schedule ("every morning at 8"), a message in Slack, or an incoming email.

This is the line between a chatbot and an agent. A chatbot answers when you ask. An agent receives work and acts on it without being asked. In a company setup, Slack often does double duty: it's both the trigger and the approval desk.

### 5. The Approval Loop — the human leash

The agent proposes; the human decides. Draft responses wait in Slack. You tweak, edit, or approve—and only then does anything go public.

This is what makes the whole thing safe to deploy at a company, and it's a feature, not a limitation. Brand voice, legal risk, and customer relationships stay in human hands. The agent does the reading and the first draft. You do the deciding.

![The anatomy of a work agent: the five pieces, the review-monitoring loop in practice, and an interview-vocabulary table — choukalos.com](https://choukalos.com/files/images/agent-anatomy.png)

## The Translation Table

When she described her system to others, here is what she was actually saying, translated into industry terms:

| What she said she did | The industry word |
|---|---|
| "I wrote Claude a file explaining the process" | Authoring an agent instruction file and a skill/SOP |
| "It watches Reddit and review sites" | Tool integration (API + web access via MCP) |
| "It messages us on Slack with drafts" | A human-in-the-loop approval workflow |
| "It checks every morning" | A scheduled, event-driven agent |
| "We review and tweak before posting" | Human-in-the-loop review / an approval gate |

Read that table again with the new labels. You didn't just "use AI." You designed and deployed an AI agent with a human approval loop—which is the exact pattern companies are hiring for.

## Boring but Important

Two pieces won't impress anyone in an interview, but skip them and your agent will annoy everyone within a week.

**Memory/state.** The agent has to remember what it already saw, or it will re-report the same Reddit comment every morning. A simple list or log file does this. Unglamorous; essential.

**Guardrails.** Write down what the agent must *never* do—post publicly, contact customers directly, spend money—and put it in the instruction file. Delegation without limits is how AI projects end up in incident reviews.

## "But There's No Engineer"

If you're keeping this going alone, there are skills an engineer would normally handle. None of them are mysterious, and every one is a fine Google or YouTube search away:

- **Git & GitHub** — version control, meaning save points and history for your files, and the way teams share work. Think of GitHub as Google Drive for projects, with undo.
- **Where it runs** — an agent needs a computer that's always on. A cloud server (a "VPS") or a service like GitHub Actions can run scheduled jobs so the agent checks in every morning without your laptop being open.
- **Local AI (local LLMs)** — running the AI models on your own hardware instead of renting them from a cloud provider. Many small and mid-sized companies are moving this way for privacy, cost, and control. I've written the dedicated post: [Running Your Own AI](https://choukalos.com/thoughts/running-your-own-ai-local-llms/).
- **APIs & keys** — the connections between tools and services, protected by API keys. Treat keys like house keys: never paste one into a chat, and never publish it on GitHub.
- **Prompting vs. process** — when you get a bad one-off answer, fix the prompt. When you get a *recurring* mistake, edit the SOP file. Fixing the process beats re-asking forever.
- **Testing your agent** — feed it real examples, check its drafts against what you would have written, refine the SOP. It's the same skill as writing an SOP a human follows, because it is.

You don't need all of these at once. You need to know they exist, so that when something breaks you're searching for the right term instead of starting over.

## Steal the Blueprint

The five pieces—instruction file, tools, process, trigger, approval loop—apply to far more than review monitoring. Campaign reporting. Lead follow-up. Competitive briefings. Any process you can write down as an SOP, you can hand to an agent, provided it proposes and a human decides.

To make the first build faster, I put together a starter kit: [download it here](https://choukalos.com/files/ai/agent-anatomy-starter-kit.zip). Inside you'll find an instruction-file template, a review-response SOP template, and a setup checklist that walks through the five pieces in order.

The vocabulary is the easy part. You already built the thing it describes.