---
title: "Running Your Own AI: A Practical Guide to Local LLMs"
date: 2026-12-17
slug: "running-your-own-ai-local-llms"
draft: false
tags: [ai, local-llm, homelab]
summary: "Hardware decides how smart your model can be; the harness decides whether it's useful; the client decides whether you can work. The full local-LLM playbook — with two free cheat sheets."
---
# Running Your Own AI: A Guide to Local LLMs

If you’ve spent any time with Claude or ChatGPT over the last year, you’ve likely felt a strange tension. On one hand, these tools are breathtakingly capable. On the other, there is a nagging sense of precariousness. You are renting your intelligence from a cloud provider. If their pricing changes, if their filters become too restrictive, or if you have a sudden requirement for absolute data privacy that a "Terms of Service" agreement can't satisfy, you are at their mercy.

This is why we are seeing a significant trend among small-to-medium business owners and process-oriented professionals: the move toward local AI. 

Running a Large Language Model (LLM) on your own hardware isn't just for the "homelab" hobbyists or cybersecurity experts. It’s about cost predictability, total control over your data, and the ability to build systems that don't break when an API provider decides to deprecate a model version. 

However, moving from a browser tab to your own hardware is a jump in complexity. To do it right—so that the AI is actually useful for work rather than just a technical curiosity—you need to think about your setup in three distinct layers: the Hardware, the Harness, and the Client.

## The Hardware Layer

When you start looking at local AI, the first thing you’ll encounter is "parameter counts." You'll see numbers like 7B, 30B, or 120B. Think of parameters as the number of connections in the model's brain; generally, more parameters mean more world knowledge and better reasoning.

In our experience, the sweet spot for professional utility is around the 30B-parameter mark. Models in this class are where local AI stops feeling like a toy and starts feeling like a genuinely capable assistant. To make these fit on consumer or prosumer hardware, we use something called "quantization" (specifically Q4 or 4-bit). This effectively compresses the model. A 30B model with Q4 quantization takes up roughly 16 to 18 GB of space in your memory.

But here is the trap most people fall into: they think if a model is 18 GB, they just need a 20 GB card. 

Weights (the model itself) are only half the bill. You also need room for the KV cache, which is essentially the "working memory" of a conversation. If you want the AI to remember a long document or a complex thread—say, 100k tokens of context—you need significant additional memory headroom. This becomes even more critical if you want to run "subagents"—concurrent threads where one AI manages others. Subagents multiply your memory demand because each thread needs its own slice of that working memory.

Depending on your budget and technical comfort, there are four main paths for hardware:

| Box | Memory | Ballpark Price |
|---|---|---|
| Strix Halo box (AMD unified memory) | Up to ~128 GB unified | Close to $5k |
| NVIDIA DGX Spark (unified/clusterable) | 128 GB | About $7k |
| Mac Studio (Apple Silicon unified) | 96 GB M5 Ultra / 128 GB M5 | Around $6k |
| PC + GPU Workstation (NVIDIA discrete) | VRAM-bound (varies by card count) | Several $k up to $50k+ |

The primary distinction here is between **Unified Memory** and **Discrete VRAM**. In a Mac Studio or a Strix Halo box, the CPU and GPU share one giant pool of memory. It’s simple, quiet, and power-efficient. In a PC workstation with NVIDIA cards, you have dedicated VRAM. This is significantly faster, but you are strictly limited by the memory on those specific cards; if you run out of VRAM, the system usually slows to a crawl or crashes.

## The Current Model Generation

Once you have the hardware, you need to choose which "brain" to load into it. The landscape moves fast, but currently, three families dominate the open-weights space: Qwen, DeepSeek, and Gemma.

The **Qwen** line remains a powerhouse for technical work, but the landscape has shifted. Our current flagship local pick is **Qwen3.8-Flash-Next ("QNF")**, which isn't just a speed option—it's significantly smarter than Qwen4 35B, offering intelligence roughly on par with last year's frontier models. If you have substantial hardware (around 256 GB of RAM), you can step up to **DeepSeek V4.1 Flash** at a low quantization (Q2/Q3) for intelligence closer to earlier this year's frontier models. For prose and creative writing, we still lean on **Gemma 4**, which continues to punch above its weight.

Then there is the **Gemma 4** family from Google. The **31B** model is a dense workhorse, while the **26B A4B** provides a faster MoE alternative. For smaller machines, they offer 12B and E4B versions. Interestingly, while Qwen wins on code and logic, we’ve found that Gemma 4 often punches above its weight in prose and natural writing.

To understand how these fit together, you need to understand the difference between **Dense** and **MoE (Mixture-of-Experts)** models.

A **Dense** model is like a specialist who uses their entire brain for every single word they speak. It’s thorough, but it's computationally expensive and slower. An **MoE** model (like those noted as A3B or A4B) is more like a committee. The model has a large total number of parameters, but for any given token, it only activates a small subset ("experts"). This allows you to get the knowledge of a massive model with the speed and compute requirements of a much smaller one. This is why a 100B+ MoE can run on hardware that would completely choke on a dense 100B+ model. If you do have serious GPU VRAM, though, the dense option deserves a look: **Qwen3.8 27B** is a fantastic dense model — with reasonable context headroom, its entry point is just 2x RTX 3090.

