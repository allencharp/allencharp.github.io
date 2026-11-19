---
layout: post
title:  "DNS Rebinding: When a Domain Name Becomes a Tunnel into Your LAN"
date:   2026-11-19 09:00:00 +0800
author: allencharp
tags: [web-security, dns, same-origin-policy, rebinding, ssrf]
---

# The One-Line Version

The attacker owns a domain, points it at their server just long enough to plant some JavaScript, then quietly repoints the *same name* at `127.0.0.1`. The browser still thinks it is talking to the site you opened, so the script can read services that were never meant to be reachable from the internet.

The whole trick rests on one mismatch: **the browser's security guard reads names, while the network follows addresses.**

# Same-Origin Policy Reads Names, Not Addresses

Same-Origin Policy (SOP) decides "same site" by comparing scheme, host and port. The IP that actually answered is not in the tuple — that omission is what rebinding exploits.

# One Name, Two Answers

The attacker controls the authoritative DNS for `evil.com`, so they decide what IP it resolves to — and can change it at will with a near-zero TTL.

![One domain name, two DNS answers](/assets/images/dns-rebinding-two-answers.svg)

1. Victim opens `http://evil.com` → attacker's server → malicious JS loads. Origin recorded: `http://evil.com`.
2. TTL expires. The script requests `http://evil.com/admin` again; the answer is now `127.0.0.1`.
3. The hostname is still `evil.com`, so the browser treats it as same-origin and lets the script read the response — which came from a local service.

# Why the Browser Allows the Read

The script never asks for `127.0.0.1` — it always fetches `evil.com`. The address change happens a layer below, in DNS.

![Why the browser allows the response](/assets/images/dns-rebinding-sop-bypass.svg)

The origin check compares two strings (`http://evil.com` vs `http://evil.com`). They match, so it passes. That DNS resolved the second one to loopback is invisible to the check. **The guard authorises a name; the network follows an address. The gap is the vulnerability.**

# Where the Attacker's DNS Comes From

Most people resolve through `8.8.8.8`. But that is a *recursive resolver* — a runner, not an authority. It walks root → `.com` → the authoritative server for `evil.com`, whose NS records were set by the attacker when they registered the domain. You never bypass `8.8.8.8`; the rules simply lead to the domain owner, who says whatever they like. TTL=0 keeps those answers from being cached, so the second lookup picks up the changed IP.

# What It Buys the Attacker

Not browser cookies — the victim's browser becomes a hand reaching into places only the victim can reach: local admin panels on `127.0.0.1:8080`, the home router, internal Redis / Docker API / Elasticsearch, cloud metadata at `169.254.169.254`. These are often unauthenticated precisely because someone decided they were "internal only". Rebinding is the browser-side cousin of SSRF.

# Defense, in Four Layers

**Browser.** DNS pinning and Chrome's Private Network Access preflight make the timing harder, but are not the only control.

**DNS resolver.** The layer you control on your own network: refuse answers where a public domain maps to a private range (`127/8`, `10/8`, `172.16/12`, `192.168/16`, `169.254/16`). This is the "rebinding protection" switch in Pi-hole and enterprise gateways. Moving DNS internal is not the fix — adding this rule is.

**Service — the real fix.** The request carries `Host: evil.com`, since that is the URL the script used. Reject hosts you do not recognise:

```
server {
    listen 80 default_server;
    return 403;
}
server {
    listen 80;
    server_name localhost 127.0.0.1 internal.example.local;
    ...
}
```

Self-check — a normal page instead of 403 means the service trusts whatever Host it is handed:

```
curl -H "Host: evil.com" http://127.0.0.1:8080/admin -i
```

Also validate `Origin` / `Sec-Fetch-Site`, bind dev servers to `127.0.0.1`, authenticate internal admin interfaces, require IMDSv2 for cloud metadata. The deeper lesson: any trust check living inside the code it checks is defeatable — the trust anchor belongs on the server.

# Rebinding Is Not Replay

| Technique | What changes | Whom it fools | Fix |
| --- | --- | --- | --- |
| Rebinding | domain stays, **answer swapped** | browser — "same origin" | Host validation, DNS filter, PNA |
| Replay | **nothing** — old valid message resent | "this is fresh" | nonce, timestamp, DNSSEC |
| Cache poisoning | a **forged** answer injected | resolver — "genuine" | ID/port randomisation, DNSSEC |

Replay is the locker-code trick: watch someone enter `9527`, enter it again later — it works only when old codes are never invalidated. Rebinding changes no content, only which machine the name points to.

# Testing It

For authorised testing only: **Singularity of Origin** (`1.2.3.4`, by nccgroup) automates the setup. Pair it with Burp to check whether the target validates `Host` and `Origin` — that check tells you whether the finding is real.

# One Sentence to Remember

> Rebinding wins because the browser authorises a **name** while the network follows an **address** — so the durable fix is to stop trusting the name at the service boundary, not to make the name behave.
