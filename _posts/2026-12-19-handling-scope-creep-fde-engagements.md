---
title: "Handling Scope Creep in FDE Engagements — Saying No Without Losing the Account"
date: 2026-12-19
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, ai-in-sdlc]
description: "An embedded engineer who's easy to work with and genuinely helpful is exactly the profile that attracts scope creep — every 'can you also just' request feels small individually and adds up to an engagement that never ends and never gets properly resourced."
mermaid: true
---

Yesterday's post was about pushing back on requests that conflict with sound technical judgment. This one is about a quieter, more insidious version of the same pressure — requests that aren't technically wrong at all, just additional. "Can you also just handle this edge case while you're in there." "Can you also hook this up to the other system, it's probably a quick add." Each one, taken alone, sounds reasonable, and that's exactly the problem. None of them individually looks like scope creep. The pattern only becomes visible once you add them up weeks later and realize the engagement that was supposed to wrap by now hasn't, and nobody formally agreed to that.

```mermaid
flowchart TD
    A[Original agreed scope] --> B["Small individual asks<br/>(each seems reasonable alone)"]
    B --> C[Cumulative scope expansion<br/>without proportional resourcing]
    C --> D{Decision point}
    D -->|Default failure mode| E[Silent absorption →<br/>overcommitment, quality drops]
    D -->|Deliberate choice| F[Formalize as new scope:<br/>proper discovery + resourcing]
    D -->|Deliberate choice| G[Decline:<br/>genuinely separate ask]
```

## Why this role attracts scope creep structurally

A standard vendor relationship usually has a contract with defined boundaries, and expanding the work means a formal change order that both sides have to sign off on — friction that, inconveniently for the vendor but usefully for scope discipline, slows casual expansion down. FDE work doesn't have that same friction built in, because the role is deliberately embedded and relationship-based rather than arm's-length. That's the whole point of the role — being close enough to the customer's actual problem to solve it well — but it comes with a structural side effect: there's no contractual wall stopping a customer from treating an embedded, helpful engineer as a general-purpose resource rather than someone delivering a specifically scoped thing. An FDE who's good at the relationship side of the job is, almost by definition, the exact profile that attracts this. Being easy to work with and genuinely responsive is a feature of doing the job well, and it's also precisely what makes "can you also just" feel like a safe thing to ask.

## Why this compounds faster for AI systems specifically

Here's the part that's easy to underestimate if you're thinking about scope creep the way you would for a traditional software project: a small-sounding addition to an AI system is often not small underneath. "Can you also handle this other document format" or "can you also integrate this other source system" usually means expanding the eval surface — new cases the system now has to be tested against — and the data access footprint, and the failure modes that now need handling, none of which show up as separate line items to a non-technical stakeholder making the request. A traditional feature add might genuinely be an afternoon of work. The equivalent-sounding request on an agentic system can quietly require re-running evaluation, revisiting data access scope, and handling new edge cases the original design never accounted for. The request sounds the same size in both cases. It isn't.

## Make the original scope visible, not just agreed

A practical technique worth adopting as a default habit rather than something you reach for only once things feel out of control: keep a visible, shared record of what was actually agreed to — even something as simple as a short written document both sides can refer back to. The value isn't bureaucratic box-checking. It's that expansion requests become visibly additions to something concrete, rather than getting silently folded into an undefined, ever-growing "the project." A customer asking for something new against a backdrop of "here's what we agreed to originally" is having a different, more productive conversation than one asking against a backdrop of nothing written down at all.

## Translate the ask into its actual cost before agreeing

The second habit: translate each scope-creep request into its real cost in time and risk terms before responding, rather than agreeing based on how small it sounded when spoken out loud in a meeting. "Sure, that should be quick" said reflexively in the moment is how scope creep compounds unnoticed. "That adds roughly this much eval and data-access work, here's what it does to the timeline" said explicitly gives the customer the information they need to decide whether the add is actually worth it to them — and it's often the customer themselves who decides it isn't, once the real cost is visible, rather than the FDE having to be the one to say no.

## Not all scope creep deserves the same response

Worth distinguishing two categories that get lumped together under "scope creep" but deserve different handling. Some of it is worth accommodating, because it reveals the original scoping was simply wrong — the customer's real underlying need turns out to be slightly different from what was captured in initial discovery, and the "creep" is actually a correction. Other scope creep is a genuinely new, separate ask dressed up as a small addition to the existing one, and it deserves its own proper discovery and resourcing rather than being absorbed informally into whatever's already in flight. Telling these apart is a judgment call, but the question worth asking each time is simple: does this reveal we scoped the original problem wrong, or is this actually a different problem?

## The relationship risk runs both ways

It's tempting to frame this as "accommodate everything to protect the relationship" versus "push back and risk it," but that framing is incomplete. An FDE who says no clumsily can genuinely damage trust. But an FDE who never says no ends up over-committed, delivering lower quality across a scope that's quietly doubled, and missing expectations that were never going to be met once the work expanded without the resourcing to match. That damages the relationship too — just later, less visibly, and in a way that's harder to trace back to its actual cause. Unmanaged scope creep isn't the safe default it feels like in the moment. It's just a slower way to arrive at the same bad outcome.
