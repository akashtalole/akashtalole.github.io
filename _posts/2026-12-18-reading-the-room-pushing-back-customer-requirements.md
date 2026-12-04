---
title: "Reading the Room — When to Push Back on a Customer's Technical Requirements"
date: 2026-12-18
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, ai-in-sdlc]
description: "A customer asking for a fully autonomous agent with no human approval gate isn't usually asking for something technically impossible — they're asking for something the FDE should push back on, and knowing when and how to do that without damaging the relationship is its own skill."
mermaid: true
---

There's a specific tension sitting at the center of this role that the last post only touched on indirectly: FDE work is customer-facing and relationship-dependent in a way that creates real, constant pressure to just build what's being asked for. Pushing back risks the relationship you've spent weeks building. Not pushing back risks shipping something you already know is a bad idea. Most of the requests an FDE gets aren't technically impossible to build — a fully autonomous agent with no human checkpoint on a consequential action is entirely buildable. The question isn't whether it can be built. It's whether it should be, and whose job it is to say so out loud.

```mermaid
flowchart TD
    A[Customer requests<br/>a specific capability] --> B{Conflicts with<br/>sound technical judgment?}
    B -->|No| C[Build it]
    B -->|Yes| D[Lead with the customer's<br/>own stated goal]
    D --> E[Offer a concrete alternative,<br/>not just an objection]
    E --> F{Customer response}
    F -->|Accepts alternative| G[Build the alternative]
    F -->|Insists| H[Escalate internally,<br/>or build with documented risk]
```

## The judgment already exists — the question is who applies it

This blog has covered the underlying technical judgment calls extensively elsewhere: why human-in-the-loop approval gates matter for consequential agent actions, why full autonomy before reliability is actually established is a risk rather than a feature, honest quality-versus-speed tradeoffs in shipping agentic systems. None of that is new ground, and this post isn't repeating it. What's specific to FDE work is that this judgment, which an engineer might apply unilaterally inside their own company, now has to be applied inside a live customer relationship where the customer is the one asking for the thing you think is a mistake, and where silently complying is always the path of least resistance in the moment.

## Lead with their goal, not your principle

The framing that tends to actually land, reasoned from how any technical pushback generally succeeds or fails in a relationship-dependent context: starting from a general technical principle — "autonomous agents without approval gates are risky" — sounds like a lecture, and lectures put people on the defensive regardless of how correct they are. Starting from the customer's own stated goal reframes the same pushback as being on their side rather than against their request. "You told us reliability matters more to you than speed of rollout — here's specifically why full autonomy on this action works against that goal, not because it's technically impossible, but because of what it does to your error rate at the volume you're planning to run this at." Same underlying technical concern, delivered as an extension of what they already said they wanted rather than an objection to what they asked for.

## An objection without an alternative is just friction

Pushback that stops at "I don't think you should do that" puts the entire burden of figuring out what to do instead back on the customer, and that's where a lot of good-faith pushback actually fails — not because the reasoning was wrong, but because it left the customer with less than they came in with. The version that actually works pairs the pushback with a concrete, specific alternative: a human-approval-gated version of the same workflow that gets them most of the value with meaningfully less downside risk. That's a trade the customer can evaluate and say yes to in the room, rather than an abstract risk they have to go think about and come back to later — which, in practice, often means the conversation just stalls instead of resolving.

## The customer sometimes knows more than you do

Worth being honest about this rather than skipping past it: pushback should be a genuine two-way technical conversation, not an assumption that the FDE's judgment automatically outranks the customer's. A customer sometimes has real context about their own risk tolerance, regulatory environment, or operational realities that the FDE doesn't have visibility into. Maybe the action in question genuinely is lower-stakes than it looks from outside, or there's an existing compensating control the FDE doesn't know about yet. Treating pushback as a one-directional correction rather than a conversation closes off exactly the information that might change the recommendation. The goal is a real exchange, not a performance of technical authority.

## Pushback requires earned credibility, not day-one confidence

A practical point that's easy to miss when thinking about this in the abstract: the ability to push back effectively isn't available from day one of an engagement. It's built, over the course of the relationship, by first delivering competently on smaller asks — showing the customer that when this FDE says something, it's reliable. Pushback on day one, before any of that trust exists, reads as an engineer who hasn't earned the standing to challenge the request yet, regardless of how technically sound the pushback is. Sequencing matters here as much as the content of the argument.

## When the customer insists anyway

And sometimes, despite good-faith pushback delivered well, the customer insists. This is a genuinely hard call without a universal right answer, and it's worth naming that directly instead of pretending there's always a clean resolution. The options are roughly: escalate internally and let the account team weigh in on a decision that's now partly a relationship call rather than a purely technical one; build it anyway with the risk explicitly documented in writing, so there's a clear record that the tradeoff was surfaced and the decision was the customer's to make; or, in rare cases, decline. None of those is automatically correct — it depends on how serious the actual risk is, how much latitude the engagement has for friction right now, and what the FDE's own organization is willing to stand behind. What's not defensible is building it silently without ever having had the conversation at all.
