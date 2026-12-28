---
title: "Half the \"AI agents\" shipped in 2025 were 3,000 lines of orchestration code the model no longer needs."
EntryId: "20260712_121929_Agent_Framework_vs_Agent_Harness"
BatchId: "26-07_e2e"
Section: "ai"
Topic: "large_language_models"
Tags: ["ai"]
Headline: "Half the \"AI agents\" shipped in 2025 were 3,000 lines of orchestration code the model no longer needs."
PresenterName: "Brij Kishore Pandey"
PresenterKey: "in/brijpandeyji"
PresenterUrl: "https://www.linkedin.com/in/brijpandeyji"
PresenterAvatar: "https://media.licdn.com/dms/image/v2/D4D03AQHyGVYC9NIZ4w/profile-displayphoto-scale_200_200/B4DaBatcvHKQAc-/0/1788228261096?e=2147483647&v=beta&t=fjwvKJ_dz3-DBF2EFg93D_mBjJ4vazZR2yY-TuWhQwc"
AttributionStatus: "complete"
date: "2026-07-05T12:23:44Z"
DatePublished: "2026-07-05T12:23:44Z"
OriginalPostUrl: "https://www.linkedin.com/posts/brijpandeyji_half-the-ai-agents-shipped-in-2025-were-share-7479510322765127680-vLTU/"
articleUrl: "https://www.linkedin.com/posts/brijpandeyji_half-the-ai-agents-shipped-in-2025-were-share-7479510322765127680-vLTU/"
CanonicalUrl: "https://www.linkedin.com/posts/brijpandeyji_half-the-ai-agents-shipped-in-2025-were-share-7479510322765127680-vLTU/"
LinkedInUrl: "https://www.linkedin.com/posts/brijpandeyji_half-the-ai-agents-shipped-in-2025-were-share-7479510322765127680-vLTU/"
Images:
  - "https://media.licdn.com/dms/image/v2/D4D22AQGVkN0ikbPSFA/feedshare-image-high-res/B4DZ8yPAXWKYAU-/0/1783254222783?e=2147483647&v=beta&t=tynaky05OMqG_fcndeCRlesodhwlCEgkU6o4GV-HRHE"
aliases:
  - "/articles/ai/20260712_121929_agent_framework_vs_agent_harness/"
---

## Content

Half the "AI agents" shipped in 2025 were 3,000 lines of orchestration code the model no longer needs.

That's the framework vs harness divide — and most teams are on the wrong side of it without knowing.

It sounds academic. It isn't. It decides who owns your agent loop, where your failures live, and whether model upgrades improve your system or just make your code redundant.

𝗪𝗵𝗮𝘁 𝗮𝗻 𝗔𝗴𝗲𝗻𝘁 𝗙𝗿𝗮𝗺𝗲𝘄𝗼𝗿𝗸 𝗜𝘀

A construction kit. You own the loop.

LangGraph, CrewAI, Google ADK, Microsoft Agent Framework — they give you primitives (graphs, crews, nodes, typed workflows), and you write the code that wires them together.

You decide the orchestration logic, the state machine, tool calls, retries, memory, termination.

The intelligence lives in YOUR architecture. The model is a component you call.

𝗪𝗵𝗮𝘁 𝗮𝗻 𝗔𝗴𝗲𝗻𝘁 𝗛𝗮𝗿𝗻𝗲𝘀𝘀 𝗜𝘀

A finished agent runtime. The vendor owns the loop.

Claude Code, Codex CLI, Gemini CLI, Oracle AI Database's Select AI Agent — the loop already exists: context management, tool execution, permission gates, sandboxing, sub-agents, compaction.

You don't build the loop. You configure and extend it — Skills, MCP servers, hooks, plugins, custom tools.

The intelligence lives in the MODEL + HARNESS. Your job is shaping the environment it operates in.

𝗧𝗵𝗲 𝗦𝗶𝘅 𝗗𝗶𝗺𝗲𝗻𝘀𝗶𝗼𝗻𝘀 𝗧𝗵𝗮𝘁 𝗦𝗲𝗽𝗮𝗿𝗮𝘁𝗲 𝗧𝗵𝗲𝗺

1. Loop ownership → you write it vs vendor ships it

2. Extension → code vs configuration (skills, MCP, hooks)

3. Abstraction → primitives vs a working agent on day one

4. Failure surface → orchestration bugs vs context and permission design

5. Upgrades → refactor when models improve vs improvements arrive free

6. Control → total vs bounded — you trade control for capability

𝗧𝗵𝗲 𝗦𝗵𝗶𝗳𝘁 𝗡𝗼𝗯𝗼𝗱𝘆 𝗔𝗻𝗻𝗼𝘂𝗻𝗰𝗲𝗱

2023–2024 was the framework era. Models were weak, so we compensated with elaborate orchestration.

2025–2026 is the harness era. Models got strong enough that a good harness + well-designed context beats most bespoke orchestration.

It's the bitter lesson, replayed for agents: scaffolding you hand-build gets absorbed by the layer below you.

Even the framework vendors see it. Microsoft merged AutoGen and Semantic Kernel into one unified Agent Framework. Oracle moved the agent runtime INTO the database. The stack is consolidating around fewer, deeper loops.

Frameworks still win where workflows are genuinely custom — regulated pipelines, deterministic guarantees, deep integrations. A real category. Just smaller than we thought.

So the real question is no longer "which framework?"

It's: does the loop I need already exist — and should I be building an agent, or an environment for one?

Where do you draw the line — is a harness just a framework with strong opinions baked in, or a fundamentally different layer of the stack?

Original post: [View on LinkedIn](https://www.linkedin.com/posts/brijpandeyji_half-the-ai-agents-shipped-in-2025-were-share-7479510322765127680-vLTU/)

Presenter: [Brij Kishore Pandey](https://www.linkedin.com/in/brijpandeyji)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D4D22AQGVkN0ikbPSFA/feedshare-image-high-res/B4DZ8yPAXWKYAU-/0/1783254222783?e=2147483647&v=beta&t=tynaky05OMqG_fcndeCRlesodhwlCEgkU6o4GV-HRHE)

