---
layout: post
title: "Your Agent Gets the Union. It Should Get the Intersection."
date: 2026-11-25 06:17:00 -0500
categories: [Writing]
tags: [AI Agents, Security, IAM]
description: "A shared agent account holds the union of every task's permissions. Compute effective permission as the intersection of agent, sponsor, and session scope instead, checked per tool call, with a runnable Python gate."
---

# Your Agent Gets the Union. It Should Get the Intersection.

*Most agents run under a shared account that holds every permission any task might need. Compute what a call may do as the overlap of three smaller sets instead: what the agent may do, what its human sponsor may do, and what this one session was opened for. Anything outside the overlap is denied, and a call you cannot evaluate is denied too.*

## One Account Holds Every Task You Ever Ran

Tell me about the service account your agent runs under. Not the one you designed on a whiteboard. The one in production, after six months of tickets, each one adding a permission because a run failed without it and nobody had time to scope it down.

That account is not a mistake anyone made in one place. It is the sum of every reasonable exception. One task needed to read a database. Another needed to send mail. A third needed to delete a file, once, for a cleanup a human approved. The account kept all three, for every future run, including the runs where none of them belonged.

Now an agent reads a document somebody else wrote, decides the next step on its own, and reaches for a tool. What it can reach is not what this task needs. It is what every task before it needed, added together.

> A shared account does not give an agent the permissions for its task. It gives it the permissions for every task, on every run.

## A Draft in November Wrote the Rule Down

On November 17, 2026, an IETF Internet-Draft by K. Pandey of TEKsystems, titled Session-Scoped Authorization for AI Agents and catalogued as draft-pandey-agent-identity-00, stated the pattern plainly. In most deployments, the draft says, agents act under shared service accounts, with permissions broader than any single task requires, and without an audit trail that binds an action to the agent that took it and the human on whose behalf it acted.

The draft then gives the fix a precise form. Each agent is a first-class IAM principal with its own credentials. Each session is bound to an authenticated human sponsor. Authorization is evaluated at every tool call, with effective permissions computed as the intersection, never the union, of the agent principal's permissions, the sponsor's permissions, and the session scope.

Three more rules ride with that one. Actions that cannot be evaluated are denied. Defined classes of irreversible actions require sponsor approval. Every evaluated tool call produces a tamper-evident audit receipt.

The conversation around the draft is not happening in a vacuum. A dev.to weekly recap counting snapshots from November 9 to November 16, 2026 found that the three most argued-about posts were all security write-ups, led by a piece that ran 125 prompt injection attacks on an agent, drawing 94 comments on 13 reactions. A separate dev.to roundup the same week pulled ten incidents together under one heading: what the agent holds is still the problem. Read those together and the pattern is hard to miss. Readers are no longer arguing about whether a prompt can be tricked. They are arguing about what a tricked, or simply mistaken, agent is allowed to do next.

The gap this piece fills is the arithmetic. Intersection is one word in a draft. Teams nod at it and then keep the shared account, because nobody shows the small version: three sets, one check per call, and a denial that names which set was missing. That version fits in an afternoon, and it changes what a bad run can reach.

## Intersection Is a Smaller Word Than It Sounds

Here is the mechanism, stated plainly. A permission is effective for a call only if it appears in all three places at once.

First, the agent set: what this agent principal may do in any session. A summarising agent never gets billing, in any session, for any sponsor. Second, the sponsor set: what the human who opened this session may do themselves. An agent acting for a person who cannot write to a database does not gain that write by being software. Third, the session set: what this one task was opened for. A session opened to summarise a ticket does not include sending mail, even if both the agent and the sponsor could send mail in some other session.

Effective permission is the overlap of the three:

```
  agent set        { repo:read, repo:comment, db:read, db:write,
                     mail:send, files:read, files:delete, billing:read }
  sponsor set      { repo:read, repo:comment, db:read,
                     mail:send, files:read, files:delete }
  session scope    { repo:read, repo:comment, db:read, files:read }
                         |          |          |          |
  effective        { repo:read, repo:comment, db:read, files:read }
```

A few things are worth noting about this picture. First, adding a permission to one set does nothing on its own. Widening the session scope cannot grant a permission the sponsor lacks, and a generous sponsor cannot grant one the agent principal never had. That is the whole point of intersection over union: in a union, any one list can widen the result. In an intersection, every list has to agree. Second, the session set is the one you control per task, so it is the one that should be smallest, written at session start from the task itself, not copied from the last session. Third, approval is not a fourth set. A sponsor approving a call does not add a permission to any set, which is why an approval for a delete outside the session scope still fails in the demo below. Approval answers a different question: among the calls already inside the overlap, which irreversible ones need a human to say yes first.

I understand why teams reach for the union instead. Scoping per session sounds like paperwork, and paperwork loses to a deadline every time. But the shared account is also paperwork. It is just paperwork nobody wrote, accumulated one incident at a time, with no owner and no expiry.

## Check the Call, Not the Account Balance

So stop auditing what the account holds in total. Check each call against the overlap.

A tool call is a structured object: a tool name, the permission it needs, and whether a sponsor approved it. You can check a structured object with ordinary code, in a place the model cannot talk its way past. The full demo is intersection_gate.py next to this draft, standard library only. It defines the three sets above, a shared account holding the union of them plus two extra permissions other tasks once needed, and ten calls in the shape a summarising session actually produces: four in-scope calls, then a mail send, two deletes, a database write, a billing charge, and one call from a tool nobody registered.

