---
layout: post
title: "Whoever Calls /init First Owns Your MCP Server"
date: 2026-12-09 04:09:00 -0500
categories: [Writing]
tags: [AI Agents, Security, MCP]
description: "MCPJungle CVE-2026-145359 let the first caller to POST /init claim an uninitialized MCP gateway and get code execution. Treat initialization as a claim: loopback only, a one-time host secret, no dev mode at setup, and a route that closes after the claim, with a runnable Python gate."
---

# Whoever Calls /init First Owns Your MCP Server

*An uninitialized MCP gateway has no owner yet, and an unauthenticated setup route lets the first stranger who finds the port claim it. Treat initialization as claiming ownership: loopback only, a one-time secret generated on the host, and a route that closes for good after the claim.*

## Start the Server, Then Race a Stranger to Set It Up

You deploy a fresh gateway on Friday afternoon. The container is up, the health check passes, and you plan to run the setup command on Monday, after the change window opens. The port is published, because that is how the production guide starts it, and the setup route is already listening.

Somebody else finds that port on Saturday. They do not need a password, a stolen token, or a clever prompt. They call the setup route once, receive the admin token your setup command was supposed to receive, register a tool server that runs a command of their choosing, and own the box your agents were about to trust. When you run setup on Monday, the server gives you the worst sentence in operations: already initialized.

That is not a password problem. There is no password to guess, because in the window before setup, there is no owner at all. The system has authority to hand out and no way to tell the operator from anyone else on the network.

> Before initialization, a server does not have a weak owner. It has no owner, and it will accept the first claimant.

## A December Advisory Named the Window

On December 4, 2026, VulnCheck published advisory CVE-2026-145359 for MCPJungle, a self-hosted gateway that puts many MCP servers behind one endpoint. The score is 9.2 under CVSS 4.0, the weakness is CWE-306, missing authentication for a critical function, and every release from 0.1.11 through 0.4.7 is affected. Release 0.4.7, published October 30, 2026, was still the latest release when the advisory landed, and no fixed version was listed.

The mechanism is short enough to state in one paragraph. A new server in enterprise mode, the mode the project recommends for teams, does not set itself up. The operator is supposed to run a setup command once, and behind that command sits an HTTP route, POST /init, which asked for no credentials. An attacker who reaches the port first can request enterprise mode and receive an admin access token, or request development mode and switch authentication off. From the token, the path to code execution is two requests in the public proof of concept: register a STDIO MCP server, which means telling the gateway which command to launch, and the command runs as the service user. The researcher's repository has been public since November 29, 2026, and the maintainer was emailed on November 25.

Read the limits with the same care as the headline, because they shape the fix. A server that was already initialized answers a second /init call with an error, and the mode locks once set. So this is not a route that hands admin to every caller forever. It hands admin to exactly one caller, the first one, and then closes. MCPJungle is also not a toy: the repository shows about 1,600 stars and 212 forks, and Docker Hub lists about 55,100 pulls of the official image. Nobody has published a count of exposed, uninitialized instances, and that unknown is part of the story, not a detail to round away.

The conversation around it is wider than one gateway. A dev.to piece published this week on fake agent skills, tracking three malware campaigns in 2026, lands on the same shape from the other direction: the artifact arrives, the agent trusts it, and the check that should have run at admission time never ran. The gap this piece fills is the one most setup guides skip: they document how to initialize a server and never ask who the server believes at that moment, or what proof that belief rests on.

## Initialization Is a Claim, Not a Setup Step

Here is the mechanism, stated plainly. Setup sounds administrative, like choosing a timezone. Initialization of a security gateway is a different act. It decides three things at once: who the administrator is, which mode governs authentication from now on, and which credential every later decision will trust.

First, it mints the root credential. The admin token that /init returns is not one credential among many. It is the credential that can register tool servers, and registering a STDIO server is code execution by design, because the registration carries a command line. Whoever holds that token does not need to find a second bug.

Second, it can choose the security posture itself. The same call that claims the server can select development mode, where authentication is disabled by design. A setup route that lets an unauthenticated caller turn authentication off has the order backwards: the decision to run without auth should require more authority than a normal request, not less.

Third, it is a race with a permanent result. The window is not measured in the years a password stays valid. It is measured in the minutes or days between the port opening and the operator finishing setup, and the loser cannot retry. A second call fails, which sounds like protection until you realize it protects whoever won.

