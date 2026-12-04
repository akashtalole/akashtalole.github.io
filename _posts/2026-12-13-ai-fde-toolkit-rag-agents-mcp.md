---
title: "The AI FDE's Toolkit — RAG, Agents, and MCP in Customer Environments"
date: 2026-12-13
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, coding-agents]
description: "The specific technical surface area an AI-focused FDE actually works with — RAG over the customer's internal knowledge, agents wired into their existing workflows, and MCP servers bridging to systems the FDE doesn't control — and why each is harder in a customer's environment than in a greenfield project."
mermaid: true
---

The first four posts in this wave covered the shape of the job — the week, the discovery process, the production-code constraints, the prototyping pressure. This one zooms in on the actual technical surface area: the three building blocks that show up again and again in AI-focused FDE engagements, and why each one is meaningfully harder in a customer's real environment than it would be in a clean greenfield build.

This blog has covered RAG, agent architecture, and MCP at the technical implementation level extensively elsewhere, so I'm not going to re-explain how any of them work from scratch here. The point of this post is narrower: what changes about each one specifically because you're building it inside someone else's messy, pre-existing environment instead of starting from a blank slate.

```mermaid
flowchart TB
    subgraph Toolkit["AI FDE toolkit"]
        RAG["RAG\nover customer's internal knowledge"]
        AGT["Agents\nwired into legacy workflows"]
        MCP["MCP\nbridging to customer-owned tools"]
    end
    Messy["Customer environment messiness:\npermission-fragmented data,\nlegacy APIs, tools the FDE doesn't own"]
    Messy --> RAG
    Messy --> AGT
    Messy --> MCP
```

## RAG over knowledge that's messy and permission-fragmented

A greenfield RAG build usually starts with a reasonably clean document set, control over the chunking and indexing pipeline, and no pre-existing access-control mess to inherit. An FDE building RAG inside a customer's environment almost never gets that starting point. The customer's internal knowledge — wikis, ticket histories, Confluence spaces, shared drives accumulated over a decade — is scattered across systems with inconsistent structure, duplicate and contradictory versions of the same document, and permission boundaries that were set up for human access control, not for what a retrieval system needs to respect.

That last part is the one that bites hardest. If a document is only supposed to be visible to a specific team, a RAG system that ignores that boundary and retrieves it for anyone asking the right question isn't a quality bug — it's a security incident. This blog's data engineering and governance content from earlier has gone deep on data governance practice generally; the point worth making here is narrower: in FDE work specifically, that governance work usually has to happen before any retrieval-quality work can even meaningfully start, because there's no point tuning chunk size and reranking on a corpus you haven't yet confirmed you're allowed to serve the way you're serving it. Skipping straight to retrieval quality on an ungoverned corpus is building on a foundation you'll have to tear up later.

## Agents wired into someone else's legacy workflow

A clean agent demo environment lets you define the tools, the APIs, and the happy path however you like. An agent built for a real customer workflow has to operate against whatever API surface the customer's existing systems actually expose — which is often not the API surface you'd design if you were starting fresh. This connects directly to the unfamiliar-infrastructure point from the production-code post earlier in this wave: the FDE is frequently building against someone else's legacy integration points, with all the undocumented quirks and brittle edge cases that implies, rather than a clean, purpose-built tool interface.

That changes what "building the agent" actually means in practice. A meaningful share of the work isn't prompt engineering or agent orchestration logic at all — it's wrapping a legacy API's inconsistent error handling, working around rate limits nobody documented, and handling the fact that the same endpoint behaves slightly differently depending on which internal system last touched the record. The agent's reasoning loop is often the easy part. The tool layer underneath it, built against infrastructure you don't control and can't redesign, is where the real time goes.

## MCP as the standardized bridge

Model Context Protocol has become relevant to this job specifically because it addresses a problem that used to cost real custom-integration time on every single engagement: connecting an AI system to an arbitrary enterprise tool the FDE doesn't own and can't modify. Before a standardized protocol for this existed, every customer's ticketing system, internal database, or internal API meant writing bespoke integration code from scratch, specific to that one customer, that had to be re-derived on the next engagement even when the underlying pattern — "let an agent read and act on this kind of system" — was fundamentally the same.

MCP servers let an FDE build or reuse a standard interface to a class of tool rather than hand-rolling the connection every time. That matters enormously for the kind of time pressure covered in the previous post in this wave: standardizing the "connect AI to an arbitrary enterprise system" problem is exactly the kind of leverage that turns a multi-week bespoke integration into something closer to a configuration task. It doesn't eliminate the need to understand the customer's specific system — the quirks described in the agents section above don't go away just because the bridging mechanism is standardized — but it removes a meaningful amount of repeated, low-value integration-code authoring from every new engagement.

## The actual differentiated skill

Put these three together and a slightly uncomfortable conclusion falls out: an AI FDE's real differentiated skill isn't really "knows how to build RAG" or "knows how to build an agent" in the abstract anymore. Those capabilities have become fairly productized and templatable — there are well-understood patterns, reference architectures, and increasingly mature tooling for all three of the building blocks above. Greenfield technical competence in RAG, agents, or MCP is table stakes, not a differentiator, for anyone coming into this role with a reasonable AI engineering background.

The actual differentiated skill is knowing how to adapt those templated building blocks to a specific customer's messy, permission-fragmented, legacy-encumbered real environment, fast, without either ignoring the mess (and shipping something that breaks on contact with reality) or getting stuck trying to fully clean up the mess before building anything (and missing the engagement's timeline entirely). That's a different and genuinely harder skill than pure greenfield technical competence, and it's the one worth actually practicing if you're building toward this role — not by building another clean RAG demo from scratch, but by deliberately practicing on a messy, real, permission-constrained dataset and seeing what actually breaks.
