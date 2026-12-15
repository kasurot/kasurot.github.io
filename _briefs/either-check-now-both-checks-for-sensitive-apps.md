---
layout: post
title: "Either Check Now. Both Checks for Sensitive Apps by Dated Wave or Written Exception."
date: 2026-12-15
description: "One estate moved from push approval for everyone to a transition rule: a managed, compliant device or a phishing-resistant passkey. Sensitive applications move to both checks as the end state, and what a stolen session can reach needs tiering of its own. The transition is much better than the starting point. It is not the destination."
tags: [Zero Trust, Identity Governance, Security Architecture]
topic: "Security Architecture"
approved: true
---

In one workforce estate, the starting point was push approval for everyone. The transition rule replaced it: every sign-in presents either a compliant device, meaning a managed device the company trusts, or a phishing-resistant passkey proving the user is who they say they are. Some applications require both, and both is the end goal for the rest. The compliant-device leg still requires an authenticator. The choice in the transition is device check plus authenticator, or passkey without a device check.

The question is which applications in your estate are in the second list, and who decided.

That OR gate was a transition, not a destination and not a mistake. It bought phishing resistance without blocking a workforce that could not all enroll devices or passkeys on day one. The end state is both verifications before the session on the applications that can hurt you. Calling the transition finished zero trust would be the error. Calling it a dated first step on a mapped route to zero trust is honest. The goal is the destination. 

## The transition already beats the starting point

The residual problem in one sentence: during the transition, sensitive applications still accept either check alone, so assurance rests on a managed device whose compromise the security stack must catch in time, or a device-bound passkey, enrolled only from a compliant device, presented later with no recheck of that device's current health. Both residuals are far smaller than universal push approval. Neither is both checks. That residual risk is why the transition needs an end state and dates, not why it should never have run.

Conditional access programs assemble a compliant-device policy and a phishing-resistant-authenticator policy as separate controls, then report both as deployed. Coverage reporting counts the policies. It does not count the applications where only one of the two applies, which is the list that determines what an attacker actually needs.

NIST's zero trust architecture standard sets the form. Authentication and authorization, for both the subject and the device, are discrete functions performed before a session to an enterprise resource is established (NIST SP 800-207). Discrete means checked separately, each on its own evidence, and both evaluations happen before the session is granted: a session exists only when both the subject and the device pass. That is an AND gate as the end state, in NIST's model. Either-check as a transition from push approval, with both-required as the dated end state, is this brief's sequencing judgment for estates starting behind. It is defensible sequencing only because the end state it sequences toward is NIST's, not either-check itself.

## Subject authentication plus a device check happen before the session

The identity leg has a standard of its own. NIST SP 800-63B requires verifier impersonation resistance: sign-in methods a fake site cannot copy and reuse (NIST SP 800-63B, section on phishing mitigations). A passkey tied to the real sign-in site meets that bar, because it cannot be harvested by a fake sign-in page. A push approval does not: the attacker opens a real session and tricks the user into approving the attacker's sign-in. A passkey proves the user. It does not prove the device.

The both-required list is the architecture decision. Everything else is enrollment.

Classify applications by what compromise buys an attacker, not by how many users they have. The applications that reach client records, payment data or admin consoles take both verifications, and each class carries a named exposure owner before enforcement begins. Before wave one, each class exposure owner counts: sensitive applications; people and devices not enrolled; standing admin accounts; applications that cannot check device health. Release waves on those counts, expected support load and a rehearsed fallback, not plan dates alone. General productivity applications can honestly run on either during the transition. The either-check class is a transition state with an end condition, not a permanent tier: an application leaves it when its users can enroll and its exposure owner confirms both checks, and no application moves down a class without a recorded decision. The failure mode is not the OR gate itself.

## Containment is the second property

Verification answers who may start a session. It says nothing about what a compromised session can reach. The second property of zero trust is containment, and it is testable independently of the first.

