---
title: "𝗪𝗵𝗮𝘁 𝗶𝘀 𝗠𝗖𝗣 (𝗠𝗼𝗱𝗲𝗹 𝗖𝗼𝗻𝘁𝗲𝘅𝘁 𝗣𝗿𝗼𝘁𝗼𝗰𝗼𝗹)?"
EntryId: "20260704_113002_What_is_MCP_(Model_Context_Protocol)_"
BatchId: "26-07_e2e"
Section: "ai"
Topic: "large_language_models"
Tags: ["ai", "data", "devops"]
Headline: "𝗪𝗵𝗮𝘁 𝗶𝘀 𝗠𝗖𝗣 (𝗠𝗼𝗱𝗲𝗹 𝗖𝗼𝗻𝘁𝗲𝘅𝘁 𝗣𝗿𝗼𝘁𝗼𝗰𝗼𝗹)?"
PresenterName: "Sivasankar Natarajan"
PresenterKey: "in/sivasankar-natarajan"
PresenterUrl: "https://www.linkedin.com/in/sivasankar-natarajan"
PresenterAvatar: "https://media.licdn.com/dms/image/v2/D4E03AQH0fSIde5Nqlw/profile-displayphoto-shrink_200_200/B4EZdvd7CgH0AY-/0/1749921805109?e=2147483647&v=beta&t=cVBmcy6OLSGLaK-mgLf74XdzLZSjA_G_Ssxnn-_POyM"
AttributionStatus: "complete"
date: "2026-06-15T12:33:13Z"
DatePublished: "2026-06-15T12:33:13Z"
OriginalPostUrl: "https://www.linkedin.com/posts/sivasankar-natarajan_mcp-llms-opensource-share-7472264953941565440-EQnA/"
articleUrl: "https://www.linkedin.com/posts/sivasankar-natarajan_mcp-llms-opensource-share-7472264953941565440-EQnA/"
CanonicalUrl: "https://www.linkedin.com/posts/sivasankar-natarajan_mcp-llms-opensource-share-7472264953941565440-EQnA/"
LinkedInUrl: "https://www.linkedin.com/posts/sivasankar-natarajan_mcp-llms-opensource-share-7472264953941565440-EQnA/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQHUcn67XKyOEQ/feedshare-image-high-res/B56Z7LRX0VGUAY-/0/1781526791912?e=2147483647&v=beta&t=uWkNvklBg8el3ozGURjljy5hIJa_XpTe6CQP-dJ_aPo"
aliases:
  - "/articles/ai/20260704_113002_what_is_mcp__model_context_protocol__/"
---

## Content

𝗪𝗵𝗮𝘁 𝗶𝘀 𝗠𝗖𝗣 (𝗠𝗼𝗱𝗲𝗹 𝗖𝗼𝗻𝘁𝗲𝘅𝘁 𝗣𝗿𝗼𝘁𝗼𝗰𝗼𝗹)?

Most AI agents are trapped inside their own walls.
MCP is the protocol that connects them to the outside world data sources, tools, and workflows.

𝗪𝗵𝗮𝘁 𝗶𝘀 𝗠𝗖𝗣?

• MCP is an open-source standard that connects AI applications to external systems like data sources, tools, and workflows.

• It enables seamless integrations, allowing AI models like ChatGPT to access data, use tools, and perform tasks like web app creation or database queries.

• MCP simplifies development, reducing complexity and time by providing a standardized way to connect AI systems to various resources.

• It enhances AI capabilities, making models more powerful and personalized by allowing them to interact with external systems and data on behalf of users.

𝗕𝗲𝗳𝗼𝗿𝗲 𝗠𝗖𝗣:

LLM → Slack, Google Drive, GitHub (separate connections for each).

Every integration is custom. Every tool requires its own API client. Every agent reinvents the wheel.

𝗔𝗳𝘁𝗲𝗿 𝗠𝗖𝗣:

LLM → Unified API (MCP) → Slack, Google Drive, GitHub.

One protocol. One connection layer. Every tool accessible through a standardized interface.

𝗛𝗼𝘄 𝗠𝗖𝗣 𝗪𝗼𝗿𝗸𝘀?

User → User Query → MCP Client → Invoke Graph → LangGraph → Route Request → OpenAI GPT → Tool Decision → Call MCP Tool → MCP Server → External API Call → External APIs → API Response → MCP Server → Tool Result → OpenAI GPT → Generate Response → MCP Client → Natural Language Response → Final Result User → Agent Response → User.

𝗧𝗵𝗲 𝗙𝗹𝗼𝘄:

1. User sends a query to the MCP Client.
2. MCP Client invokes LangGraph to route the request.
3. OpenAI GPT makes a tool decision and calls the MCP Tool.
4. MCP Server makes an external API call to the appropriate service (Slack, Google Drive, GitHub, etc.).
5. External API returns a response to the MCP Server.
6. MCP Server sends the tool result back to OpenAI GPT.
7. OpenAI GPT generates a natural language response.
8. MCP Client delivers the final result to the user.

Before MCP, every agent built its own integrations. After MCP, every agent shares the same connection layer.

MCP is the protocol that turns isolated AI models into connected AI agents.

Are you building AI agents with custom integrations or with MCP?

♻ Repost this to help your network get started
➕ Follow for Sivasankar more

Original post: [View on LinkedIn](https://www.linkedin.com/posts/sivasankar-natarajan_mcp-llms-opensource-share-7472264953941565440-EQnA/)

Presenter: [Sivasankar Natarajan](https://www.linkedin.com/in/sivasankar-natarajan)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQHUcn67XKyOEQ/feedshare-image-high-res/B56Z7LRX0VGUAY-/0/1781526791912?e=2147483647&v=beta&t=uWkNvklBg8el3ozGURjljy5hIJa_XpTe6CQP-dJ_aPo)

