---
title: "Writing Production Code at the Customer Site — The FDE's Technical Playbook"
date: 2026-12-11
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, coding-agents]
description: "Code written embedded at a customer site has different constraints than code written in your own company's codebase — unfamiliar infrastructure, unfamiliar data, and a much shorter feedback loop to a stakeholder who isn't an engineer."
mermaid: true
---

Yesterday's post covered discovery — figuring out what to build before you build it. This one covers what changes once you're actually writing the code, because the defining technical characteristic of FDE work isn't the discovery process or the customer relationship — it's that whatever you write has to actually run, correctly, in an environment you don't control and usually don't fully understand yet. [The earlier role-comparison post in this series](/posts/fde-industry-comparison-openai-scale-databricks-palantir/) draws this line clearly: a pre-sale solutions architect's prototype needs to demo well; an FDE's code needs to survive production.

That one distinction cascades into a set of constraints that a product engineer working in their own company's codebase, or a pre-sale engineer building a throwaway demo, simply doesn't carry at the same weight.

```mermaid
flowchart TD
    Base[Standard production-code bar:\ncorrectness, tests, review]
    Base --> L1[+ Unfamiliar infrastructure\nno months to learn it first]
    Base --> L2[+ Customer's security/compliance\nconstraints, not your own]
    Base --> L3[+ Handoff requirement\ncustomer engineers maintain it after you leave]
    Base --> L4[+ Introducing eval/observability\npractices where none existed]
```

## Unfamiliar infrastructure, on a short clock

A product engineer joining a new internal team usually gets weeks or months before they're expected to ship against unfamiliar internal systems — time to read the docs, ask around, break things safely in a staging environment. An FDE embedded at a customer site rarely gets that runway. The engagement has a timeline, the customer is paying for outcomes, and the internal APIs, data schemas, and auth flows you're integrating against are new to you on day one and need to be productive by week two or three.

That's not a complaint about the job — it's just a real constraint worth naming, because it changes how you work. You lean harder on asking the customer's own engineers direct questions instead of spending days reverse-engineering undocumented behavior yourself. You build smaller, more defensive integration points than you would in a system you already trust, because you genuinely don't yet know all the ways the customer's API can surprise you. And you accept that your first week's mental model of their systems will probably be wrong in some specific way you haven't discovered yet.

## Someone else's security and compliance posture

Writing code inside your own company, you operate under security practices you presumably already understand, shaped by people you can walk over and ask. At a customer site, you're operating under their security and compliance constraints instead — their data classification rules, their approval process for touching production data, their definition of what counts as an acceptable external dependency. None of that is optional, and figuring it out late is exactly the kind of blocker [the discovery post in this wave](/posts/fde-discovery-process-customer-engagement/) flagged as the one most likely to derail a build if it's skipped early.

In practice this usually means less control over the deployment environment than you'd have building a feature at home. You might not get to choose the hosting, the logging setup, or even which libraries are approved for use. That's a real loss of autonomy compared to internal product work, and it's worth going in with that expectation set correctly rather than discovering it mid-engagement and treating it as an obstacle someone forgot to mention.

## Code that outlives you on the account

This is the constraint that most changes day-to-day engineering discipline, and it's easy to underweight if you're used to writing quick internal prototypes that only you will ever touch again. FDE code at a customer site often needs to be maintainable by the customer's own engineers after the engagement winds down, or handed off to a Staff-level FDE or account team for longer-term support — [the Staff/Senior requirements post from earlier in this series](/posts/staff-senior-fde-requirements/) gets into how that ownership structure typically works at the senior end of the role.

That means documentation and code clarity matter here in a way they simply don't for a quick proof-of-concept nobody else will read. A clever one-off script that only makes sense to the person who wrote it is a liability the moment you're not the one maintaining it anymore — and on this job, you very often won't be. Err toward code that a competent engineer who's never met you can pick up from a README and a clean commit history, not code that only works because you remember the three undocumented assumptions baked into it.

## Introducing eval and observability where none existed

This blog has covered eval and observability practice for agent and RAG systems extensively elsewhere, so I won't re-litigate the how-to here. What's specific to the FDE context is who's introducing those practices and where. A lot of the customer environments an AI-focused FDE walks into have never run an LLM-backed system in production before, which means they often have no existing culture of tracking output quality, logging failure modes, or treating a probabilistic system's behavior as something that needs ongoing measurement rather than a one-time demo approval.

Setting up even a basic eval harness or logging pipeline in that kind of environment is as much a cultural contribution as a code contribution. You're not just shipping a feature — you're often shipping the first instance of a practice the customer's engineering org will hopefully keep using long after you're gone. That's a different kind of value than "I wrote working code," and it's worth recognizing explicitly, because it's frequently the part of the engagement that has the longest half-life.

## Keep this honest

I want to flag the same caveat that's run through this series from the start: the specific patterns above are illustrative, reasoned from general embedded-engineering and enterprise-consulting practice applied to this job function — not verified FDE-specific case studies with names attached. If you're weighing whether this kind of work suits you, use this as a reasonable model of the constraints you'd be operating under, and go confirm it against people actually doing the job rather than treating it as a settled account of how it always goes. The shape of the constraints is sound reasoning; the specifics of any particular engagement will vary.
