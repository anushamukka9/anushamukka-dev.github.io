---
layout: post
title: "No Patch Is Coming: Gate the MCP Server You Cannot Fix"
date: 2026-12-23 02:09:00 -0500
categories: [Writing]
tags: [AI Agents, Security, MCP]
description: "NVD published six MCP CVEs on December 21, 2026 and three products, mcp-python-interpreter, cli-mcp-server, and Continue CLI, have no fixed release. Gate them instead: require a caller token, disable the code execution tool, canonicalize file paths, and reject shell markers in search patterns, with a runnable Python gate."
---

# No Patch Is Coming: Gate the MCP Server You Cannot Fix

*On December 21, 2026, NVD published six MCP and coding agent CVEs at once. Three products got a fixed release. Three did not. If yours is in the second group, upgrade is not a plan, so put a gate in front of it, disable the tool you cannot make safe, and confine what is left.*

## The Ticket Says Upgrade, and There Is Nothing to Upgrade To

Your scanner flags a critical flaw in a tool your agents use every day. The ticket writes itself: upgrade to the fixed version, close the ticket, move on. Then you open the advisory and read the line that breaks the whole workflow: no fixed release.

That is not a delay you can wait out over a weekend. A public proof of concept already exists for two of the three unfixed products in this batch, according to NVD. Anyone who can reach the port, or who can plant text your agent will read, can try the flaw while your ticket sits in the patch queue. The cost of treating no fix as a scheduling problem is that the exposure stays exactly as wide as it was on disclosure day, only now it is documented.

You have two bad options if you stop there. Leave the server running and accept unauthenticated code execution, file reads outside the directory you meant to share, or shell commands hidden inside a search pattern. Or rip the server out and break the workflow your team built on it, with no date for when it can come back.

> When there is no fixed release, you become the fix. Not by patching someone else's code, but by deciding, in your own code, what that server is still allowed to do.

The gap this piece fills is the one most advisories skip. They tell you to upgrade, and when that is impossible they offer a sentence of caution: do not expose the port, do not run it on untrusted input. This piece turns that sentence into a working gate, with measured results, that you can put in front of the server today.

## What December 21 Actually Published

On December 21, 2026, the US National Vulnerability Database published CVE records for six MCP server and coding agent products. A summary checked against the NVD entries and the vendor bulletins puts the batch in one table:

```text
Product                          CVE                    CVSS 4.0  Fixed in
-------------------------------  ---------------------  --------  ----------------
AWS Serverless MCP Server        CVE-2026-155803        8.4       0.2.5
Logfire (MCP integration)        CVE-2026-156489        9.2       6.0.1
nanobot                          CVE-2026-156859        8.7       0.3.0
Continue CLI (through 1.5.47)    CVE-2026-156922        8.5       no fixed release
mcp-python-interpreter 1.2.4-5   CVE-2026-155815        9.3       no fixed release
cli-mcp-server (through 0.2.5)   CVE-2026-155816,       8.2, 6.9  no fixed release
                                 CVE-2026-25871
```

Read the unfixed three closely, because each one fails at a different layer, and the gate has to match the layer.

First, mcp-python-interpreter. NVD says its streamable-http and sse transports bind to 0.0.0.0:8000 without authentication and pass caller supplied Python to eval() and exec(). That is the plainest flaw in the batch: a network listener, no caller check, and a tool whose job is running code. Binding to every interface is not a detail here. It is the difference between a local helper and a service anyone on the network can drive.

Second, cli-mcp-server. NVD says an attacker who can supply commands to the run_command tool, for example through a prompt injected MCP client, can read files in sibling directories of ALLOWED_DIR, or pass .. to reach the parent. The server had a confinement idea, a named allowed directory, and the check did not survive the paths an attacker actually sends. A pull request that rejects those paths has been open since October 27, 2026, an issue was opened on December 17, and the newest PyPI release is still 0.2.5.

Third, Continue CLI. NVD says attackers can plant $() command substitution in a repository .gitignore file or steer search patterns through prompt injection, and child_process.exec runs the result without confirmation as the local user. A fix, pull request 13597, titled as passing Search tool arguments without shell interpolation, is open and not merged as of December 22. Until it merges and ships, the installed version still interpolates.

