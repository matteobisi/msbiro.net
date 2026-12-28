---
title: "In 2027, Will I Still Be Asked Why Security Matters? AI Is the Cause, the Cure, and the Excuse"
date: 2026-12-28T06:30:00Z
tags: ["cybersecurity", "devsecops", "ai-security", "supply-chain-security"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
description: "Will security still matter in 2027? Lessons from the 1Password and Binance breaches on why AI raises the stakes and which security guardrails protect teams."
keywords: [
  "why security matters", "cybersecurity 2027", "AI security guardrails",
  "1Password breach root cause", "Binance hack fake job interview",
  "developer endpoint security", "DevSecOps guardrails",
  "software supply chain security", "AI agent sandboxing", "secrets management"
]
canonicalURL: "https://www.msbiro.net/posts/in-2027-will-i-still-be-asked-why-security-matters/"
disableShare: true
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
cover:
    image: "https://www.msbiro.net/social-image.png"
    alt: "Security guardrails for developers and AI agents in 2027"
    caption: "In 2027, will I still be asked why security matters?"
    relative: false
    hidden: true
editPost:
    URL: "https://github.com/matteobisi/msbiro.net/tree/main/content"
    Text: "Suggest Changes"
    appendFilePath: true
---

This is probably my last post of 2026, so let me close the year by looking ahead. In 2027, will I still be asked whether security matters?

I suspect yes. This year I spent time explaining [why you still need a centralized secrets manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/) and [why you still need a hardened container image catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/). Different topics, same pattern: the technology exists, regulations ask for it, and someone in the room still asks, "Do we really need all this?"

In 2027 that question will come back, probably dressed in newer AI clothes, and my answer will not get weaker. AI is both the cause of many of our new security problems and the solution to many old ones. We have to live with it and make it work for us, which means keeping our security rules and guardrails, especially for our most capable people. Two incidents from the last few weeks show why.

## AI is the cause and the cure

Let's be honest about both sides.

On the attack side, AI makes social engineering cheaper and better. Fake recruiters write perfect messages, fake profiles look real, and fake interview processes feel real, complete with video calls, friendly HR people and plausible coding challenges. Malware is written faster, adapted faster and explained in suspiciously well-documented commits.

On the defence side, the same technology helps us review code, triage alerts, write detection rules, summarise incidents and automate the boring controls nobody had time for. I use AI tools every day, for work and for personal projects, and I am not going back.

AI is not going away, and neither are the attackers using it. The question is not whether your people will use powerful tools. They will. The question is whether those tools and those people operate inside guardrails designed for the day something goes wrong.

Something will, and not because your employees are careless. The most attractive targets are often your most capable people: developers, platform engineers and DevOps engineers with production access, cloud credentials, signing keys and a laptop full of tokens. Attackers know exactly who is worth an interview.

## 1Password: one personal laptop, one SSH connection, one token

On 17 December, 1Password published [the root cause analysis of its November incident](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026) alongside [a detailed technical analysis](https://1password.com/blog/security-incident-technical-analysis-nov-2026). Both are worth reading in full, and if you manage developers, read them twice. The attack chain is a lesson in how quickly one compromised laptop becomes a production incident.

In early November, a fake recruiter contacted a 1Password developer on LinkedIn about a backend role at a large European fintech. On 14 November, the developer downloaded a repository for a "live coding challenge" and ran it on a personal computer. It contained malicious code.

That should have been the end of the story: a compromised personal machine, painful for the person and irrelevant for the company. Instead, the attacker used an established SSH connection to pivot from that personal computer to the developer's corporate Linux device, which only had partial security tooling deployed. From there they stole a GitHub CLI OAuth token for the internal organisation, cloned private repositories and took CI/CD secrets and GitHub App private keys. Finally, they pushed a release tag that bypassed approval because of misconfigured tag protection rules and deployed malicious code to a production backend service.

The malicious version stayed live for about 24 minutes before rollback, and customer account records for a subset of users in the US environment were copied. To 1Password's credit, its log review found no evidence that vault data was accessed or downloaded, its zero-knowledge architecture meant encrypted vaults could not be decrypted even if taken, and the company published a detailed analysis instead of hiding behind vague language.

Look at that chain again, because every link is a guardrail that was missing or too weak:

1. Unknown code ran on a machine that could reach a corporate device.
2. An SSH path existed from that personal machine to a corporate one.
3. One stolen token was powerful and long-lived enough to clone private code and read secrets.
4. One identity could push a release tag that shipped to production without effective review.

None of these links is an AI problem; all of them are classic security fundamentals. 1Password's own report does see signs of AI assistance in the attack: OpenCode AI coding agent user agents, credentials and deployment fixes iterated within seconds, and verbose commit messages consistent with AI generation. The operation ran at AI speed, but the doors it walked through were old doors.

## Binance: the same interview, a $6.34 billion ending

1Password got away with a 24-minute exposure. Binance shows the extreme version of the same story. [OpenSourceMalware documented how a fake job interview led to the $6.34 billion Binance theft](https://opensourcemalware.com/blog/how-a-fake-job-interview-led-to-the-6-34-billion-binance-theft), using the playbook behind [Lazarus Group hiding malware in git hooks](https://www.msbiro.net/posts/lazarus-group-git-hooks-malware-developers/), which I wrote about earlier this year: fake recruiter, convincing process, coding assignment, malicious code.

The decisive difference was where the assignment ran. At Binance, the engineer ran it on a work computer. The code replaced part of pyenv, a trusted developer tool, with a malicious version. From there, the attackers moved laterally, reportedly using an internal AI tool to take control of other machines. They found a token that could deploy containers and turned it against the internal wallet signing service. About $6.34 billion left the hot wallets in under four hours.

Notice the 2026 twist: an internal AI tool became part of the lateral movement. Our AI assistants, agents and automations hold credentials, network access and permissions we would never hand to a random script. Once an attacker lands on one machine, every powerful tool on that machine becomes theirs.

None of this is a story about careless people at weak companies. Binance says it detected and stopped dozens of suspected North Korea-linked attacks in 2026, and 1Password is a security company. These are mature organisations with real security teams. Attackers still got in through the oldest vulnerability in the industry: a human being doing something that looked normal, on a machine that trusted too much.

## The real lesson: separation

Here is my personal version of this lesson, and it is deliberately unglamorous.

I live with two laptops on my desk. One is for work. The other is for anything I am not comfortable running or accessing on the work laptop. I do not do this only for privacy but I do it also for security.

Is that less convenient than "I do everything with one computer and one account"? Absolutely, and that is the point. Convenience is what collapses every boundary into a single point of failure. One machine for work, personal projects, job interviews, random repositories, AI experiments and production credentials means one bad download owns your whole life, and possibly your employer's infrastructure too.

That friction is real, and people push back on it. I read a post on X today from a DevOps engineer arguing: "I have the right to delete production, but I have to ask my IT for permission to install Spotify on my laptop." Maybe he is the best engineer in the world and will never be scammed, but unfortunately a distraction could be fatal. See Binance above, where the malicious assignment ran on a work computer. Deleting production is a deliberate action inside an authorised role; installing software on the laptop that holds production credentials is part of its attack surface.

And no, the answer is not carrying two laptops like it is 2009. The modern version of the same idea is a sandbox. I have written before about [Docker Sandboxes, `sbx`](https://www.msbiro.net/posts/docker-sandboxes-ai-agents/): each agent or untrusted workload runs in its own microVM with its own kernel, behind a network proxy enforcing an explicit allow-list, with credentials injected by the host so the sandbox never sees the real keys. Clone the interview assignment in there. Let the AI agent run in YOLO mode in there. If something goes loud, delete the sandbox and move on. I even [built a custom `sbx` kit for Command Code](https://www.msbiro.net/posts/docker-sbx-command-code-kit/) so the boundary, the network rules and the credentials travel with the workload instead of living in my shell history.

Two laptops, a microVM or a disposable cloud sandbox are different decades of the same idea: the second laptop is just a physical sandbox, and a microVM is the version that scales to a whole team. Separate devices or environments, separate accounts, separate credentials, and unknown code never on the machine that holds your tokens. It all feels like friction until the day it is the only thing standing between a fake recruiter and your production environment. Working correctly means adopting the countermeasures that keep you safe, even when the safe way is the slightly annoying one.

## Security guardrails that actually matter

Here is what that looks like in practice for teams and their managers:

- **Separate the machines, or at least the worlds.** Personal experiments, interview challenges and untrusted repositories do not belong on the device that can reach production. A second laptop, a virtual machine or a microVM sandbox like Docker `sbx` all beat hope.
- **Block the bridges.** No inbound remote access from personal devices to corporate devices. The 1Password chain needed that SSH path. Remove the path and the chain breaks.
- **Make tokens boring.** Short-lived, narrowly scoped, hardware-bound where possible. A stolen token should expire before it becomes a skeleton key, and it should never be able to read every secret in the organisation.
- **No single identity ships to production.** Branch and tag protection, required reviews, and release automation that only approved identities can trigger. If one compromised account can tag and deploy, you do not have a pipeline, you have a loaded gun.
- **Treat AI tools as privileged users.** Inventory which agents and assistants have access to code, cloud and internal systems. Apply least privilege, approval steps for destructive actions, and logging you actually read. Your agent's permissions are your permissions, including on the worst day.
- **Verify the humans too.** Recruiters, interview processes and "coding challenges" from unknown companies deserve five minutes of independent verification, and the code runs in isolation regardless of how convincing the process felt.
- **Keep the boring foundations.** A [centralized secrets manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/), a [hardened image catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/), patched endpoints, complete security tooling on every corporate device, no exceptions for the Linux laptop in the corner.
- **Make the safe path the easy path.** This one is for managers, including me. If the secure way takes three weeks of tickets, your best people will route around it, and they will be right about the friction and wrong about the risk. Guardrails that people hate become guardrails that people bypass.

Notice what is not on this list: "ban AI", "ban personal projects", "trust nobody and check everything by hand". That world is gone, if it ever existed. The answer is not less technology. The answer is boundaries around powerful technology, and around powerful people.

## Closing the year

2026 taught me again that security is not a product you buy or a model you prompt. It is a set of habits and boundaries that hold on the day somebody very smart, very tired or very curious clicks the wrong thing. AI raises the speed of everything: attacks, defence, development and mistakes. Fundamentals are what decide who survives that speed.

So use the AI. Build with it, review with it, automate with it, and keep the guardrails on. Less comfortable, more correct.

Thank you for reading this blog through 2026, for the comments, the corrections and the arguments. See you in 2027, hopefully with fewer fake recruiters and the same curiosity.

```
╔══════════════════════════════════════╗
║  ⭐⭐⭐  See you in 2027 !  ⭐⭐⭐     ║
╚══════════════════════════════════════╝
```

```json
{
  "message": "Happy New Year!",
  "year": 2027,
  "author": "Matteo Bisi",
  "guardrails": {
    "yolo_mode": "microvm_only",
    "untrusted_repos": "sandbox_or_nothing",
    "personal_to_prod_ssh": "connection_refused"
  },
  "long_lived_tokens": "expire_at_midnight"
}
```

## References

- [1Password: November 2026 security incident, root cause and remediation](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026) (official report, 17 December 2026)
- [1Password: Technical analysis of the November 2026 security incident](https://1password.com/blog/security-incident-technical-analysis-nov-2026) (official technical analysis, 17 December 2026)
- [How a Fake Job Interview Led to the $6.34 Billion Binance Theft](https://opensourcemalware.com/blog/how-a-fake-job-interview-led-to-the-6-34-billion-binance-theft)
- [Binance says fake job interview led to $6.3 billion crypto heist](https://www.bleepingcomputer.com/news/security/binance-says-fake-job-interview-led-to-63-billion-crypto-heist/)
- [Lazarus Group Hides Malware in Git Hooks to Target Developers](https://www.msbiro.net/posts/lazarus-group-git-hooks-malware-developers/)
- [In 2026 I Am Still Asked Why You Need a Centralized Secrets Manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/)
- [In 2026 I Am Still Asked Why You Need a Hardened Container Image Catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/)
