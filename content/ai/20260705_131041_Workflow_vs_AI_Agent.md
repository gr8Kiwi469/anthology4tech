---
title: "Everyone's racing to build AI agents."
EntryId: "20260705_131041_Workflow_vs_AI_Agent"
BatchId: "26-07_e2e"
Section: "ai"
Topic: "large_language_models"
Tags: ["ai"]
Headline: "Everyone's racing to build AI agents."
PresenterName: "Basia Kubicka"
PresenterKey: "in/basiakubicka"
PresenterUrl: "https://www.linkedin.com/in/basiakubicka"
PresenterAvatar: "https://media.licdn.com/dms/image/v2/D4E03AQFhsOqIGrqrpw/profile-displayphoto-scale_200_200/B4EZ35ONAgIwAs-/0/1778002747133?e=2147483647&v=beta&t=F1dcMpnuhsSybXFc25ANepuPuqbPcOw7O-QPY-L2bus"
AttributionStatus: "complete"
date: "2026-06-30T21:30:40Z"
DatePublished: "2026-06-30T21:30:40Z"
OriginalPostUrl: "https://www.linkedin.com/posts/basiakubicka_everyones-racing-to-build-ai-agents-nobodys-share-7477836028095979522-7yTm/"
articleUrl: "https://www.linkedin.com/posts/basiakubicka_everyones-racing-to-build-ai-agents-nobodys-share-7477836028095979522-7yTm/"
CanonicalUrl: "https://www.linkedin.com/posts/basiakubicka_everyones-racing-to-build-ai-agents-nobodys-share-7477836028095979522-7yTm/"
LinkedInUrl: "https://www.linkedin.com/posts/basiakubicka_everyones-racing-to-build-ai-agents-nobodys-share-7477836028095979522-7yTm/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQEYvxx1QLicZQ/feedshare-shrink_1280/B56Z8acPq3IgAQ-/0/1782855039948?e=2147483647&v=beta&t=XUREoNowbxygtS-h3W47aeyeErS1Pjx4IG1wYXQANKI"
aliases:
  - "/articles/ai/20260705_131041_workflow_vs_ai_agent/"
---

## Content

Everyone's racing to build AI agents.
Nobody's asking what they have to give up to get one.

Microsoft released a guide on building reliable (voice) agents.
They summarized it well in one line: 

"Over-engineering is its own kind of unreliability."

Half the time, you don't need an agent; you need a workflow.
If the steps never change, why let a model improvise them? 

The fanciest Agent wins the demo and loses the call.
Whichever you choose, it comes down to one word: reliability.

Here's the part most people get wrong.
The difference isn't the topic - it's whether the request can be scripted: 

1⃣ Workflow 
↳ Not an agent. The path is fixed in code - the model never chooses the route.
↳ Best for high-volume lookups with one answer: balance checks, store hours, order status.
↳ Cheap, predictable, and nothing to hallucinate.
↳ What you give up: flexibility. Go off-script, and it can't adapt - it breaks or hands off.
↳ Pick it when: the steps never change, and a wrong answer costs more than a rigid one.

2⃣ AI Agent 
↳ The model drives: it understands free speech, picks tools, and decides what to do next.
↳ Earns its place when you can't script the input: billing disputes, rescheduling around constraints, "I think I used a different email."
↳ Flexible and natural - but it needs grounding + guardrails to stay reliable.
↳ What you give up: predictability. You trade a fixed path for a model that can wander - reliability becomes your job, not a default.
↳ Pick it when: the request can't be planned in advance, and adaptability is worth the overhead.

And inside the voice agent, you pick how it speaks.
Two architectures:

2a. Cascaded: speech-to-text → LLM → text-to-speech
↳ You see the text at every step, so you can log, ground, and guardrail it.
↳ Usually cheaper to run - text tokens cost far less than audio.
↳ Trade-off: more latency and stiffer turn-taking. It can talk over people.
↳ Pick it when: you need to inspect and control every turn more than you need it to feel human.

2b. Real-time speech-to-speech (the premium tier)
↳ Very low latency, fluid barge-in, the most natural turn-taking.
↳ Trade-off: visibility and budget. You're paying premium audio-token rates, and it's far harder to inspect and constrain.
↳ Pick it when: the conversation itself is the brand, and naturalness is worth losing the glass box.

It's not about choosing either/or for the use case. 
It's about knowing how to mix them together within one use case
For the optimum reliability-to-experience ratio

So before you build anything, 
match the solution to the problem, not the hype.

Full Microsoft paper: https://lnkd.in/gKkx3FZ8 

Which tier does your use case actually need?
Drop a comment below.

♻ Repost to help someone shipping AI agents in your network.
And follow Basia Kubicka for more on building with AI.

--
PS. I'm running a FREE workshop on July 28th: 

Voice Agents in Production: Latency & Evals at 5K Calls/Day

RSVP here: https://lnkd.in/gNmkfJ7J

Original post: [View on LinkedIn](https://www.linkedin.com/posts/basiakubicka_everyones-racing-to-build-ai-agents-nobodys-share-7477836028095979522-7yTm/)

Presenter: [Basia Kubicka](https://www.linkedin.com/in/basiakubicka)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQEYvxx1QLicZQ/feedshare-shrink_1280/B56Z8acPq3IgAQ-/0/1782855039948?e=2147483647&v=beta&t=XUREoNowbxygtS-h3W47aeyeErS1Pjx4IG1wYXQANKI)

