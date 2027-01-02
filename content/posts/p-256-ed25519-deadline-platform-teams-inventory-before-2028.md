---
title: "P-256 and Ed25519 Have a Deadline: What Platform Teams Should Inventory Before 2028"
date: 2027-01-02T08:30:00Z
tags: ["cybersecurity", "cloud-native", "supply-chain-security", "compliance"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
description: "P-256 and Ed25519 are deprecated now and disallowed after 2027. What platform teams should inventory first: TLS, SSH, signing keys, mTLS and trust roots."
keywords: [
  "P-256 deprecated", "Ed25519 deprecated", "post-quantum cryptography migration",
  "NIST crypto transitions 2027", "PQC inventory platform teams",
  "cryptographic bill of materials", "crypto agility NIS2 DORA",
  "ML-KEM ML-DSA migration", "TLS certificate inventory",
  "image signing keys Sigstore cosign"
]
canonicalURL: "https://www.msbiro.net/posts/p-256-ed25519-deadline-platform-teams-inventory-before-2028/"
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
    alt: "P-256 and Ed25519 post-quantum migration deadline for platform teams"
    caption: "P-256 and Ed25519 now have a deadline. Inventory comes before migration."
    relative: false
    hidden: true
editPost:
    URL: "https://github.com/matteobisi/msbiro.net/tree/main/content"
    Text: "Suggest Changes"
    appendFilePath: true
---

Happy New Year. I would have preferred to start 2027 with something lighter, but on 30 December 2026 five US agencies, ODNI, ONCD, NSA, CISA and NIST, published a follow-up joint statement on post-quantum cryptography, and this one names names. If you lead a platform or DevSecOps team, the useful question is not whether the headline sounds scary. It is much more boring, and much more important: do you know where P-256 and Ed25519 live in your platform?

## What changed on 30 December, and what was not said

The [follow-up joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) says mathematical discoveries by US frontier SI labs have revealed findings that pose a risk to some traditional public key cryptography. The assessment from the [2 December 2026 joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) has not changed, but accelerated post-quantum migration should now be treated with increased urgency.

What is new is the list. For sensitive information, the agencies advise accelerated migration away from DSA, deprecated Diffie-Hellman groups such as IKE groups 22, 23 and 24, elliptic curve pairing-based cryptography, and prime field elliptic curves other than P-384 or P-521, with ECDH P-256, ECDSA P-256 and Ed25519 as examples. DSA, the deprecated Diffie-Hellman groups and pairing-based cryptography are the most vulnerable and should be mitigated immediately.

Then NIST did the part that matters for roadmaps. Its [Cryptographic Algorithm Transitions page](https://csrc.nist.gov/projects/crypto-transitions), updated on 30 December 2026, deprecates elliptic curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, now, and recommends migrating off them now. After 31 December 2027 those curves are disallowed, with a legacy exception for verifying signatures and recomputing keys for information already protected. Finite field Diffie-Hellman and MQV with FIPS 186 type parameters are disallowed now. After 31 December 2028, RSA and elliptic curves of P-384 and larger are deprecated, and after 31 December 2032 quantum-vulnerable public key algorithms are planned to be generally disallowed.

Two practical details from the [NIST news](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition): these statuses and dates supersede SP 800-131A and NIST IR 8547, so internal policies citing those documents need updating, and the algorithm statuses are downloadable as JSON and CSV. A machine readable deadline can feed an inventory, a policy check or a compliance dashboard, instead of living in a PDF someone read once in December.

Now the precision, because this is where the hype starts. The 2 December statement said recent SI advances did not present an immediate and widespread threat, and the follow-up says that assessment has not changed. No agency has published an exploit or declared these algorithms broken. Deprecated means still usable, with a risk to assess carefully. Disallowed is the hard stop for applying new protection, while legacy use still allows processing what is already protected, for example verifying an old signature. NIST also says it remains confident in its post-quantum standards: ML-KEM in FIPS 203, ML-DSA in FIPS 204 and SLH-DSA in FIPS 205.

One honest caveat: the statement and the NIST summary name P-256 and Ed25519 explicitly, but they do not settle every question a platform team will ask, for example about every Curve25519 based key exchange in TLS, or about each library and hardware module you depend on. Do not assume either way. Put those questions to your vendors, in writing, and record the answers.

## Where P-256 and Ed25519 actually live

This is why platform teams should own the first pass. Cryptography in a cloud-native platform is rarely in one place. It is spread across layers that different teams bought, built or inherited, and much of it was chosen by a default.

Start with TLS and PKI. ECDSA P-256 certificates are common at ingress, in service mesh mTLS, in internal certificate authorities and in workload identity systems. If you have never read your own certificate chain closely, my [TLS and PKI from the ground up](/posts/back-to-basics-tls-pki/) post is a decent refresher before you start counting curves. Every certificate has an algorithm, an issuer, a lifetime and an owner, and automated renewal can hide all four until the day you need to change them.

Then developer and operations access. Ed25519 is the SSH key type many of us recommend, and it also appears in Git commit and tag signing. Those keys belong to people, laptops, CI runners and break-glass accounts. Rotating every human and machine identity key, with enrolment, revocation and audit intact, is an organisational task.

Next, the software supply chain. Image signing, attestation signing, SBOM signing and admission verification depend on signatures that must remain verifiable for as long as the artefacts matter. As with [storing, verifying and managing signed SBOMs](/posts/sbom-signed-now-what-store-verify-manage/), a signature you cannot verify in 2028 is evidence you no longer have. If you use Sigstore and cosign, or your own keys in a KMS or HSM, record which algorithm signs what, where the private key lives, and what dual signing or re-signing would look like. The legacy exception helps you verify old signatures. It does not help you create new ones with a disallowed algorithm.

Do not forget the less fashionable corners: VPN and IKE configurations with old Diffie-Hellman groups, secrets management, Kubernetes token signing and control plane certificates, database and broker TLS, backup key wrapping, firmware and device identity, pinned keys in clients, and partner integrations where the other side controls the timeline.

None of this requires a cryptography degree. It requires a list with owners.

## Why this matters in Europe, even though the guidance is American

I write from Ireland, for mostly European teams, so let me address the obvious objection. This is US guidance, following Executive Order 14412 from June 2026. Why should a European platform team reorganise its 2027 roadmap around it?

Three reasons. First, the standards are global. NIST post-quantum standards, and the libraries, cloud services, browsers, operating systems and hardware modules that implement them, are the same supply chain European teams run. When NIST deprecates a curve, vendor roadmaps move, and your upgrade path moves with them.

Second, European supervisors are already on this road. In my article on the [ECB letter on AI-enabled cybersecurity threats](/posts/ecb-ai-enabled-cybersecurity-threats-letter/), I noted that the letter ends by pointing at practical quantum computing, with a separate ECB letter on post-quantum cryptography coming and a clear message that migration must start now because it needs sustained, strategic investment over years. A US deadline and a European supervisor pointing the same way is not a coincidence to ignore.

Third, evidence. NIS2 and DORA do not ask you to predict mathematics. They ask you to manage ICT risk, know your dependencies, and show your work. A cryptographic inventory with owners, priorities and dates is evidence. A shrug, followed by a rushed migration in late 2027, is also evidence, just not the kind you want to present.

## Inventory first, an interim step where needed, and a 90 day start

Here is the whole operational message, once: do not panic, and do not rip out every P-256 certificate this weekend, because that would create an outage in the name of security. But do not file this under quantum problems for the next decade either. Inventory first, prioritise, then migrate in waves. Every migration plan I have seen fail started with the destination technology and discovered the estate later, and with cryptography the estate includes things that cannot be updated quickly, or at all.

Build a cryptographic inventory, a CBOM if the acronym helps you get budget. For each use, record the algorithm and parameters, the purpose (signing, key establishment, authentication, wrapping), where it runs, what data or trust it protects, whether it is internet facing, the key or certificate lifetime, the owner, the vendor or library involved, how hard it would be to change, and what breaks if the other side of the connection does not support the replacement. You already have most of the raw material in PKI issuance logs, KMS and HSM inventories, ingress and mesh configuration, SSH and identity enrolment, CI signing configuration, admission policy, VPN configuration and asset inventory. The work is joining them up and assigning an owner to each row, which is the unglamorous evidence work that [NIS2 and DORA ask of platform teams](/posts/who-owns-nis2-dora-in-a-platform-team/).

Prioritise with the criteria the agencies themselves give: algorithm brittleness, value of the asset, confidentiality risk for long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to attack, and time to transition. Internet-facing signing and authentication keys protecting long-lived data go first. An internal test cluster rebuilt every week goes last, and can even be your pilot. On harvest now, decrypt later: the statements do not prove an adversary is recording your traffic, and I will not pretend otherwise, but for data that must stay confidential for many years, shortening the exposure window on internet-facing key establishment is rational risk management.

Where post-quantum support is not ready, the statement gives an interim path: migrate to algorithms that remain approved in the revised NIST guidelines, while national security systems move to CNSA 2.0, or CNSA 1.0 until 2.0 implementations are possible. For most platform teams that means P-384 or P-521 can buy time, since those curves stay acceptable through 2028 and are deprecated from 2029. Be honest about what that is: a bridge, not the destination, and two migrations mean two rounds of compatibility pain. Sometimes the bridge is still right, for example where a vendor cannot support post-quantum algorithms before a renewal forces a change. Sometimes it is better to skip it and pilot hybrid key establishment or post-quantum signatures where your stack already supports them. Either way, this is where crypto-agility stops being a conference word: can you change algorithms by configuration, or does it need a code release, a firmware update, a new HSM, a client upgrade and a partner negotiation? If you have never measured a full key and certificate rotation end to end, that measurement is your first project, and it is valuable whatever the final algorithm choice is.

A quarter of steady work is enough to start, with a named owner and no programme office:

* **Days 1 to 30, inventory.** Pull certificate, KMS, SSH, signing and VPN data into one list, assign owners, mark every use of DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, P-256 and Ed25519, mitigate the immediate bucket first, especially old IKE groups on internet-facing gateways, and write to critical vendors asking for their post-quantum roadmap and deprecation plans, with dates.
* **Days 31 to 60, decide and test.** For each significant use, choose post-quantum or hybrid now, a P-384 or P-521 bridge with a written expiry for that decision, or documented risk acceptance with a review date. Test certificate issuance and renewal, mTLS, image signing and admission verification, and SSH and Git signing enrolment outside production, and measure how long rotation really takes.
* **Days 61 to 90, plan with money attached.** Put the migration waves into the 2027 roadmap, including client and partner compatibility, HSM and KMS upgrades, and the long tail that cannot move. Report inventory coverage, percentage of signing and key establishment on approved algorithms, oldest unrotated keys, and vendors without a dated roadmap.

Notice what is not in that list: a big bang. Teams that practise rotation and algorithm change in small waves will find 2028 boring. Teams that wait will find it expensive.

## Closing thought

I keep coming back to the same pattern on this blog. The technology exists, the guidance asks for it, and someone in the room asks whether we really need all this. With P-256 and Ed25519, the answer changed on 30 December. Not because the algorithms were declared broken, they were not. Because the people who set the transition dates looked at new mathematical findings and moved the dates closer, and a deadline turns a research topic into a planning problem.

Fun fact to close, and a small confession: I tried to do the smallest item in my own inventory first. The SSH key I use from my Omarchy machine to log in to GitHub is, of course, Ed25519. Then came the reality check. The post-quantum key I would like, `ssh-mldsa44-ed25519`, a hybrid of ML-DSA-44 and Ed25519, exists in OpenSSH 10.6, but GitHub does not accept it yet for authentication or Git signing. GitHub's post-quantum SSH today is `mlkem768x25519-sha256` key exchange, which protects the session, not the signature that proves it is me. GitHub's Git Systems team says support is tracked, wanted and a priority, with technical limitations and no date. So my tiny personal migration lands exactly on this article's point: the inventory found the item, vendor readiness decides the timing. If I rotate now, the interim step is a classical ECDSA P-384 key, which is what GitHub's own SSH guide currently generates. The hybrid post-quantum key goes in when GitHub ships it. Smallest item in the inventory, same queue as everyone else.

Update, 2 January 2027: same hybrid key, two different queues. GitLab already accepts `ssh-mldsa44-ed25519` since version 19.7, for push and pull over SSH and for commit signing, generated with OpenSSH 10.6 or later. On Self-Managed and Dedicated, administrators can forbid the key type, and it is not available in FIPS mode. GitHub is still tracking support with no date. Vendor readiness is not one date. It is a list, per vendor, which is why the inventory needs a vendor column, not just an algorithm column.

## Sources

* [USG Follow-Up Joint Statement on Post-Quantum Cryptography, ODNI, ONCD, NSA, CISA and NIST, 30 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)
* [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities, ONCD, NSA and CISA, 2 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
* [NIST, Accelerating Cryptographic Algorithm Transition, news, December 2026](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)
* [NIST, Cryptographic Algorithm Transitions, updated 30 December 2026](https://csrc.nist.gov/projects/crypto-transitions)
* [NIST, Cryptographic Algorithm Transition Timelines](https://csrc.nist.gov/projects/crypto-transitions/timelines)
* [GitHub community discussion 214623, Support for ssh-mldsa44-ed25519, with Git Systems team reply](https://github.com/orgs/community/discussions/214623)
* [OpenSSH 10.6 release notes, hybrid post-quantum ssh-mldsa44-ed25519 signature algorithm](https://www.openssh.org/txt/release-10.6)
* [GitHub Docs, Generating a new SSH key and adding it to the ssh-agent, ECDSA P-384](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [GitLab 19.7 release feature report, Post-quantum SSH keys](https://gitlab-com.gitlab.io/cs-tools/gitlab-cs-tools/what-is-new-since/?tab=features&minVersion=12_00&maxVersion=19_07)