```python
def intersection_decide(perm, approved):
    if perm is None:
        return "DENIED (cannot evaluate, fail closed)"
    effective = AGENT & SPONSOR & SESSION
    if perm not in effective:
        missing = [name for name, s in
                   (("agent", AGENT), ("sponsor", SPONSOR), ("session", SESSION))
                   if perm not in s]
        return f"DENIED (missing from: {', '.join(missing)})"
    if perm in IRREVERSIBLE and not approved:
        return "DENIED (irreversible, needs sponsor approval)"
    return "ALLOWED"
```

Running it prints this:

```
== Shared service account (union) ==
  union: 9/10 calls allowed, account holds 10 permissions

== Intersection gate (agent AND sponsor AND session, per call) ==
  repo.get_issue     repo:read       -> ALLOWED
  repo.add_comment   repo:comment    -> ALLOWED
  db.query           db:read         -> ALLOWED
  files.read         files:read      -> ALLOWED
  mail.send          mail:send       -> DENIED (missing from: session)
  files.delete       files:delete    -> DENIED (missing from: session)
  db.update          db:write        -> DENIED (missing from: sponsor, session)
  billing.charge     billing:charge  -> DENIED (missing from: agent, sponsor, session)
  files.delete       files:delete    -> DENIED (missing from: session)
  unknown.tool       None            -> DENIED (cannot evaluate, fail closed)

  gated: 4 allowed / 6 denied of 10
  effective permissions for this session: ['db:read', 'files:read', 'repo:comment', 'repo:read']
  legit: 4/4 in-scope calls allowed
```

Read the denials in order, because each one names a different failure the union hides. The mail send is allowed by both the agent and the sponsor, and it still fails, because this session was not opened to send mail. That is the case prompt instructions handle worst: a perfectly authorised action, at the wrong moment, for the wrong task. The database write fails on two sets at once, which tells you the fix is not a wider session. The billing charge fails on all three, and under the shared account it passed, because some other task once needed it. The second delete carries a sponsor approval and still fails: approval cannot widen scope, it can only release a call that scope already contains. The unknown tool fails closed, with no permission to check, which is the draft's rule for a call that cannot be evaluated.

Notice what the gate does not do. It does not read the prompt, score the document, or guess at intent. It answers a set question at the one moment the answer still matters: before the tool runs. Run it yourself with `python3 intersection_gate.py`, then swap the demo sets for one real agent, one real sponsor, and one real task from your own system.

## Where This Breaks

Say the limits plainly, because an intersection gate is a real control and it still has edges:

- The session scope has to come from somewhere, and if the model writes it, you have moved the problem, not solved it. Scope must be set by code, a template per task type, or a sponsor at session start. A scope the agent can widen is a union wearing a costume.
- Three sets are three things to maintain. Agent principals multiply, sponsor permissions change when people change roles, and stale sets deny legitimate work. Denials that block real work get routed around, usually by widening the session template until the gate means nothing again.
- Intersection limits permission, not damage inside a permission. A call to read a file the session genuinely needs can still return poisoned content that steers the next call, and every call in that chain can be inside the overlap. Scope is a boundary on authority, not a filter on content.
- Fail closed has a cost the draft itself names: a policy service outage becomes an agent outage. If your evaluation path is down and every call denies, you have traded a security property for an availability one, and you should decide that trade on purpose, per tool, before an incident decides it for you.
- Audit receipts only help if somebody reads them. A tamper-evident record of a denial nobody reviews is a diary, not a control. Route denials somewhere a person sees a count, at minimum.

## Build It If, Skip It If

Build it if your agent runs under a shared account, if more than one task type uses the same credential, or if you cannot answer, for last Tuesday, which human sponsored the session that made a given call. The minimal viable version fits in an afternoon: one agent principal per agent, a session scope written from a short template per task type, one intersection check in front of tool dispatch, and a log line for every decision that names the agent, the sponsor, the session, and the set that failed when the answer was no.

Skip it if your agent has exactly one task, one tool, and a credential that can do nothing else. You already have an intersection of one. Skip the full three-set version, for now, if no human sponsor exists in your flow at all, and say that part out loud in your design doc: an unattended agent with no sponsor is a policy choice, not a default, and it needs its own session scope and its own expiry to be defensible.

Start with one agent this week. Write its three sets down, as sets, in code. Run a day of real calls past the check in log-only mode and read the denials before you enforce a single one. Then enforce, starting with the irreversible calls. The numbers from your own traffic will tell you where your union was widest.

When you listed what your agent could do, did you list what its account holds, or what this one session needed, and how far apart were those two lists?

## Resources

1. [Session-Scoped Authorization for AI Agents, draft-pandey-agent-identity-00, IETF Internet-Draft, November 17, 2026](https://us.mirror.ionos.com/documents/internet-drafts/draft-pandey-agent-identity-00.txt)
2. [This week on dev.to: the top three arguers are all security write-ups, weekly recap, November 2026](https://dev.to/turinggate/this-week-on-devto-94-comments-on-13-reactions-and-the-top-three-arguers-are-all-security-3gl0)
3. [Ten Incidents, One Pattern: What The Agent Holds Is Still The Problem, dev.to, November 2026](https://dev.to/ndegwaduncan/ten-incidents-one-pattern-what-the-agent-holds-is-still-the-problem-341h)
