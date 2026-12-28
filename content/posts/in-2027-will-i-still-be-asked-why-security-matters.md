---
title: "In 2027, Will I Still Be Asked Why Security Matters? AI Is the Cause, the Cure, and the Excuse"
date: 2026-12-30T08:30:00Z
tags: ["cybersecurity", "devsecops", "ai-security", "supply-chain-security"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: false
description: "Closing 2026 and looking to 2027: will security still matter? AI is both the attack and the defence, so guardrails matter more, not less."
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
---

This is probably my last post of 2026, so let me close the year by looking at the next one. In 2027, will I still be asked whether security is relevant?

I suspect yes. I spent part of 2026 explaining [why you still need a centralized secrets manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/) and [why you still need a hardened container image catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/). Different topics, same pattern: the technology exists, the regulations ask for it, and still somebody in the room says, "Do we really need all this?"

So consider this the bridge between the two years. The question will probably come back in 2027, perhaps dressed in newer AI clothes. The answer, however, is not getting weaker. Security will be more relevant and more necessary, not less, precisely because AI supposedly changed everything.

My answer is uncomfortable and simple. AI is the cause of many of our new problems and the solution to many of the old ones, at the same time. We have to live with it and make it work for us. But above all, we must not forget the security rules and the guardrails, especially for our most advanced employees. The incidents of the last few weeks show why.

## AI is the cause and the cure

Let us be honest about both sides.

On the attack side, AI makes social engineering cheaper and better. Fake recruiters write perfect messages. Fake profiles look real. Fake interview processes feel real, with video calls, friendly HR people and plausible coding challenges. Malware is written faster, adapted faster and explained to itself in suspiciously well-documented commits.

On the defence side, the same technology helps us review code, triage alerts, write detection rules, summarise incidents and automate the boring controls nobody had time for. I use AI tools every day, for work and for personal projects, and I am not going back.

That is the deal of 2026: AI is not going away, and neither are the attackers using it. The question is not whether your people will use powerful tools. They will. The question is whether those tools, and those people, operate inside guardrails that assume something will eventually go wrong.

Because something will. Not because your employees are careless. Because the most dangerous targets are often the most capable people: developers, platform engineers, DevOps engineers, the ones with production access, cloud credentials, signing keys and a laptop full of tokens. Attackers know exactly who is worth an interview.

## 1Password: one personal laptop, one SSH connection, one token

A few weeks ago, 1Password published the root cause analysis of its November incident. If you work in security, read it. If you manage developers, read it twice.

The short version: in early November, a fake recruiter contacted a 1Password developer on LinkedIn about a backend role at a large European fintech. On 14 November, the developer downloaded a repository for a "live coding challenge" and completed it on a personal computer. The repository contained malicious code.

That should have been the end of the story: a compromised personal machine, painful for the person, irrelevant for the company. It was not. The attacker used an established SSH connection to pivot from the personal computer to the developer's corporate Linux device, which had only partial security tooling deployed. From there they stole a GitHub CLI OAuth token for the internal organisation, cloned private repositories, took CI/CD secrets and GitHub App private keys, and then pushed a release tag that, because of misconfigured tag protection rules, bypassed approval and deployed malicious code to a production backend service.

The malicious version was live for about 24 minutes before rollback. Customer account records from the US environment were copied. To 1Password's credit, and this matters, no encrypted vault data was accessed, the zero-knowledge architecture held, and the company published a detailed analysis instead of hiding behind vague language.

Look at that chain again, because every link is a guardrail that was missing or too weak:

1. Unknown code ran on a machine that could reach a corporate device.
2. A personal-to-corporate SSH path existed at all.
3. One stolen token was powerful enough, and long-lived enough, to clone private code and read secrets.
4. One identity could push a tag that shipped code to production without effective review.

None of those is an AI problem. All of them are classic security fundamentals. AI may have helped the attacker move fast and write convincing lures, but the doors they walked through were old doors.

## Binance: the same interview, a $6.34 billion ending

If 1Password feels too close to home, consider the extreme version. [OpenSourceMalware documented how a fake job interview led to the $6.34 billion Binance theft](https://opensourcemalware.com/blog/how-a-fake-job-interview-led-to-the-6-34-billion-binance-theft), and the playbook is the one I have written about before in [the Contagious Interview campaign](https://www.msbiro.net/posts/lazarus-group-git-hooks-malware-developers/): fake recruiter, convincing process, coding assignment, malicious code.

In the Binance case, the engineer ran the assignment on a work computer. The code replaced part of pyenv, a trusted developer tool, with a malicious version. The attackers then moved laterally, reportedly using an internal AI tool to take control of other machines, found a token that could deploy containers, and used it against the internal wallet signing service. About $6.34 billion left the hot wallets in under four hours.

Read that again: an internal AI tool became part of the lateral movement. That is the 2026 twist. Our AI assistants, agents and automations have credentials, network access and permissions we would never give to a random script. If an attacker lands on one machine, every powerful tool on that machine becomes their tool too.

And this is not a story about careless people at weak companies. Binance says it detected and stopped dozens of suspected North Korea-linked attacks in 2026. 1Password is a security company. These are top organisations with real security teams. The attackers still got in through the oldest vulnerability in the industry: a human being, doing something that looked normal, on a machine that trusted too much.

## The real lesson: separation

Here is my personal version of this lesson, and it is deliberately unglamorous.

I live with two laptops on my desk. One is for work. The other is for running or accessing anything I am not sure is appropriate to run or access from the work laptop during work. I do not do this for privacy. I do it for security.

Is it less convenient than "I do everything with one computer and one account"? Absolutely. That is the point. Convenience is what collapses every boundary into a single point of failure. One machine for work, personal projects, job interviews, random repositories, AI experiments and production credentials means one bad download owns your whole life, and possibly your employer's infrastructure too.

And no, this does not mean the answer is to carry two laptops like it is 2009. The modern version of the same idea is a sandbox. I have written several times about [Docker Sandboxes, `sbx`](https://www.msbiro.net/posts/docker-sandboxes-ai-agents/): each agent or untrusted workload runs in its own microVM, with its own kernel, a network proxy enforcing an explicit allow-list, and credentials injected by the host so the sandbox never sees the real keys. Clone the interview assignment in there. Let the AI agent run in YOLO mode in there. If something goes loud, you delete the sandbox and move on. I even [built a custom `sbx` kit for Command Code](https://www.msbiro.net/posts/docker-sbx-command-code-kit/) so the boundary, the network rules and the credentials travel with the workload instead of living in my shell history.

Two laptops, a microVM, a disposable cloud sandbox: different decades, same principle. The second laptop is just the physical version of a sandbox, and the sandbox is the version that scales to a whole team.

Working in a structured, secure way is less comfortable. Separate devices, or at least separate environments. Separate accounts. Separate credentials. Unknown code in a disposable sandbox, never on the machine that holds your tokens. It feels like friction, until the day it is the only thing between a fake recruiter and your production environment.

The goal we should all set ourselves is to work correctly, adopting every reasonable countermeasure to work safely, even when the safe way is the slightly annoying way.

## Guardrails that actually matter

If I had to turn this year into a short list for teams and their managers, it would be this:

- **Separate the machines, or at least the worlds.** Personal experiments, interview challenges and untrusted repositories do not belong on the device that can reach production. A second laptop, a virtual machine, a disposable cloud sandbox or a microVM sandbox like Docker `sbx` all beat hope.
- **Block the bridges.** No inbound remote access from personal devices to corporate devices. The 1Password chain needed that SSH path. Remove the path and the chain breaks.
- **Make tokens boring.** Short-lived, narrowly scoped, hardware-bound where possible. A stolen token should expire before it becomes a skeleton key, and it should never be able to read every secret in the organisation.
- **No single identity ships to production.** Branch and tag protection, required reviews, and release automation that only approved identities can trigger. If one compromised account can tag and deploy, you do not have a pipeline, you have a loaded gun.
- **Treat AI tools as privileged users.** Inventory which agents and assistants have access to code, cloud and internal systems. Apply least privilege, approval steps for destructive actions, and logging you actually read. Your agent's permissions are your permissions, including on the worst day.
- **Verify the humans too.** Recruiters, interview processes and "coding challenges" from unknown companies deserve five minutes of independent verification, and the code runs in isolation regardless of how convincing the process felt.
- **Keep the boring foundations.** A [centralized secrets manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/), a [hardened image catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/), patched endpoints, complete security tooling on every corporate device, no exceptions for the Linux laptop in the corner.
- **Make the safe path the easy path.** This one is for managers, including me. If the secure way takes three weeks of tickets, your best people will route around it, and they will be right about the friction and wrong about the risk. Guardrails that people hate become guardrails that people bypass.

Notice what is not on this list: "ban AI", "ban personal projects", "trust nobody and check everything by hand". That world is gone, if it ever existed. The answer is not less technology. The answer is boundaries around powerful technology, and around powerful people.

## Closing the year

2026 taught me, again, that security is not a product you buy or a model you prompt. It is a set of habits, separations and guardrails that hold on the day somebody very smart, very tired or very curious clicks the wrong thing. AI raises the speed of everything: attacks, defence, development, mistakes. Fundamentals decide who survives that speed.

So use the AI. Build with it, review with it, automate with it. And keep the two laptops, the short-lived tokens, the protected tags and the sandbox for unknown code. Less comfortable, more correct.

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
  "status": "two_laptops_guardrails_on"
}
```

## References

- [1Password links November security breach to fake job interview](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)
- [How a Fake Job Interview Led to the $6.34 Billion Binance Theft](https://opensourcemalware.com/blog/how-a-fake-job-interview-led-to-the-6-34-billion-binance-theft)
- [Lazarus Group Hides Malware in Git Hooks to Target Developers](https://www.msbiro.net/posts/lazarus-group-git-hooks-malware-developers/)
- [In 2026 I Am Still Asked Why You Need a Centralized Secrets Manager](https://www.msbiro.net/posts/secrets-manager-catalog-2026-non-negotiable/)
- [In 2026 I Am Still Asked Why You Need a Hardened Container Image Catalog](https://www.msbiro.net/posts/hardened-images-catalog-2026-non-negotiable/)
