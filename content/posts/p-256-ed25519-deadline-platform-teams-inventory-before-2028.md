---
title: "P-256 and Ed25519 Have a Deadline: What Platform Teams Should Inventory Before 2028"
date: 2027-01-02T08:30:00Z
tags: ["cybersecurity", "cloud-native", "supply-chain-security", "compliance"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: true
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

Happy New Year. I would have preferred to start 2027 with something lighter, but on 30 December 2026 five US agencies, ODNI, ONCD, NSA, CISA and NIST, published a follow-up joint statement on post-quantum cryptography, and this one names names. If you lead a platform or DevSecOps team, the useful question is not whether the headline sounds scary. The useful question is much more boring, and much more important: do you know where P-256 and Ed25519 live in your platform?

My short answer, before the detail: nobody has declared these algorithms broken. But they now have a deadline, and deadlines turn a research topic into a planning problem. Planning starts with an inventory.

## What changed on 30 December

The [follow-up joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) says that mathematical discoveries by US frontier SI labs have revealed novel findings that pose a risk to some traditional public key cryptography. The assessment from the [2 December 2026 joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) has not changed, but the call for accelerated post-quantum migration should now be treated with increased urgency and prioritisation.

What is new is the list. For sensitive information, the agencies advise accelerated migration away from DSA, deprecated Diffie-Hellman groups such as IKE groups 22, 23 and 24, elliptic curve pairing-based cryptography, and prime field elliptic curves other than P-384 or P-521, with ECDH P-256, ECDSA P-256 and Ed25519 given as examples. DSA, the deprecated Diffie-Hellman groups and pairing-based cryptography are described as the most vulnerable and should be mitigated immediately. Elliptic curve cryptography should be transitioned quickly, following NSA, NIST and CISA guidance.

Then NIST did the part that matters for roadmaps. Its [Cryptographic Algorithm Transitions page](https://csrc.nist.gov/projects/crypto-transitions), updated on 30 December 2026, says that elliptic curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, is deprecated now, and recommends migrating off these curves now. After 31 December 2027 those curves are disallowed, with a legacy exception for verifying signatures and recomputing keys for information that is already protected. Finite field Diffie-Hellman and MQV with FIPS 186 type parameters are disallowed now. After 31 December 2028, other quantum-vulnerable public key algorithms such as RSA and elliptic curves of P-384 and larger are deprecated, and after 31 December 2032 they are planned to be generally disallowed.

Two details in the accompanying [NIST news](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) matter for practitioners. First, these statuses and dates supersede the transition guidelines in SP 800-131A and NIST IR 8547, so older internal policies that cite those documents need updating. Second, the transition page lists each approved algorithm by parameter set and use, with the same data downloadable as JSON and CSV. That makes the deadline machine readable, which is exactly what you want feeding an inventory, a policy check or a compliance dashboard, instead of a PDF someone read once in December.

Read that again as a team lead. The first deadline is not 2035, and it is not abstract. For signing and new key establishment with P-256 or Ed25519, the compliant window closes at the end of 2027. That is one budget cycle, maybe two, and it includes vendor lead times, certificate lifetimes, client compatibility and all the systems nobody wants to touch.

## What was not said

Let me be precise, because this is where the hype starts. The 2 December statement said that, in consultation with the technology companies involved, recent SI advances did not present an immediate and widespread threat to that cryptography. The 30 December follow-up says the assessment has not changed. No agency has published an exploit, a broken key, or a claim that your Ed25519 SSH key can be recovered today.

Deprecated does not mean broken. In NIST language it means the algorithm may still be used, but it may present some level of security risk and relying parties must assess that risk carefully. Disallowed is the hard stop for applying new protection. Legacy use still allows processing what is already protected, for example verifying an old signature.

So no, do not rip out every P-256 certificate this weekend. That would create an outage in the name of security, which is a classic own goal. But also do not file this under quantum problems for the next decade. The agencies are telling us that the risk assessment moved, the standards exist, and the transition dates moved closer. NIST also says it remains confident in its post-quantum standards: ML-KEM in FIPS 203, ML-DSA in FIPS 204 and SLH-DSA in FIPS 205. The destination is named. The work is the route.

One honest caveat from my side: the statement and the NIST summary name P-256 and Ed25519 explicitly. They do not settle every question a platform team will ask, for example about every Curve25519 based key exchange in TLS, or about each library and hardware module you depend on. Do not assume either way. Put those questions to your vendors, in writing, and record the answers in the inventory I describe below.

## Where P-256 and Ed25519 actually live

This is why I think platform teams should own the first pass. Cryptography in a cloud-native platform is rarely in one place. It is spread across layers that different teams bought, built or inherited, and much of it was chosen by a default.

Start with TLS and PKI. ECDSA P-256 certificates are common at ingress, in service mesh mTLS, in internal certificate authorities and in workload identity systems. If you have never read your own certificate chain closely, my [TLS and PKI from the ground up](/posts/back-to-basics-tls-pki/) post is a decent refresher before you start counting curves. The point here is simpler: every certificate has an algorithm, an issuer, a lifetime and an owner, and automated renewal can hide all four from you until the day you need to change them.

Then look at developer and operations access. Ed25519 is the SSH key type many of us recommend, and it also appears in Git commit and tag signing. Those keys belong to people, laptops, CI runners and break-glass accounts. Rotating every human and machine identity key, with enrolment, revocation and audit intact, is an organisational task. Start counting early.

Next, the software supply chain. Image signing, attestation signing, SBOM signing and admission verification depend on signatures that must remain verifiable for as long as the artefacts matter. As with [storing, verifying and managing signed SBOMs](/posts/sbom-signed-now-what-store-verify-manage/), a signature you cannot verify in 2028 is evidence you no longer have. If you use Sigstore and cosign, or your own keys in a KMS or HSM, record which algorithm signs what, where the private key lives, and what dual signing or re-signing would look like. The legacy exception helps you verify old signatures. It does not help you create new ones with a disallowed algorithm.

Do not forget the less fashionable corners: VPN and IKE configurations with old Diffie-Hellman groups, secrets management, Kubernetes token signing and control plane certificates, database and broker TLS, backup key wrapping, firmware and device identity, internal CAs, pinned keys in clients, and partner integrations where the other side controls the timeline.

None of this requires a cryptography degree. It requires a list with owners.

## Inventory before migration

Every migration plan I have seen fail, failed for the same reason: the team started with the destination technology and discovered the estate later. With cryptography that mistake is expensive, because the estate includes things that cannot be updated quickly, or at all.

So build a cryptographic inventory first. Call it a CBOM, a cryptographic bill of materials, if the acronym helps you get budget. The name matters less than the fields. For each use, record the algorithm and parameters, the purpose (signing, key establishment, authentication, wrapping), where it runs, what data or trust it protects, whether it is internet facing, the key or certificate lifetime, the owner, the vendor or library involved, and how hard it would be to change. Add one field people forget: what breaks if the other side of the connection does not support the replacement.

You already have most of the raw material: PKI issuance logs, KMS and HSM inventories, ingress and mesh configuration, SSH and identity enrolment, CI signing configuration, admission policy, VPN configuration and asset inventory. The work is joining them up and assigning an owner to each row. That is the unglamorous evidence work that [NIS2 and DORA ask of platform teams](/posts/who-owns-nis2-dora-in-a-platform-team/): an artefact a supervisor, a customer or your board can inspect, not a slide saying we take cryptography seriously.

Prioritise using the criteria the agencies themselves give: algorithm brittleness, value of the asset, confidentiality risk for long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to attack, and time to transition. In plain language, internet-facing signing and authentication keys protecting long-lived data go first. An internal test cluster that you rebuild every week goes last, and can even be your pilot.

A word on harvest now, decrypt later, because it will come up in every board conversation. The concern is that an adversary records encrypted traffic today and decrypts it when capabilities improve. The statements do not prove that this is happening to you, and I will not pretend otherwise. But for data that must stay confidential for many years, the rational response is to shorten the exposure window where you can, especially on internet-facing key establishment. That is risk management, not panic.

## The interim step, and its limits

The statement gives an interim path: where needed, migrate to algorithms that remain approved in the revised NIST guidelines, while national security systems move to CNSA 2.0, or CNSA 1.0 until 2.0 implementations are possible. For most platform teams that means P-384 or P-521 can buy time in places where post-quantum support is not ready, because those curves stay acceptable through 2028 and are deprecated from 2029.

Be honest about what that is. P-384 is a bridge, not the destination, and two migrations mean two rounds of compatibility pain. Sometimes the bridge is still right, for example where a vendor cannot support post-quantum algorithms before a renewal forces a change. Sometimes it is better to skip it and pilot hybrid key establishment or post-quantum signatures where your stack already supports them.

This is where crypto-agility stops being a conference word. Can you change algorithms by configuration, or does it need a code release, a firmware update, a new HSM, a client upgrade and a partner negotiation? How long does a full key and certificate rotation actually take, measured, not estimated? If the honest answer is that you have never done one end to end, that is your first project, and it is valuable whatever the final algorithm choice is.

## Why this matters in Europe, even though the guidance is American

I write from Ireland, for mostly European teams, so let me address the obvious objection. This is US guidance, following Executive Order 14412 from June 2026. Why should a European platform team reorganise its 2027 roadmap around it?

Three reasons. First, the standards are global. NIST post-quantum standards, and the libraries, cloud services, browsers, operating systems and hardware modules that implement them, are the same supply chain European teams run. When NIST deprecates a curve, vendor roadmaps move, and your upgrade path moves with them.

Second, European supervisors are already on this road. In my article on the [ECB letter on AI-enabled cybersecurity threats](/posts/ecb-ai-enabled-cybersecurity-threats-letter/), I noted that the letter ends by pointing at practical quantum computing, with a separate ECB letter on post-quantum cryptography coming and a clear message that migration must start now because it needs sustained, strategic investment over years. A US deadline and a European supervisor pointing the same way is not a coincidence to ignore.

Third, evidence. NIS2 and DORA do not ask you to predict mathematics. They ask you to manage ICT risk, know your dependencies, and show your work. A cryptographic inventory with owners, priorities and dates is evidence. A shrug, followed by a rushed migration in late 2027, is also evidence, just not the kind you want to present.

## A practical 30, 60, 90 day start

You do not need a programme office to begin. You need a named owner and a quarter of steady work.

In the first 30 days, build the inventory. Pull certificate, KMS, SSH, signing and VPN data into one list, assign owners, and mark every use of DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, P-256 and Ed25519. Mitigate the immediate bucket first, especially old IKE groups on internet-facing gateways. Write to your critical vendors asking for their post-quantum roadmap and their P-256 and Ed25519 deprecation plans, with dates.

By day 60, classify and decide. For each significant use, choose one of three paths: migrate to post-quantum or hybrid now, bridge to P-384 or P-521 with a written expiry for that decision, or accept and document the risk with a review date. Test the hard parts in a non-production environment: certificate issuance and renewal, mTLS between services, image signing and admission verification, SSH and Git signing enrolment. Measure how long rotation really takes.

By day 90, turn it into a plan with money attached. Put the migration waves into the 2027 roadmap before the end of 2027 deadline becomes someone else's emergency. Include client and partner compatibility, HSM and KMS upgrades, and the long tail of devices and integrations that cannot move. Report progress the way you report any other platform risk: inventory coverage, percentage of signing and key establishment on approved algorithms, oldest unrotated keys, and vendors without a dated roadmap.

Notice what is not in that list: a big bang. Cryptography migration is a rolling change across trust boundaries. Teams that practise rotation and algorithm change in small waves will find 2028 boring. Teams that wait will find it expensive.

## Closing thought

I keep coming back to the same pattern on this blog. The technology exists, the regulation or guidance asks for it, and someone in the room asks whether we really need all this. With P-256 and Ed25519, the answer changed on 30 December. Not because the algorithms were declared broken, they were not. Because the people who set the transition dates looked at new mathematical findings and moved the dates closer.

So start 2027 with the boring, decisive move: inventory your cryptography, name the owners, and put the deadline in the roadmap while it is still a planning problem. Future you, in late 2027, will be grateful.

## Sources

* [USG Follow-Up Joint Statement on Post-Quantum Cryptography, ODNI, ONCD, NSA, CISA and NIST, 30 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)
* [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities, ONCD, NSA and CISA, 2 December 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
* [NIST, Accelerating Cryptographic Algorithm Transition, news, December 2026](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)
* [NIST, Cryptographic Algorithm Transitions, updated 30 December 2026](https://csrc.nist.gov/projects/crypto-transitions)
* [NIST, Cryptographic Algorithm Transition Timelines](https://csrc.nist.gov/projects/crypto-transitions/timelines)