A word of honesty: no local 30B model currently matches the "frontier" models (the top tiers of Claude, GPT, or Gemini) on extremely hard reasoning tasks. The delta is real. To calibrate your expectations, we highly recommend checking the [Artificial Analysis Leaderboards](https://artificialanalysis.ai/leaderboards/models). You can download these open weights from [Hugging Face](https://huggingface.co).

## The Harness: Where Usefulness Comes From

If you just install a model and start chatting with it, you have what we call "a brain in a jar." It is intelligent, but it cannot *do* anything. It cannot check your email, search the web for a recent news story, or read a file on your hard drive.

The **Harness** is the layer of tooling and automation that connects the model to the real world. We strongly recommend running your harness on its own separate machine. Your model machine should dedicate every single gigabyte of memory to the model weights and the KV cache. The harness—the "glue" code, the tools, and the business-process automations—should live elsewhere so it doesn't compete for those precious resources.

The most important part of a modern harness is the **MCP (Model Context Protocol)** landscape. MCP allows you to plug "servers" into your AI that give it specific abilities. Some essential MCP tools include:
*   **Web Search & Crawling:** Allowing the AI to find current information rather than relying on its training data.
*   **Messaging Hooks:** Integration with Slack or Discord.
*   **Service Integrations:** Connections to Gmail, HubSpot, Google Maps, or GitHub.
*   **Filesystem Access:** The ability to read and write files locally.

You can explore the directory of available tools at [mcpservers.org](https://mcpservers.org). Without filesystem access and web search, a local AI is barely usable for business; with them, it becomes an agent.

Beyond tools, the harness includes **Skills**. These are essentially written process playbooks or SOPs that you give the agent to follow. This is how you turn a general-purpose chat model into a "Research Assistant" or a "Lead Qualifier."

To tie this all together, we use [LiteLLM](https://www.litellm.ai). LiteLLM acts as a universal gateway. It provides one consistent API surface for every model and tool you own, regardless of which machine they are running on. If you decide to swap your Qwen model for a Gemma model, you only change it in the gateway; your clients and tools don't have to be reconfigured.

## The Client: Being Resourceful

The client is the actual interface where you spend your day. You aren't stuck with a basic terminal; there are several sophisticated options:
*   [pi](https://pi.dev) (for an agentic, coder-centric experience).
*   [OpenCode](https://opencode.ai).
*   [Open Web UI](https://openwebui.com) (for a ChatGPT-like web interface).

Being "resourceful" with your client means being careful with your context window. You don't want to flood the model with noise, but you want a client that supports the features you need—like system prompts and easy switching between models. 

For those on Mac, [oMLX](https://omlx.ai) is an excellent "easy button." It’s a native macOS inference server that provides an OpenAI-compatible API and uses paged SSD KV caching to keep long sessions fast without eating all your RAM.

## The Ideal Three-Machine Setup

If you want a professional-grade local AI system, the goal is separation of concerns. We recommend a three-machine architecture:

1.  **The Model Machine:** This is your heavy lifter. Its only job is to serve the biggest, smartest model you can afford with as much context headroom as possible. It needs to be sized for concurrent requests, because once you start using subagents, one prompt might trigger four different model calls simultaneously.
2.  **The Harness Machine:** A modest machine that runs your LiteLLM gateway and your MCP tools. By keeping this separate, you ensure the "tools" don't steal memory from the "brain."
3.  **The Client Machine:** Your laptop. This is a thin client where you interact with the system.

This separation prevents what we call "the dinner table argument"—that moment when your tools and your model fight over the same pool of RAM, causing the whole system to lag or crash. If you aren't looking to build this from scratch, there are off-the-shelf harnesses like Hermes or OpenClaw that can simplify the process.

## A Worked Example: The Homelab

To give you a concrete example, our own setup follows this exact shape. We call our main compute machine "Matrix"—it’s a GPU workstation with two NVIDIA cards using vLLM to serve a 27B-class Qwen model for daily work, and Ollama to serve Gemma when we need better prose.

We have a Mac Studio serving as a secondary model provider for redundancy and specific tasks. All of this is routed through a stable gateway layer (LiteLLM) running on a third box, which also hosts our MCP tools and process skills. We interact with everything through [pi](https://pi.dev) — running on a Mac laptop or on the Mac Studio itself.

Why pi? It's a simple, clean, stripped-down client — deliberately so. The trade-off is that you usually want to install extensions on pi to gain additional capabilities. The ones we use daily:

*   **pi-provider-litellm** — points pi at our LiteLLM proxy, so models and tools come from the gateway instead of being wired into the client.
*   **pi-subagents** — lets the client delegate work to subagents; worth it once you have the context headroom and multiple sessions available (which, per the hardware section, is exactly what the model machine is sized for).
*   **pi-goal** — enables the client to autonomously iterate toward a goal instead of waiting for the next prompt.

If you are interested in the technical plumbing, we've made the configurations public:
*   [homelab-ai-workstation](https://github.com/choukalos/homelab-ai-workstation) (The compute side).
*   [homelab-ai-harness](https://github.com/choukalos/homelab-ai-harness) (The gateway, tools, and skills side).

## A Final Note on Media

You may be wondering about image, video, or music generation. It is important to note that those are a completely different world. They use diffusion models rather than LLMs, requiring different hardware optimizations and entirely different tooling. We'll cover the "Local Creative Suite" in a separate post.

***

If you're serious about this: [download the full-build cheat sheet](https://choukalos.com/files/ai/local-llm-cheatsheet-serious.html).
Got a spare PC or Mac? [Start small with this one instead](https://choukalos.com/files/ai/local-llm-cheatsheet-spare.html).