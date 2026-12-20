---
title: "Beyond the Sovereign Cloud: Do We Also Have Sovereign Software?"
date: 2026-12-22T08:30:00Z
tags: ["cloud-native", "open-source", "kubernetes", "compliance"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: false
description: "Beyond the sovereign cloud, do we have sovereign software? A tour of European cloud-native open source, from SIGHUP and Clastix to Prometheus and Flux."
canonicalURL: "https://www.msbiro.net/posts/beyond-sovereign-cloud-sovereign-software/"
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
    alt: "European cloud-native open source software and sovereign cloud"
    caption: "Beyond the sovereign cloud: sovereign software"
    relative: false
    hidden: true
editPost:
    URL: "https://github.com/matteobisi/msbiro.net/tree/main/content"
    Text: "Suggest Changes"
    appendFilePath: true
---

Europe has learned to talk about the sovereign cloud. We ask where the data centre is, which jurisdiction applies, who operates the platform, and whether a foreign law can reach the data anyway. Those are the right questions, and they sit next to the ownership question I raised for [NIS2 and DORA in platform teams](/posts/who-owns-nis2-dora-in-a-platform-team/): who owns the artefact, and who can change it? They are not the only questions.

Here is the one I keep coming back to: **beyond the sovereign cloud, do we also have sovereign software?**

A European data centre running closed software, controlled by a vendor elsewhere, with licences, roadmaps and end-of-life decisions made elsewhere, is only partly sovereign. The building is ours. The stack is rented. On the other hand, open-source software that European teams can inspect, run, support, fork and, if necessary, maintain without permission is a different kind of asset. It does not solve every sovereignty problem, but it changes who holds the keys.

This post is deliberately a bit campanilista, a bit hometown proud. I want to highlight cloud-native open-source software with real European roots: large and established projects, and smaller emerging ones. Two or three per category, with a short description of each. Not a complete catalogue, and not a purity test.

One disclosure before we start: I work for **ReeVo**, and SIGHUP is part of ReeVo. So yes, I have a dog in this fight, and I will say so plainly rather than pretend otherwise. Judge the argument on its merits.

## First, a definition that is not a flag

European roots are not the same as European control today. Some projects below were born in Europe and are now owned by American companies. Some were born elsewhere and are now stewarded by European companies. Some live in the CNCF, which is vendor-neutral but not European. If sovereignty means anything useful, it cannot be a flag on a slide.

For me, sovereign software has four properties:

1. **You can inspect it.** Source code, build process and dependencies are visible and auditable.
2. **You can run it without permission.** No licence server, no activation key, no remote kill switch between you and your own platform.
3. **You can leave.** Open standards and portable formats mean changing supplier does not mean changing tools.
4. **Someone near you can maintain it.** Skills, maintainers, support companies and a community exist in your jurisdiction and timezone, so you are not dependent on one vendor's goodwill.

Open source gives you the first three almost by construction. The fourth is where Europe needs to invest: maintainers, companies and procurement that pays for the software it depends on. With that caveat, here is the tour.

## Kubernetes distributions and platforms

- **[SIGHUP Distribution](https://github.com/sighupio/distribution)** (Italy, SIGHUP by ReeVo). A CNCF-certified Kubernetes distribution based purely on upstream Kubernetes, fully open source, organised as composable modules with sane defaults for the things production clusters need: networking, ingress, monitoring, logging, policy, backup. Its model is interesting for sovereignty: an "un-distribution" that relies only on open-source components and avoids vendor lock-in, so the platform you run is the platform you can read. I have also run it locally, in [an Apple Container lab on macOS](/posts/apple-container-local-kubernetes-sighup-distribution/). Disclosure again: this is my employer's project. I include it because it is exactly the kind of European, open, production-grade platform this post is about.
- **[Kubermatic KubeOne and KKP](https://www.kubermatic.com/)** (Germany, Hamburg). KubeOne is an open-source lifecycle tool that installs, upgrades and repairs highly available Kubernetes clusters on cloud, bare metal and edge infrastructure. Kubermatic Kubernetes Platform extends the idea to fleets of clusters from one control plane, with an open-source Community Edition. Kubermatic is a good example of a European company selling automation and support around open core software, aimed at regulated industries that cannot hand everything to one hyperscaler.
- **[K3s and RKE2](https://k3s.io/)** (SUSE, Germany, with American roots). Honesty matters here: K3s and RKE2 were created by Rancher Labs in California. Since 2020 they belong to SUSE, the German enterprise open-source company. K3s is the lightweight, single-binary distribution that conquered the edge; RKE2 is its hardened sibling for production and compliance-heavy environments. European ownership of globally important open-source distributions is sovereignty of a real kind, even when the birthplace was elsewhere.

## Control planes and multi-tenancy

This is where Italy quietly punches above its weight.

- **[Kamaji](https://kamaji.clastix.io/)** (Italy, Clastix, Naples). A hosted control plane manager: instead of dedicating machines to every cluster's control plane, Kamaji runs control planes as pods inside a management cluster. That removes the "control plane tax" that makes offering many small, isolated clusters expensive, which is exactly what cloud providers, MSPs and platform teams need. Apache 2.0, open source.
- **[Capsule](https://capsule.clastix.io/)** (Italy, Clastix, now a CNCF project). Native multi-tenancy for Kubernetes at namespace level: Capsule groups namespaces into tenants, with quotas, policies and guardrails set by administrators, while teams self-serve inside their boundaries. If Kamaji is about many clusters, Capsule is about many teams in one cluster without losing isolation. Clastix donated Capsule to the CNCF, which is the healthy pattern: European company, global neutral governance.
- **[vCluster](https://www.vcluster.com/)** (German founders, Loft Labs). Virtual Kubernetes clusters running inside namespaces of a host cluster, certified conformant, so each team or workload gets something that behaves like its own cluster at a fraction of the cost. The founders met at the University of Mannheim; the company later moved to San Francisco, which again shows why "European" needs nuance. The software is open source and the idea, virtualising the cluster abstraction itself, came from European engineers.

## Runtimes and node operating systems

Sovereignty goes all the way down to the node.

- **[crun](https://github.com/containers/crun)** (Italy, Giuseppe Scrivano at Red Hat). A fast, low-memory OCI container runtime written in C, used by default with Podman and CRI-O in much of the Red Hat ecosystem. It is the unglamorous layer that actually starts your containers, and it was born as one Italian engineer's holiday project to prove a C runtime could beat the Go reference implementation on footprint and startup time. It did.
- **[Kairos](https://kairos.io/)** (openSUSE and SUSE ecosystem). A meta-distribution that turns a Linux distribution of your choice into an immutable, OCI-based operating system image for Kubernetes nodes, with atomic upgrades and optional TPM-backed encryption. For edge and bare-metal sovereignty, immutable nodes you can rebuild from source are a strong primitive.
- **[Flatcar Container Linux](https://www.flatcar.org/)** (Germany, Kinvolk, Berlin; now a CNCF project under Microsoft stewardship). The community successor to CoreOS Container Linux: immutable, auto-updating, minimal. Kinvolk kept it alive when the original was sunsetted, which is precisely the maintenance capacity Europe needs more of. That it now sits in the CNCF with Microsoft involved is a reminder that stewardship changes; the open licence is what lets the community survive those changes.

## Networking, edge and runtime security

- **[Cilium](https://cilium.io/)** (European kernel roots, now Cisco). Cilium brought eBPF to Kubernetes networking: identity-aware network policy, kube-proxy replacement, load balancing, encryption and observability, all in the kernel. Its creators include Linux kernel developers such as Thomas Graf and Daniel Borkmann, and it became the first networking project to graduate in the CNCF. Isovalent, the company behind it, was acquired by Cisco in 2024. The project remains open source under CNCF governance, and hyperscalers run it as their dataplane. European invention, global adoption, American owner: sovereignty here rests on the licence and governance, not the cap table.
- **[Traefik](https://traefik.io/)** (France, Traefik Labs, Lyon). The cloud-native reverse proxy and ingress controller that discovers services automatically from Kubernetes, Docker and other orchestrators, with no manual configuration files to keep in sync. MIT-licensed, billions of downloads, and increasingly the default ingress choice as the old ingress-nginx era ends. A French company built one of the most deployed edge components in the ecosystem.
- **[Falco](https://falco.org/)** (Italian founder, Sysdig; CNCF graduated). Runtime threat detection for containers and Kubernetes, watching system calls and kernel events for behaviour that should not happen: a shell in a production container, a sensitive file read, an unexpected network connection. Falco was created by Loris Degioanni, the Italian co-creator of Wireshark, who founded Sysdig. If you run European infrastructure, the tool watching it at kernel level has Italian DNA. I will also give an honourable mention to **cert-manager**, born at Jetstack in London and now CNCF graduated, which automates TLS certificate issuance and renewal in Kubernetes and quietly secures half the clusters on Earth.

## Observability

Europe did not just adopt cloud-native observability. In large part, Europe invented it.

- **[Prometheus](https://prometheus.io/)** (Berlin, SoundCloud; CNCF graduated). Created in 2012 by engineers at SoundCloud in Berlin who needed monitoring for hundreds of microservices, Prometheus became the second CNCF project after Kubernetes and the de facto standard for metrics, alerting and PromQL. When a hyperscaler sells you "managed Prometheus", it is selling you a European-born open-source standard back as a service.
- **[Grafana](https://grafana.com/)** (Sweden, Torkel Ödegaard). Released in 2014 by a Swedish developer who forked Kibana over Christmas to visualise time-series data properly, Grafana became the dashboard layer of the cloud-native world, with Loki, Tempo and Mimir behind it. Grafana Labs is now a large, US-headquartered company, and the licence moved to AGPLv3 in 2021. The origin story is still a reminder of how much of this stack started as European open source.
- **[VictoriaMetrics](https://victoriametrics.com/)** (Kyiv, Ukraine). A fast, resource-efficient time-series database and monitoring stack, Prometheus-compatible, bootstrapped and profitable without venture capital. Founded in Kyiv in 2018, now globally distributed. In a post about European software sovereignty, a Ukrainian team building world-class open-source infrastructure, under conditions none of us would choose, deserves its place.

## Delivery and data

- **[Flux](https://fluxcd.io/)** (London, Weaveworks; CNCF graduated). The project that gave the industry the word GitOps: controllers in the cluster continuously reconcile its state towards what is declared in Git or OCI artifacts. Weaveworks, the London company that created Flux, shut down in 2024, and Flux kept going under CNCF governance with new maintainers. That survival is the sovereignty argument in miniature: when the company died, the software did not, because nobody needed permission to keep it alive.
- **[CloudNativePG](https://cloudnative-pg.io/)** (Prato, Italy; CNCF incubating). An operator that manages the full lifecycle of highly available PostgreSQL clusters on Kubernetes: replication, backup, recovery, upgrades, declaratively. It started in 2019 as, in its maintainers' words, a crazy idea from a small team in Prato, and it has become a standard way to run Postgres in production, including in large European banks. Data sovereignty is not only about where the database sits. It is also about whether the operator running it is open, inspectable and maintainable by people you can hire.

## How to measure it

Sovereignty is easy to claim and harder to evidence, so it helps that measurement tools are appearing. The reference point is the European Commission's [Cloud Sovereignty Framework](https://eu-techcompass.eu/cloud-sovereignty-framework.html), published by DG DIGIT in October 2025 and used to buy cloud for the EU institutions: eight sovereignty objectives, from strategic control and jurisdiction to supply chain and technology, each graded on SEAL levels from 0, no sovereignty, to 4, full digital sovereignty. It was written for procurement, which is exactly why it is useful: it turns a slogan into criteria a buyer can score.

For a practical, product-level view, [EU Sovereignty Score](https://eusovereigntyscore.eu/en) rates more than 10,200 software products and services across 113 categories, scoring each from 0 to 100 on jurisdiction, data residency, key management, lock-in and source code, with the evidence and sources behind every score and European alternatives for each vendor. Checking a vendor is free. It is independent, says scores cannot be bought, and follows ownership chains to ultimate control rather than stopping at the head office. Clastix Capsule, mentioned above, sits in its catalogue at 96 out of 100, which tells you both that the tool rewards open, self-hostable European software and that my hometown pride has some data behind it.

For discovery rather than scoring, [freendex.eu](https://www.freendex.eu/) is a small, experimental Italian catalogue of more than 200 European free and open-source alternatives to widely used proprietary tools, filterable by category, country and the product they replace. Its selection criteria are close to the definition I used above: European origin or governance, a recognised free licence, an active project, and practical relevance. Treat it as a browsing aid, not an authority, and it is a good place to start a shortlist. At country level, the [European Digital Resilience Index](https://edrix.eu/en/about) measures how much of each country's digital life runs on European providers, which is a useful reminder that sovereignty is also an outcome, not only a purchasing rule.

## So, do we have sovereign software?

Yes, more than the debate usually admits. Europe has production-grade Kubernetes distributions, hosted control planes, multi-tenancy frameworks, container runtimes, immutable node operating systems, eBPF networking, ingress, runtime security, metrics, dashboards, GitOps and database operators, much of it open source, much of it born here, some of it world-leading.

What Europe does not yet have, consistently, is the industrial policy to match: procurement that values open, maintainable software; [funding for maintainers as critical infrastructure](/posts/athena-coalition-open-source-security/); and the confidence to buy from European open-source companies instead of treating them as a risk to be managed. Several projects above ended up American-owned not because the technology failed, but because the capital and the customers were elsewhere.

The sovereign cloud debate asks where our data lives. The sovereign software question asks who can change the rules of the stack our data lives on. On the evidence of this tour, Europe already writes much of that stack. The task now is to keep it, fund it, and run it like we mean it.

*Disclosure: I work for ReeVo. SIGHUP, the company behind SIGHUP Distribution, is part of ReeVo. Project descriptions and company details checked in December 2026; ownership and governance in open source change over time, which is part of the point.*

---

## References

- [SIGHUP Distribution on GitHub](https://github.com/sighupio/distribution)
- [ReeVo open-source projects](https://www.reevo.it/en/open-source)
- [Clastix: Kamaji, Capsule and kMetal](https://clastix.io/about/)
- [Kubermatic](https://www.kubermatic.com/)
- [K3s](https://k3s.io/) and [RKE2](https://docs.rke2.io/)
- [Cilium](https://cilium.io/) and [Traefik](https://traefik.io/)
- [Falco](https://falco.org/)
- [Prometheus](https://prometheus.io/), [Grafana](https://grafana.com/) and [VictoriaMetrics](https://victoriametrics.com/)
- [Flux](https://fluxcd.io/)
- [CloudNativePG becomes a CNCF Incubating Project](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/)
- [EU Cloud Sovereignty Framework and SEAL levels](https://eu-techcompass.eu/cloud-sovereignty-framework.html)
- [EU Sovereignty Score](https://eusovereigntyscore.eu/en)
- [freendex.eu](https://www.freendex.eu/)
- [European Digital Resilience Index](https://edrix.eu/en/about)