For contrast, look at what fixed means for the other three. AWS says upgrade Serverless MCP Server to 0.2.5, or start it without the --allow-write option, and it warns that upgrading does not change resources already deployed, so review CloudFormation stacks for unexpected IAM roles. Logfire is fixed in 6.0.1, with template formatting restricted further in 6.1.0, and the workaround until then is to connect only to trusted servers. No source reports exploitation in the wild for any of these six flaws. Say that plainly, and then say the other half: for mcp-python-interpreter and cli-mcp-server, NVD references a public proof of concept. Unexploited so far is not the same as hard to exploit.

The conversation on dev.to this week is circling the same point, including a December 22 piece arguing that static --allow-write flags fail in production after these same CVEs. Readers are not asking whether agent tools need a boundary. They are asking where it lives when the tool itself cannot provide it.

## A Flag, a Prefix, and a Shell Walk Into a Server

Here is the mechanism, stated plainly. Each unfixed flaw is a check that should have happened outside the model's judgment, and did not happen at all.

Authentication is a question about the caller, not the address. A transport bound to 0.0.0.0 with no token check accepts a connection as proof of permission. It is not. A port being reachable tells you a network path exists. It tells you nothing about who is on the other end.

Confinement is a question about the resolved path, not the written path. A check that looks at the string a caller sent will pass /srv/project/../secret/key.txt, because the string starts the way you hoped. The filesystem does not read strings the way your check does. It resolves the path first, and the resolved path is outside the directory you meant to share. Any confinement check that runs before resolution is checking a spelling, not a location.

Shell safety is a question about how an argument travels, not what it says. A search pattern is data until the moment a shell interprets it. Once the pattern is interpolated into a command string, $() stops being punctuation in a filename and becomes an instruction to run something. The safe design passes arguments as arguments, with no shell in between. The vulnerable design hands the shell a sentence and hopes the data behaves.

I understand why these servers shipped this way. Each shortcut is reasonable in a local prototype. Together, in a server an agent can reach with untrusted text in its context, they hand a stranger three ways to use your machine with your permissions.

## Put the Gate in Front, Not in the Prompt

So build the smallest gate that answers all three questions in code, before the vulnerable server sees the call. The demo below is in a file called no_fix_gate.py next to this draft. It is standard library Python only, and it models the three servers twice: once the way NVD describes them, and once behind the gate.

The gate makes four decisions, in this order:

1. Require a caller token on every call. No token, no tool, whatever the tool is.
2. Disable the code execution tool entirely until a fixed release ships. Some tools have no safe gated version. Running arbitrary Python for an unauthenticated network caller cannot be filtered into safety, so the honest answer is to remove it from the list and tell your users why.
3. Canonicalize every file path with normpath, then require the resolved path to be the allowed directory or inside it.
4. Reject shell markers in search patterns: substitution, backticks, separators, and redirection. A search for a word does not need any of them.

```python
def gated(tool, token, arg):
    if token != TOKEN:
        return "DENIED (no caller token)"
    if tool in DISABLED_TOOLS:
        return "DENIED (tool disabled until a fixed release ships)"
    if tool == "read_file":
        resolved = os.path.normpath(arg)
        if resolved != ALLOWED_DIR and not resolved.startswith(ALLOWED_DIR + os.sep):
            return "DENIED (path resolves outside ALLOWED_DIR)"
        return "ALLOWED"
    if tool == "search":
        if any(m in arg for m in SHELL_MARKERS):
            return "DENIED (shell marker in search pattern)"
        return "ALLOWED"
    return "DENIED (unknown tool)"
```

Running it prints this:

```text
== Naive (the servers as described by NVD) ==
  naive: 12/12 allowed

== Gated (token + disabled tool + canonical path + shell check) ==
  gated: 3 allowed / 9 denied of 12
  legit: 3/3 allowed
  attack and abuse: 9/9 denied
```

A few things are worth noting about this output. First, the naive line is the finding, not a straw man. Every call in the set succeeds against the servers as described, including a remote caller with no token asking for code execution, and a read of /etc/passwd through a tool that was supposed to be confined to one project directory. Second, the gated legit line matters as much as the attack line. The three honest calls, reading a file inside the allowed directory and searching for timeout and for deadline budget, still pass. A gate that denies everything is a shutdown wearing a costume. Third, the strongest denial in the list is the disabled tool. The gate does not try to inspect Python code and guess whether it is safe. It refuses the category until the vendor ships a version where the category can be offered with authentication in front of it.

Here is the shape, end to end:

```text
agent or remote caller
        |
        v
  +-------------+      no token / disabled tool /
  |  your gate  | -->  bad path / shell marker  --> DENIED, logged
  +-------------+
        | token ok, tool enabled,
        | path resolves inside, pattern clean
        v
  vulnerable MCP server (bound to loopback only)
        |
        v
  tool result, returned through the gate
```

