---
layout: post
title: "An AI Agent Gets an Identity Before It Gets an Owner"
date: 2026-11-22
description: "AI agents reach production with an identity before they get a named owner. The governance questions are the ones you should already be asking about service accounts."
tags: [AI, Identity Strategy, Risk Management, Governance]
topic: "Identity & Access"
preview: true
preview_note: "1,688 words. Two C-suite rounds, seven seats each. Round one graded CFO 8, CIO 8, CISO 9, CEO 8.5, architect 9, editor 8.5, auditor 8.5, and every round-one finding is closed in this text. Changes from round two: the header contradiction on scope fixed, the OWASP agent definition broadened to exclude branching automation, the consent-grant seam closed by classifying a consent as an entitlement grant, US spelling, the two unsourced absolutes softened, the description hedged, and the 44-word sentence split. Declined: moving the agent definition to first use (costs opening weight for a term scoped to the report), and singularising the estates phrase (the five thousand floor is genuinely across estates). Ready for your approval."
noindex: true
permalink: /preview/AIGovernance/
---

An AI agent deployed to production receives an identity. What it rarely receives is a named owner. That ordering is the whole problem, and it is one thing about AI that can be fixed without waiting for the vendors.

At a multi-acquisition insurance brokerage I inventoried 1,697 service accounts in a single estate. About 200 were no longer used by anything, so they came out. Another 100 carried advanced permissions, so each was audited individually. The remaining 1,397 were risk-ranked and deferred behind work that could hurt the business. That is 12 percent removed, 6 percent individually audited and 82 percent deliberately deferred: a prioritization, not a sweep.

The service accounts had been out of scope for the privileged access platform and excluded from the quarterly access review, so the platform could tell you what it had vaulted and not what it had missed. Nobody had ever asked it to look. The AI agent problem is that problem on a faster clock.

## The authorities have already named the failure, and it is an identity failure

The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) lists **Excessive Agency** as LLM06. An LLM-based system is granted the ability to call functions or interface with other systems to undertake actions in response to a prompt, and the risk is that it is granted more than it needs. OWASP names the root cause as *"excessive functionality; excessive permissions; excessive autonomy."*

None of those three is about the model. They are the questions an identity practitioner asks about a service account, and OWASP arrived at them from the security side of the AI problem rather than the identity side. The first two map cleanly onto identity work and the third does not, because autonomy is not ownership. An agent can carry a named owner and still act unsupervised. An agent can require approval on every call and still have nobody accountable for it. They are different properties, and OWASP's remedy for autonomy is a control rather than a register.