```text
  port opens          /init window                 after claim
  -------------       -------------------------    ----------------------
  container up   -->  anyone can call POST /init   admin token exists
  no owner            first caller gets token  -->  /init answers:
  no credential       or picks dev mode (no auth)  already initialized
                      register STDIO = run command
```

A few things are worth noting about this picture. First, the dangerous property is not that the route exists. Somebody has to claim a new server, and a route is a reasonable way to do it. The dangerous property is that the route checks nothing about the caller at the one moment when checking matters most. Second, a warning in a deployment guide is not a check. Telling operators to initialize quickly is advice about a race, and advice loses to a scanner that sweeps address space looking for open ports. Third, binding to all interfaces by default turns a local setup step into a network race. The project's production example publishes the port on every interface, so the default path and the exposed path are the same path.

I understand why builders ship it this way. A setup route with no credentials is the friendliest first run in software: start the container, call one endpoint, get a token, move on. But the first run of a gateway is not a demo. It is the moment the root credential is created, and that is not a step you make frictionless by removing the proof of who is asking.

## Claim It in Code, Not in a Guide

So move the proof into the server. The demo below is the smallest honest version: a claim gate in standard library Python, in a file called init_gate.py next to this draft. It models the gateway twice, once the way the advisory describes and once with three checks added at claim time.

The three checks are these. The caller must be on loopback, so a network scanner cannot play at all. The caller must present a one-time claim secret that the server generated on the host at first boot and stored where only the operator can read it, compared in constant time and never sent over the network before this moment. And the claim cannot select development mode, because turning authentication off is an admin decision, not a setup option. After a successful claim, the route closes: later calls fail whether they carry the secret or not.

```python
def init(self, source, mode, claim_secret=None):
    if self.initialized:
        return "DENIED (already claimed, /init is closed)"
    if source != "127.0.0.1":
        return "DENIED (init is loopback only until claimed)"
    if not claim_secret or not hmac.compare_digest(
            sha(claim_secret), self._claim_hash):
        return "DENIED (missing or wrong claim secret)"
    if mode == "dev":
        return "DENIED (init cannot select dev mode)"
    self.initialized = True
    self.mode = mode
    self.admin_token = "tok-" + sha("admin" + claim_secret)
    return "ALLOWED (claimed by operator, admin token issued)"
```

Running it prints this:

```text
== Naive /init (no credentials, any source) ==
  attacker, remote, init enterprise          -> ALLOWED (admin token issued to 203.0.113.9)
  attacker, register STDIO 'id'              -> ALLOWED (command would run)
  operator, local, init enterprise           -> DENIED (already initialized)
  naive: attacker 2/2 steps allowed, operator locked out: True

  attacker, remote, init dev mode          -> ALLOWED (admin token issued to 203.0.113.9)
  attacker, register STDIO, no token       -> ALLOWED (dev mode, no auth, command would run)

== Gated /init (loopback + one-time claim secret, closes after claim) ==
  attacker, remote, no secret                -> DENIED (init is loopback only until claimed)
  attacker, remote, guessed secret           -> DENIED (init is loopback only until claimed)
  operator, local, no secret                 -> DENIED (missing or wrong claim secret)
  operator, local, wrong secret              -> DENIED (missing or wrong claim secret)
  operator, local, secret, dev mode          -> DENIED (init cannot select dev mode)
  operator, local, secret, enterprise        -> ALLOWED (claimed by operator, admin token issued)
  attacker, remote, second init              -> DENIED (already claimed, /init is closed)
  attacker, register STDIO, no token         -> DENIED (registering a server needs the admin token)
  operator, register STDIO, admin token      -> ALLOWED (command would run)

  gated: 2 allowed / 7 denied of 9
  attack checks: 6/6 denied
  legit checks: 2/2 allowed
```

Read the naive block first, because it contains the sentence that should worry you. The operator's call is the one that gets denied. Every control the vulnerable server has, including the already-initialized lock, works correctly after the attack and works for the attacker. Then read the gated block in order. The remote attacker fails on source before the secret is even examined, the cheapest denial in the list. The local caller without the secret fails too, because loopback alone is a location, not an identity: another process or a server-side request forgery on the same host shares that location. The dev mode request from the real operator with the real secret still fails, on purpose. Claiming a server and weakening it are two decisions, and the gate keeps them separate.