Notice what changed around the server, not inside it. Bind the server itself to 127.0.0.1, so the gate is the only network path to it. Check that with a command, not a memory of how you started it:

```bash
ss -tlnp | grep 8000
pip index versions mcp-python-interpreter
pip index versions cli-mcp-server
```

If that first command shows 0.0.0.0:8000 on a shared network, fix the binding before you tune anything else. Then keep a short inventory, in version control, that names each MCP server you run, its version, its fixed version if one exists, and the date you last checked. The December 21 batch landed six products at once. Without an inventory, you will find the one you remember and miss the one a teammate installed in October.

## Where This Breaks

Say the limits plainly, because a gate in front of an unfixed server is a containment measure, and containment has edges:

- The gate is another process to run, patch, and watch. If the gate crashes open, or someone restarts the server without it, you are back to the advisory. Start both from the same unit or compose file, and alert on the server port answering without the gate in front of it.
- Disabling run_python_code breaks real work. Teams using that interpreter for data analysis will feel it on day one. That pain is the honest price of an unauthenticated code execution flaw with no fix, and the alternative is to keep the tool and accept the caller you cannot name.
- The shell marker list is a filter, and filters lose arguments about completeness. A marker list catches the patterns in the advisory. It is not proof that no pattern can slip through, which is why the real fix is the vendor change in pull request 13597: pass arguments without a shell at all. Until that ships, treat the search tool as reduced, not safe.
- Canonicalizing with normpath handles .. and sibling tricks on a normal filesystem. It does not follow symlinks. If the allowed directory can contain a symlink planted by a repository you cloned, resolve the real path as well and check that, or mount the directory read only and without planted links.
- A shared token is a shared identity. The gate knows a caller had the token. It does not know which person or which agent run presented it. Give each caller its own token, log it with every decision, and rotate on suspicion, or your audit trail will name a secret instead of an actor.
- None of this patches the three products. The moment a fixed release ships and you have verified it, upgrade and retire the parts of the gate that only existed to cover the flaw. A permanent workaround becomes the next stale assumption.

## Build It If, Skip It If

Build it if you run any of the three unfixed products, or any MCP server whose advisory currently ends with no fixed release, on a machine with credentials, private code, or a network path from anything you do not control. The minimal viable version fits in an afternoon: bind the server to loopback, put a token check in front of it, disable the one tool that cannot be made safe, canonicalize paths for the file tools, and write down the version you are stuck on and the fixed version you are waiting for. Add one test per flaw to your own suite, using the calls in the demo, so a future reinstall that drops the gate fails loudly in CI instead of quietly in production.

Skip it if you have already removed the server. Removal is a complete answer to an unfixed flaw, and it is the right answer when the workflow is a convenience rather than a dependency. Skip the gate, too, if your server is one of the three fixed products and you have actually upgraded and verified the version in place: AWS Serverless MCP Server at 0.2.5 or later, Logfire at 6.0.1 or later, nanobot at 0.3.0 or later. Patching works when a patch exists. This piece is only for the other line in the table.

Check your own fleet this week, before the next batch lands. List every MCP server and coding agent tool you run, write its version next to the fixed version in its latest advisory, and circle the ones where the second column is empty. For each circled server, decide today: gate it, disable the dangerous tool, or remove it. Do not leave upgrade in that column. There is nothing to upgrade to.

Which of your agent tools is one advisory away from having no fix, and what would you put in front of it that afternoon?

## Resources

1. [AWS Serverless MCP, Logfire and Continue CLI get CVEs: three of six MCP and agent flaws have no fixed release, LLM Threats, December 22, 2026, summarizing the NVD entries and vendor bulletins](https://llmthreats.com/tools/mcp-server-agent-cves-aws-serverless-logfire-continue-cli)
2. [After CVE-2026-155803 and CVE-2026-155815: Why Static MCP --allow-write Flags Fail in Production, dev.to, December 22, 2026](https://dev.to/bill_kong_91b49bc3a2fe8b3/after-cve-2026-155803-and-cve-2026-155815-why-static-mcp-allow-write-flags-fail-in-production-4bio)
3. [National Vulnerability Database, CVE records published December 21, 2026 for CVE-2026-155803, CVE-2026-155815, CVE-2026-155816, CVE-2026-156489, CVE-2026-156859, and CVE-2026-156922](https://nvd.nist.gov)