In the estates I have worked in, non-human identities run above five thousand, a floor rather than a total. Non-human identity is the umbrella term, and it covers the service accounts already sitting in your estate as well as the agents arriving now. [Palo Alto Networks' 2026 Identity Security Landscape](https://www.paloaltonetworks.com/idira/idira-identity-security-landscape), a vendor survey of more than 2,900 cybersecurity decision-makers, puts machine identities ahead of human identities by 109 to 1. The [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-whitepaper-nonhuman-identity-agentic-ai-governance-v1-cs/) published a paper in May 2026 whose title states the position this brief takes: *The Non-Human Identity Governance Vacuum*, subtitled *AI Agents and the Fastest-Growing Unmanaged Attack Surface*.

## An agent is worse than a service account, and the difference is not only scope

A service account sits idle until something calls it. Its behavior is a function of its caller. For integrations you built, the caller is code you wrote and can read. For packaged and vendor applications it usually is not.

An agent decides. It selects a tool, composes a call and takes a next step without a human in the loop. The permission set may start out identical to the service account beside it. What changed is that the permission set is now exercised by something that chooses when and how.

Autonomy is the variable that moved fastest, but it did not move alone. Agent permission sets widen as tools are added, so an agent often reaches more downstream systems than the service account beside it. What makes it worse is that the grant is rarely revisited after proof of concept, when the intent was to see whether the thing worked at all. The service account estate showed me the same pattern: grants outlived the intent behind them. The difference that matters to whoever carries the risk is this. An over-permissioned service account is exploited by somebody who has to find it first. An over-permissioned agent can be manipulated into exploiting itself.

An agent reads untrusted input, so business-normal content becomes an instruction the agent may act on: an email, a ticket, a page, a tool result. The agent stays the principal and keeps its credentials. What an attacker borrows is the agent's own authority, by steering it. That is a confused deputy rather than a caller substitution, and it means the attack channel is your ordinary operating traffic, which never has to leak. There is no general mitigation for it yet, which is worth knowing before granting write access to something that reads mail.

## Four questions, three of which OWASP already asks

For every AI agent, four questions. The first three are OWASP's causes. The fourth decides whether the other three get answered at all.

**What does it do?** Not what the vendor describes. The specific business function and the specific actions. If you cannot answer this you cannot scope its permissions. This is excessive functionality.

**Is it scoped to that?** Are the permissions bounded to those actions and nothing else? Grants are usually made at deployment, the task changes, and the grant does not. This is excessive permissions.

**How much can it do without a human saying yes?** This is OWASP's excessive autonomy, and it is the question identity practitioners most often skip. It is answered with approval gates, action limits and short-lived credentials rather than with an inventory. If an agent can wire money, delete a tenant or send externally without a confirmation step, autonomy is your exposure regardless of ownership.

**Who owns it?** Who owns the identity, and who owns the risk of the data behind it? This is not OWASP's question. Answer this one and the other three get maintained. Answer it with the team that deployed the agent, or with nobody, and you have a shared assumption doing the work of an owner.

## What I am asking you to decide

The test takes one meeting. Name the owner of every agent currently running. If the list cannot be produced, the exposure is not hypothetical and the number is not zero.

**Direct that no workload identity is issued to an AI agent without two attributes: a named human owner and a stated function.** Enforce it where the identity is minted, at the identity provider or the entitlement grant, not in change control. A manual review step inside an automated release is a step teams route around, and a SaaS feature can be switched on through a consent grant without a change ticket ever being raised. By the time a change request exists, the identity has already been issued. Keep change control as the secondary net for anything that provisions through a pipeline.

Read a consent grant as the entitlement grant it is: a consent that creates an application in your tenant takes the same two attributes before it is approved. Capability a vendor switches on inside its own service mints nothing you hold, and sits outside this one.

Scope is not a one-time assertion. Enforce it at runtime as well, with tool allowlists, short-lived credentials and an approval step on anything irreversible or external.

**What this does not buy.** A register is not a control. Two agents with named owners can be equally over-permissioned, and an owned agent can still be manipulated into exploiting itself. Ownership stops the orphan population and makes the absence of a decision visible. It does not supply the decision and it does not make a permission set correct. If the only thing that changes is a name beside every agent, the estate has bought accountability without reducing exposure.

For the estate already running, use the method I used on the service accounts rather than an open-ended sweep. Risk-rank every agent before the next risk review. Schedule the tail behind work that can hurt the business. Then make the remainder a decision rather than an omission. An agent that stays unowned becomes a risk accepted in writing by the accountable executive for the business unit it serves, and the accepted list goes to the risk committee with the quarterly pack.

Three accountabilities sit above the deploying team. The accountable executive has to come from the business unit the agent serves. The numbers have to reach the risk committee through whoever sets its agenda. The identity function needs standing authority to block an agent at issuance until it has both attributes. All three sit above the team that deploys the agent, because that team can see its own agent working and cannot see the estate around it.

Report quarterly on five numbers, in the pack the risk committee already receives rather than a sixth one. Define "agent" in the counting rule before the first number is published: software that, at runtime and from a set of tools, chooses an external action on input it did not fully author. Every figure below inherits that definition.

**Agents with a named owner.** As a percentage. It measures registration rather than ownership, so treat a high figure as progress and not as assurance.

**Agents with permissions scoped to a stated function and enforced at runtime.** As a percentage.

**Agents reviewed and either constrained or retired.** The count. This is the only figure here that is an outcome rather than a coverage number, and it is the one I would read first.

**Agents that can take an irreversible or external action without a human approval step.** The count. Autonomy is at its maximum in this population whatever the ownership answer, and a named owner does not reduce it. If a dashboard reports zero exposure because every agent has an owner, this is the number that contradicts it.

**Agents holding credentials outside the privileged access platform.** The count. It is the finding the estate inventory opened with, and it is the only number that moves whoever owns privileged access.

The governance thinking for non-human identity already exists. [NIST's AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) supplies the risk-management vocabulary, and the privileged access functions you already run supply the control mechanics. Neither addresses agent authorization end to end yet. What AI changed is the population size and the speed. It did not change the question: who owns this, and how much can it do without a yes.