One operated instance: an acquired subsidiary ran on a single shared administrator account landscape-wide, with no multifactor authentication anywhere in its cloud tenant. The remediation split administration into standard, workstation administrator, server administrator and domain controller administrator accounts, and enabled multifactor authentication. Direct credential reuse became tiered: where tier logon rules are enforced, a compromised workstation administrator credential no longer reaches the domain controllers, because the workstation tier carries no domain controller rights to reuse.

The same property applied at privilege scale. In a first phase, part of the privileged population lost permanent admin rights. Those administrators now get temporary, approved admin rights instead, so fewer permanent admin accounts sit around for an attacker to steal. Tier logon rules and separate accounts limit reuse across tiers. Temporary admin rights mainly remove standing privilege worth stealing. A live hijacked session remains bounded only by the rights and tier boundaries it actually holds.
 
## Roll out each requirement with its undo stated

 State the undo per layer. For the both-required policy: which applications can fall back to either-check during incident response, who can invoke the fallback, and when it expires. For device compliance enforcement: the grace path for devices that cannot enroll, and the date enforcement tightens. For admin tiering: how a tier account is restored when the split breaks a process the old shared account was silently carrying.

Give the transition itself an end date at approval. Keep each change reversible for a set period. Name the owner. Set the expiry date. Then roll it out in waves. A rollback rehearsed on a pilot population is what lets the first production wave happen at all. Run the sequence in order: enroll devices, pilot the requirement, rehearse the fallback, then production waves gated on enrolled-device coverage for each application's users, tightening only after a wave holds. Before the pilot, set per application: enrollment threshold, eligible-user denominator, named exceptions, hold period. No wave advances until all four are met. Record those four values, expected support load and wave date on one signed sheet per application class before the pilot. State per wave the rollback-decision time, a restore test inside the hold period, and the named invoker. 

Each step earns its place twice: a business benefit its owner can name, such as fewer sign-ins a fake site can harvest or fewer standing accounts to steal, and proof of no interruption, such as enrollment coverage and a rehearsed fallback. A step that cannot pass both tests does not ship yet. List applications that cannot evaluate device signals separately, each with an interim control, a named exposure owner and a review date. Sensitive applications in that list stay isolated until they can check device health: no direct access, reached only with a passkey through a managed, segmented path. Treat incident fallback, break-glass and time-boxed support elevation as one exception class: named invoker, maximum duration, automatic expiry, logged and reviewed, rehearsed on the same cadence as rollback. Reversibility sets the pace of the rollout.

## What this does not fix

Scope, stated plainly. This brief maps the first steps toward zero trust, not arrival at it: subject and device verification before the session, under the model NIST SP 800-207 describes, with containment behind it. Later steps on the same map carry the same undo, benefit and no-interruption tests.

The both-required end state also has a real cost, and requiring it on day one would have blocked the very users the transition was designed to carry. Users on unmanaged devices, legacy applications that cannot evaluate device signals, and exception paths for executives and support engineers all press against the requirement. Each exception is a deliberate decision or it is a leak.

Compare compromise and support-ticket rates for applications behind both checks against applications behind one check, at similar data sensitivity. If the rates match, drop the both-checks rule. Measure it that way rather than by enrollment counts.

## The ask

Resolved, jointly owned by the CIO and CISO: (1) map the route to zero trust in owned, dated steps; (2) end push-only approval first and run the either-check transition with named owners and expiry dates; (3) move sensitive applications to both checks on dated waves unless excepted in writing. Approve the counts and pilot now, per the sensitive-application register with wave dates and exposure owners; wave funding releases on gate evidence. Both checks for the applications that can hurt you, tiered admins, and every exception expires.

Report monthly to the risk forum: progress from push-only to either-check to both checks by application class, the share of sensitive applications requiring both checks; standing admin accounts left; sign-in exceptions past expiry; devices and applications that cannot enroll or check device health; and support tickets and support hours per wave. The exceptions-past-expiry count is the self-test. An exception register in which nothing ever expires is a register nobody is governing, and it is the OR gate returning through the side door.
