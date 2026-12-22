---
title: "Beyond the Sovereign Cloud: Do We Also Have Sovereign Software?"
date: 2026-12-22T08:30:00Z
tags: ["cloud-native", "open-source", "kubernetes", "compliance"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
description: "Beyond the sovereign cloud, do we have sovereign software? A tour of open source still controlled in Europe, from SIGHUP and Clastix to Gardener and Traefik."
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

This post is deliberately a bit campanilista, a bit hometown proud. But I want to apply a stricter test than European roots. The main tour below is limited to open-source software that is still controlled in Europe today: a European company or foundation actively stewards it, maintains it and can be hired, funded or held accountable here. Projects that were born in Europe and later moved under American corporate stewardship, or into neutral global governance, get a quick list at the end. Many of them are excellent. They are just a different category.

One disclosure before we start: I work for [**ReeVo**](https://www.reevo.it/en/), and SIGHUP is part of ReeVo. So yes, I have a dog in this fight, and I will say so plainly rather than pretend otherwise. Judge the argument on its merits.

A second note, on experience: I have not run all of these projects in production, and I have direct hands-on experience with only part of what I mention here. The rest is the result of research. I checked ownership, governance and project activity in December 2026, and every project named below was alive and releasing at that point, but inclusion is not a product test or an endorsement. Before adopting any of them, do your own evaluation, in your own environment, with your own constraints.

## First, a definition that is not a flag

European roots are not the same as European control today. Some projects were born in Europe and are now owned by American companies. Some live in the CNCF, which is vendor-neutral but not European. Some were born elsewhere and are now stewarded by European companies. If sovereignty means anything useful, it cannot be a flag on a slide, and it cannot be a birthplace either.

For me, sovereign software has four properties:

1. **You can inspect it.** Source code, build process and dependencies are visible and auditable.
2. **You can run it without permission.** No licence server, no activation key, no remote kill switch between you and your own platform.
3. **You can leave.** Open standards and portable formats mean changing supplier does not mean changing tools.
4. **Someone near you can maintain it.** Skills, maintainers, support companies and a community exist in your jurisdiction and timezone, so you are not dependent on one vendor's goodwill.

Open source gives you the first three almost by construction. The fourth is where Europe needs to invest: maintainers, companies and procurement that pays for the software it depends on. It is also the test I use below. With that caveat, here is the tour.

## Kubernetes distributions and platforms

- **[SIGHUP Distribution](https://github.com/sighupio/distribution)** (Italy, SIGHUP by ReeVo). A CNCF-certified Kubernetes distribution based purely on upstream Kubernetes, fully open source, organised as composable modules with sane defaults for the things production clusters need: networking, ingress, monitoring, logging, policy, backup. Its model is interesting for sovereignty: an "un-distribution" that relies only on open-source components and avoids vendor lock-in, so the platform you run is the platform you can read. I have also run it locally, in [an Apple Container lab on macOS](/posts/apple-container-local-kubernetes-sighup-distribution/). Disclosure again: this is my employer's project. I include it because it is exactly the kind of European, open, production-grade platform this post is about.
- **[Kubermatic KubeOne and KKP](https://www.kubermatic.com/)** (Germany, Hamburg). KubeOne is an open-source lifecycle tool that installs, upgrades and repairs highly available Kubernetes clusters on cloud, bare metal and edge infrastructure. Kubermatic Kubernetes Platform extends the idea to fleets of clusters from one control plane, with an open-source Community Edition and commercial editions around it. That open-core boundary is worth checking before you buy, as with any vendor. The important point here is that Kubermatic is a European company selling automation and support around open software, aimed at regulated industries that cannot hand everything to one hyperscaler.
- **[Gardener](https://gardener.cloud/)** (Germany, SAP and the NeoNephos Foundation). Gardener delivers fully managed Kubernetes clusters as a service on infrastructure you operate, across cloud providers, OpenStack and bare metal. It was born inside SAP to run Kubernetes at very large scale, and it is now neutrally governed under the NeoNephos Foundation, hosted by Linux Foundation Europe. That combination is rare and valuable: production-hardened software, Apache 2.0, and a European foundation as its home.

## Control planes and multi-tenancy

This is where Italy quietly punches above its weight.

- **[Kamaji](https://kamaji.clastix.io/)** (Italy, Clastix, Naples). A hosted control plane manager: instead of dedicating machines to every cluster's control plane, Kamaji runs control planes as pods inside a management cluster. That removes the "control plane tax" that makes offering many small, isolated clusters expensive, which is exactly what cloud providers, MSPs and platform teams need. Apache 2.0, open source, with one caveat worth knowing: the open-source project publishes monthly edge releases, while stable release artefacts are available on a Clastix subscription. The code is open; the stable packaging is part of their business model.
- **[Capsule](https://capsule.clastix.io/)** (Italy, Clastix, now a CNCF project). Native multi-tenancy for Kubernetes at namespace level: Capsule groups namespaces into tenants, with quotas, policies and guardrails set by administrators, while teams self-serve inside their boundaries. If Kamaji is about many clusters, Capsule is about many teams in one cluster without losing isolation. Clastix donated Capsule to the CNCF, so its governance is neutral and global, while the European company that created it remains an active part of its life. I keep it in the main tour for that reason, and I name the nuance rather than hide it.

## Node operating systems

Sovereignty goes all the way down to the node.

- **[Garden Linux](https://www.gardenlinux.org/)** (Germany, SAP). A minimal, immutable, Debian-based operating system built for Kubernetes nodes and container base images. It was created inside SAP because running Kubernetes at scale on a general-purpose distribution carried too much overhead and too much attack surface. Images are small, auditable and built to be replaced rather than repaired by hand. It is also the node operating system paired with Gardener, which makes the pair a coherent European platform story.
- **[openSUSE MicroOS](https://microos.opensuse.org/)** (Germany, openSUSE project, sponsored by SUSE). An immutable, transactional operating system for container hosts and edge systems: a read-only root filesystem, atomic updates and rollback by rebooting into a previous snapshot. It is less fashionable than some newer node images, and that is part of the point. Europe has maintained this kind of boring, critical infrastructure for a long time.

- **[NixOS](https://nixos.org/)** (Netherlands, NixOS Foundation). A declarative, reproducible operating system where the whole system configuration is code: packages, services, users and kernel parameters are defined in files, every change creates a new generation, and the previous generation remains bootable. It came out of research at Utrecht University and is stewarded by a Dutch non-profit foundation. NixOS is not a Kubernetes node image in the usual sense, and its learning curve is real. For sovereignty, though, a system you can rebuild exactly from source, under a European foundation, is a powerful idea.

## Virtualisation, bare metal and storage

This layer was missing from my first version of this tour, and it may be the most important one. After the Broadcom and VMware licensing changes, many European teams are looking for an exit. Europe has credible answers.

- **[OpenNebula](https://opennebula.io/)** (Spain, OpenNebula Systems, Madrid). An open-source cloud and edge platform for virtual machines and Kubernetes clusters, born as research at Universidad Complutense and developed commercially from Madrid since 2010. The Community Edition is Apache 2.0, with enterprise editions and support around it, so check that boundary as you would with any open-core vendor. Its natural habitat is private, hybrid and edge cloud for research institutions, telcos and hosting providers.
- **[Proxmox VE](https://www.proxmox.com/)** (Austria, Proxmox Server Solutions, Vienna). A complete virtualisation platform combining KVM virtual machines and LXC containers, clustering, high availability, backup and a web interface, licensed AGPLv3. The full feature set is in the free code; subscriptions buy a more heavily tested package repository and support. For many teams leaving VMware, this is the most direct European route, and it is developed in Vienna.
- **[metal-stack](https://metal-stack.io/)** (Germany, FI-TS and x-cellent technologies). An open-source bare-metal platform that provisions physical servers, networking and firewalls through an API, built for regulated financial institutions and used in production at large scale in German banking infrastructure. Paired with Gardener, it can deliver managed Kubernetes on your own hardware, with physical tenant separation and no hypervisor in between.
- **[DRBD and LINSTOR](https://linbit.com/)** (Austria, LINBIT, Vienna). DRBD is replicated block storage built into the Linux kernel since 2010, and LINSTOR is the orchestration layer that turns DRBD volumes into software-defined storage for Kubernetes, Proxmox, OpenNebula and OpenStack. Both are open source, from a founder-led Viennese company operating since 2001. Storage is where lock-in quietly lives, so a European open option here matters.

## Networking, edge and security

- **[Traefik](https://traefik.io/)** (France, Traefik Labs, Lyon). The cloud-native reverse proxy and ingress controller that discovers services automatically from Kubernetes, Docker and other orchestrators, with no manual configuration files to keep in sync. MIT-licensed, billions of downloads, and increasingly the default ingress choice as the old ingress-nginx era ends. A French company built one of the most deployed edge components in the ecosystem.
- **[CrowdSec](https://www.crowdsec.net/)** (France, CrowdSec SAS, Paris area). An open-source security engine that reads logs, detects attack behaviour and blocks malicious addresses, sharing signals with a community blocklist so an address hammering a server in Poland can be blocked in Portugal before it arrives. The engine is MIT-licensed and self-hostable. As with any product that also offers central services, sovereignty depends on how you deploy it: run the engine yourself, and be deliberate about which signals you share and with whom.

- **[PowerDNS](https://www.powerdns.com/)** (Netherlands, PowerDNS.COM BV, part of Open-Xchange in Germany). Authoritative DNS, recursion and dnsdist load balancing, GPLv2, run by ISPs, telcos and hosting providers at serious scale. DNS is easy to forget until it breaks or until a foreign provider becomes a problem. Europe has carrier-grade open DNS software, maintained in The Hague under a German parent company.

## Observability

Here the stricter test hurts, and it is better to say so. The cloud-native observability stack most of us run every day has deep European roots, but its best-known projects no longer sit under European control, so they appear in the quick list below. What remains in the main tour is older, less fashionable and still very European.

- **[Icinga](https://icinga.com/)** (Germany, Icinga GmbH, Nuremberg). Open-source infrastructure monitoring with a distributed architecture of masters, satellites and agents, configuration expressed as code, and a German company funding development and product management. It will not replace a modern metrics and tracing stack on its own. It does show that Europe still maintains serious monitoring software outside the hyperscaler and venture-capital model.
- **[Zabbix](https://www.zabbix.com/)** (Latvia, Zabbix SIA, Riga). Enterprise monitoring for networks, servers, cloud, containers and applications, free and open source to self-host, with paid support around it. The company is headquartered in Riga and its founder remains its owner. In a market that charges per host, per metric and per everything, a bootstrapped European company giving the software away and selling support is a sovereignty model worth noticing.

## Delivery, data and backup

- **[Forgejo](https://forgejo.org/)** (Germany, Codeberg e.V., Berlin). A self-hosted software forge: Git repositories, pull requests, issues, packages and CI, in one lightweight program you run yourself. Forgejo exists because contributors wanted community governance after the Gitea domains and trademark moved to a for-profit company. Its domains are held by Codeberg e.V., a non-profit association registered in Berlin. If your source code is the crown jewels, being able to run the forge yourself, under a European non-profit umbrella, is not a detail.
- **[Zalando Postgres Operator](https://opensource.zalando.com/postgres-operator/)** (Germany, Zalando, Berlin). An operator that runs highly available PostgreSQL clusters on Kubernetes, powered by Patroni and configured through manifests, so database provisioning fits automated delivery pipelines. It was developed at Zalando and has been used in production there for years. Data sovereignty is not only about where the database sits. It is also about whether the operator running it is open, inspectable and maintainable by people you can hire.

- **[Bareos](https://www.bareos.com/)** (Germany, Bareos GmbH and Co. KG, Cologne). Network backup, archiving and recovery for Linux, Windows and macOS, AGPLv3, maintained by a privately held Cologne company that sells subscriptions and support around it. Backup is another place where sovereignty is tested only when something has already gone wrong. Having a European open-source option, instead of only proprietary agents and foreign clouds, is worth more than it looks.

## The quick list: European roots, control elsewhere

These projects matter, and several of them run half the clusters on Earth. They simply do not pass the stricter test above, so they do not belong in the main tour.

**Born in Europe, now under American corporate stewardship:**

- **Cilium**: European eBPF and Linux kernel roots, Isovalent acquired by Cisco in 2024, project under CNCF governance.
- **Falco**: created by Italian Sysdig founder Loris Degioanni, CNCF graduated, with Sysdig as the company behind it.
- **Flatcar Container Linux**: kept alive by Kinvolk in Berlin, now a CNCF project with Microsoft stewardship.
- **Grafana**: released by Swedish developer Torkel Ödegaard, Grafana Labs now US-headquartered.
- **VictoriaMetrics**: founded in Kyiv, bootstrapped and profitable, now headquartered in the US.
- **vCluster**: German founders from the University of Mannheim, Loft Labs later moved to San Francisco.
- **crun**: written by Italian engineer Giuseppe Scrivano, in the Red Hat ecosystem.
- **cert-manager**: born at Jetstack in London, now CNCF graduated.
- **HAProxy**: created by French developer Willy Tarreau, still maintained by him, with HAProxy Technologies now headquartered in Massachusetts and a French entity in Antony.

**Born in Europe, now under neutral global governance:**

- **Prometheus**: created at SoundCloud in Berlin in 2012, CNCF graduated, the de facto metrics standard.
- **Flux**: created at Weaveworks in London, coined GitOps, CNCF graduated, and kept alive after Weaveworks shut down in 2024. That survival is the open-source argument in miniature.
- **CloudNativePG**: started by a small team in Prato, Italy, now CNCF incubating, with EDB as its primary maintainer.
- **Kairos**: an immutable edge operating system, CNCF Sandbox, created and contributed by Spectro Cloud.
- **Kubewarden**: a Kubernetes policy engine with WebAssembly policies, created by SUSE Rancher and now a vendor-neutral CNCF Sandbox project.

**The reverse case:**

- **K3s and RKE2**: created by Rancher Labs in California, owned since 2020 by SUSE, the European enterprise open-source company. European control of American-born software is sovereignty of a real kind. It is just not the story this post is telling, and SUSE's own ownership, with majority owner EQT reported to be exploring a sale, is a reminder to check the cap table as well as the licence.

None of this makes these projects bad choices. Open licences and neutral governance are real protections, and in some categories they are the best option available. But if the question is where Europe still controls the software it depends on, the answer has to distinguish between inventing something and keeping it.

## How to measure it

Sovereignty is easy to claim and harder to evidence, so it helps that measurement tools are appearing. The reference point is the European Commission's [Cloud Sovereignty Framework](https://eu-techcompass.eu/cloud-sovereignty-framework.html), published by DG DIGIT in October 2025 and used to buy cloud for the EU institutions: eight sovereignty objectives, from strategic control and jurisdiction to supply chain and technology, each graded on SEAL levels from 0, no sovereignty, to 4, full digital sovereignty. It was written for procurement, which is exactly why it is useful: it turns a slogan into criteria a buyer can score.

For discovery rather than scoring, [freendex.eu](https://www.freendex.eu/) is a small, experimental Italian catalogue of more than 200 European free and open-source alternatives to widely used proprietary tools, filterable by category, country and the product they replace. Its selection criteria are close to the definition I used above: European origin or governance, a recognised free licence, an active project, and practical relevance. Treat it as a browsing aid, not an authority, and it is a good place to start a shortlist. At country level, the [European Digital Resilience Index](https://edrix.eu/en/about) measures how much of each country's digital life runs on European providers, which is a useful reminder that sovereignty is also an outcome, not only a purchasing rule.

## So, do we have sovereign software?

Yes, more than the debate usually admits. Europe has production-grade Kubernetes distributions and platforms, hosted control planes, multi-tenancy frameworks, immutable and declarative operating systems, virtualisation, bare-metal provisioning, replicated storage, ingress, DNS, security engines, monitoring, Git forges, database operators and backup that are open source and still controlled here, by companies and foundations you can name.

What Europe does not yet have, consistently, is the industrial policy to match: procurement that values open, maintainable software; [funding for maintainers as critical infrastructure](/posts/athena-coalition-open-source-security/); and the confidence to buy from European open-source companies instead of treating them as a risk to be managed. The quick list above is the evidence. Several projects ended up American-owned not because the technology failed, but because the capital and the customers were elsewhere.

The sovereign cloud debate asks where our data lives. The sovereign software question asks who can change the rules of the stack our data lives on. On the evidence of this tour, Europe still writes and controls more of that stack than we usually admit. The task now is to keep it, fund it, and run it like we mean it.

*Disclosure: I work for [ReeVo](https://www.reevo.it/en/). SIGHUP was the company behind SIGHUP Distribution (formerly known as Fury), and is now part of ReeVo. Project descriptions, ownership and governance checked in December 2026; all three change over time, which is part of the point.*

---

## References

- [SIGHUP Distribution on GitHub](https://github.com/sighupio/distribution)
- [ReeVo open-source projects](https://www.reevo.it/en/open-source)
- [Clastix: Kamaji, Capsule and kMetal](https://clastix.io/about/)
- [Kubermatic](https://www.kubermatic.com/)
- [Gardener](https://gardener.cloud/) and [Garden Linux](https://www.gardenlinux.org/)
- [openSUSE MicroOS](https://microos.opensuse.org/)
- [NixOS](https://nixos.org/)
- [OpenNebula](https://opennebula.io/), [Proxmox](https://www.proxmox.com/), [metal-stack](https://metal-stack.io/) and [LINBIT](https://linbit.com/)
- [Traefik](https://traefik.io/), [CrowdSec](https://www.crowdsec.net/) and [PowerDNS](https://www.powerdns.com/)
- [Icinga](https://icinga.com/) and [Zabbix](https://www.zabbix.com/)
- [Forgejo](https://forgejo.org/), [Zalando Postgres Operator](https://opensource.zalando.com/postgres-operator/) and [Bareos](https://www.bareos.com/)
- [EU Cloud Sovereignty Framework and SEAL levels](https://eu-techcompass.eu/cloud-sovereignty-framework.html)
- [freendex.eu](https://www.freendex.eu/)
- [European Digital Resilience Index](https://edrix.eu/en/about)