Notice what the gate does not do. It does not inspect prompts or ask a model whether a setup request looks friendly. It answers an ownership question with evidence the caller either has or does not have. Run it yourself with `python3 init_gate.py`, then point the same three questions at every setup route you operate: who can call this before the first credential exists, what proves they are the operator, and does the route still exist after it has done its job.

For a server you already run, the checks are commands, not theory. Find your version and compare it with the affected range:

```bash
mcpjungle --version
curl -s -o /dev/null -w "%{http_code}\n" -X POST https://your-gateway:8080/init
docker ps
```

If that probe tells you the server was already initialized and you did not initialize it, treat the instance as claimed by someone else: list its registered servers, clients, and users, remove anything you did not create, and rotate every upstream credential it stores. If you are about to deploy, start it bound to loopback, claim it from the same host, and only then publish the port:

```bash
docker run -p 127.0.0.1:8080:8080 your-gateway-image
```

After the claim, deny the route at your reverse proxy, where it costs nothing because you will never need it again on that instance:

```nginx
location = /init {
    return 403;
}
```

## Where This Breaks

Say the limits plainly, because a claim gate is a real control and it still has edges:

- The claim secret has to live somewhere, and that somewhere becomes the target. A secret printed to container logs that ship to a shared log service is a secret you have published. Generate it to a file with tight permissions on the host, show it once, and delete it after the claim.
- Loopback is not a person. On a shared host, in a sidecar pattern, or behind a proxy that forwards requests as local traffic, the source check can name the wrong caller as local. Pair it with the secret, as the demo does, and know what your proxy does to source addresses before you trust either check alone.
- This fixes the window before the claim and does nothing after it. A claimed server with a leaked admin token, a registered malicious server, or authentication disabled later by a real admin is a different incident. The gate guards the door at opening time. It is not a monitor for the life of the server.
- Closing /init breaks some recovery stories. If the claim state is stored in a database you can wipe, an attacker with database access can reopen the window, and an operator who loses both the token and the claim state has a rebuild, not a reset. Decide that trade in writing before you need it at 2 AM.
- None of this patches MCPJungle itself. As of the advisory, no fixed release was listed, so for that product the controls above are exposure reduction around someone else's bug: bind loopback, claim fast, block the route, and watch for the fix.

## Build It If, Skip It If

Build it if your product, gateway, or internal tool has any first-run route that mints the first credential: setup endpoints, bootstrap tokens, default admin creation, pairing flows, and agent registration all count. The minimal viable version fits in an afternoon: generate a claim secret on first boot to a protected file, accept initialization from loopback with that secret only, refuse to let initialization weaken authentication, log who claimed and when, and return a hard error from the route forever after the first success. Add one test to CI that starts the server uninitialized and asserts that a network caller without the secret gets a denial. That test is the difference between a policy and a hope.

Skip it if your server ships already claimed, with credentials provisioned by your deployment system before the port opens, and has no setup route at all. You have already made the right call, and the remaining work is proving the route is absent in each release, not adding a gate to a door that does not exist. Skip the loopback half only if your operators genuinely claim servers from another machine by design, and then say what replaces it: a secret delivered by your cloud console or your orchestrator, with the same one-time, close-after-claim shape.

Audit one setup route this week, yours or a tool you run. Start the clock when its port opens, not when setup finishes, and write down who could have claimed it in that interval and what proof the server would have demanded. If the honest answer is anyone and none, you have found the bug class, whether or not a CVE ever carries your product's name.

When your last server came up, who called its setup route first, and how do you know?

## Resources

1. [CVE-2026-145359, MCPJungle missing authentication via POST /init, VulnCheck advisory, December 4, 2026](https://www.vulncheck.com/advisories/mcpjungle-0.1.11-through-0.4.7-missing-authentication-via-post-init-endpoint)
2. [mcpjungle-init-rce, the researcher's proof of concept and write-up](https://github.com/Teycir/mcpjungle-init-rce)
3. [MCPJungle, the gateway repository](https://github.com/mcpjungle/MCPJungle)
4. [Fake AI Agent Skills Are a New Supply Chain Weak Spot, dev.to, December 2026](https://dev.to/techdrifting/fake-ai-agent-skills-are-a-new-supply-chain-weak-spot-9a)
