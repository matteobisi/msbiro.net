---
title: "HashiCorp CI Compromise: Signing Keys, Two Bots, and What Terraform Users Should Do"
date: 2026-12-08T15:30:00Z
tags: ["supply-chain-security", "cybersecurity", "devsecops", "terraform", "vault", "code-signing"]
author: "Matteo Bisi"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
description: "HashiCorp paused new releases after malicious activity in its CI systems. What the public record actually shows, what it does not, and the checks worth running this week."
keywords: [
  "HCSEC-2026-64", "HashiCorp CI compromise", "HashiCorp security update",
  "Terraform provider supply chain", "code signing credentials", "Signore signing service",
  "HashiCorp Vault incident", "GitHub Actions credential theft", "dependency lock file",
  "HashiCorp pause automated upgrades"
]
canonicalURL: "https://www.msbiro.net/posts/hashicorp-ci-compromise-what-to-do/"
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
    alt: "HashiCorp CI systems compromised in December 2026"
    caption: "The build pipeline is the product."
    relative: false
    hidden: true
editPost:
    URL: "https://github.com/matteobisi/msbiro.net/tree/main/content"
    Text: "Suggest Changes"
    appendFilePath: true
---

On 5 December 2026 HashiCorp identified malicious activity in its continuous integration systems and started an investigation. Two days later it published [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) and, as a precaution, restricted new software releases while it rotates potentially affected signing credentials.

That is a heavy lever for a company whose products sit under most of the cloud native stack. Terraform provisions the infrastructure, Vault holds the secrets, and the providers people pull every day come from a registry HashiCorp signs. When the pipeline that signs those artefacts is in question, every `terraform init` in every pipeline is a small act of faith.

What follows is what the public record actually supports, where the gaps are, and the checks I would run this week. It is not a breach post mortem, because the company has not published one yet.

---

## What HashiCorp has confirmed

The official bulletin is short and carefully worded. The confirmed points:

- Malicious activity was identified in CI systems on 5 December 2026, and containment steps were taken.
- The investigation covers possible unauthorized access to credentials used in building, signing, and distributing software, plus any impact on published releases.
- **No evidence, so far, that published community or enterprise releases were compromised.**
- New releases are restricted until validation and credential rotation are complete.
- Affected credentials are being identified and rotated.

The bulletin also ships five indicators and four precautions. Both lists are worth copying into a ticket rather than a browser bookmark:

| Type | Indicator |
| :--- | :--- |
| IP | `154.192.25[.]245` |
| IP | `32.197.127[.]15` |
| IP | `84.75.40[.]249` |
| Domain | `euploading[.]com` |
| Domain | `app.lhr[.]life` |

The precautions: review activity logs for those indicators, pin Terraform dependencies with lock files, take providers only from official channels such as the Terraform Registry, and temporarily avoid automated upgrades of Terraform, providers, and other HashiCorp software.

Note the shape of that advice. It is defensive and it buys time. It is not an all clear, and it does not tell you whether your specific version is safe. It tells you to stop adding new inputs to a pipeline whose trust chain is under review.

---

## What the researchers reconstructed

The Hacker News [published a detailed account](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html) drawing on Aikido Security, SafeDep, and StepSecurity, all working from public GitHub records. The picture that emerges is more interesting than a generic "CI was hacked" story, because the attack used the company's own automation.

Two automation accounts, `hc-github-team-secure-vault-core` and `hashibot-web`, pushed branches into 12 GitHub repositories, including Vault, Packer, and the Terraform providers for AWS, Google Cloud, and Azure. Those branches carried workflow and test code designed to read repository secrets and either send them out or write them into workflow artifacts and job logs.

The key numbers, all from public records:

- About six hours of activity on Saturday.
- 25 malicious files across 29 commits, tied to more than 80 workflow runs.
- Secrets reached attacker controlled servers from four repositories: `vault`, `terraform-provider-azurerm`, `go-discover`, and `enos`.
- Nothing was merged. Three pull requests were closed unmerged, and the bots deleted the branches within minutes.
- GitHub blocked several runs and flagged the most obvious secret stealing pattern. The attacker changed technique six times in roughly 80 minutes, adapting within about two minutes of each block.
- A check of 30 GitHub Actions repositories found no tag pushes, no tag moves, and no new releases during the window.

The detail that should make platform teams sit up is what landed in the artifacts. A malicious job in the Google Cloud provider repository wrote release and signing material into downloadable workflow artifacts, including client credentials for the `Signore` signing service, production and staging release keys, and a token used to sync providers to the Terraform Registry.

That is not a random secret sweep. That is the set of credentials that turns a repository into a trusted distribution channel.

---

## The part that is still unknown, and why it matters

Three questions remain open, and the public record cannot answer them:

**Who downloaded the artifacts.** The artifacts have expired, and GitHub does not expose download history for them. So misuse cannot be ruled out from the outside, and it also cannot be confirmed. Only internal logs can settle it, which is exactly what HashiCorp says it is doing.

**How the two bot accounts were taken over.** Nothing in the researchers' public record reviews explains initial access. Automation accounts are attractive because they usually carry long lived tokens and broad write scope, and are rarely the thing a security team watches at 02:00.

**Whether anything reached private repositories.** One attack wave referenced a branch in the private `vault-enterprise` repository and the run failed instantly. Either the attacker created that branch or expected to be able to. Public data cannot distinguish the two, which is a good reminder that private repository names are not secrets, only their contents are.

Also worth stating plainly, because it gets lost in the noise: **none of the exposed credentials belong to customers.** They are HashiCorp CI environment credentials. Nothing in the public findings involves the secrets an organization stores in its own Vault servers. If you run Vault, this incident does not mean your data was read. It means the supply chain that delivers your upgrades is being audited.

---

## A lock file protects what you already trust

The bulletin's Terraform advice deserves a paragraph of its own, because it is easy to follow mechanically and misunderstand structurally.

A dependency lock file records checksums for each selected provider version. Terraform refuses to install a package that does not match a recorded checksum. So a lock file pins the exact artefacts your team has already validated and run in production. That is real protection against a provider being swapped under you.

What it does not do is establish trust in something new. When you upgrade a provider, Terraform records fresh checksums for the new version. If that version was signed with a key an attacker had touched, the checksum you just recorded is a faithful hash of a poisoned artefact. The lock file becomes a receipt for the wrong thing.

So the correct reading of the advice is: **freeze now, and treat every new provider version pulled during the investigation window as unverified until HashiCorp says otherwise.** That is a difference between "my lock file prevents this" and "my lock file prevents silent drift while I wait".

---

## What I would do this week

Ordered by how much it reduces risk per hour of work. None of this requires touching production.

**1. Stop automated upgrades of HashiCorp tooling.** Renovate, Dependabot, and any internal bot that bumps Terraform, providers, or Vault versions. This is the bulletin's own recommendation and the cheapest action available. Unpause after HashiCorp closes the investigation, not after the first quiet day.

**2. Commit your lock files, and check they exist in every workspace.** `terraform providers lock` across your target platforms, committed to the repository. If a team is running `terraform init -upgrade` in CI without a committed lock file, that pipeline is accepting whatever the registry returns that morning.

**3. Review CI and registry egress logs for the five indicators.** Egress logs from build runners and artifact repositories are the realistic place to see `154.192.25[.]245`, `32.197.127[.]15`, `84.75.40[.]249`, `euploading[.]com`, or `app.lhr[.]life`. Most teams will not have this retention; note the gap and fix it separately, because it will be needed for the next incident too.

**4. Verify what you are actually running.** For provider versions deployed in the last two weeks, compare the artefact against the registry checksums and, where you have them, against your own attestations. If you have no mechanism for that, you have just measured your provenance maturity, which is useful even when the answer is uncomfortable.

**5. Inventory your Vault and Terraform integration tokens.** Not because they were exposed in this incident, but because a supply chain scare is the moment to find the tokens with `root` policy and the CI jobs holding them. Rotate anything that has never been rotated, starting with the ones scoped wider than their job needs.

**6. Add a review gate for bot-authored pull requests.** The attackers used legitimate automation identities, which is why the activity looked normal for hours. A rule that flags PRs from automation accounts touching workflow files and requiring human approval on them would have caught this pattern earlier, at HashiCorp, and would catch the next one at your company.

---

## The uncomfortable lesson: "nothing merged" is not "nothing happened"

The reassuring line in every write-up of this incident is that nothing was merged, no tags moved, and no releases were published. All of that appears true, and it matters. The pipeline holds.

But the credentials in those artifacts did not care whether a pull request was merged. Once written into a downloadable artifact, a signing key serves whoever downloads it. The merge gate protected the default branch. It did not protect the release signing path, because that path was reachable from a workflow run in a feature branch.

That is the architectural point worth taking away. Most teams model CI security as protection of `main`. The real trust boundary is broader: every workflow that any branch can trigger, every secret that workflow can read, and every artifact it can write. Branch protection is necessary and it is not the control that was tested here.

HashiCorp has been in this position before. In 2021 the Codecov compromise exposed the GPG key that signed its checksum files, and the key was rotated with no evidence of misuse found. Different entry point, same asset class: the signing identity is the crown jewel, and it usually lives in a pipeline rather than a vault.

---

## What to watch for next

Two things are worth monitoring rather than guessing about.

First, the HashiCorp bulletin itself. It is the only authoritative source on which credentials were rotated and whether the assessment on published releases changes. Treat researcher write ups as excellent reconstruction, and treat the vendor statement as the only place where "we rotated X on date Y" will appear.

Second, whether any of the exposed material gets used. SafeDep's position is that only HashiCorp's internal logs can answer it. If a stale token was used to publish, the Terraform Registry would be the place it surfaces, and that is the scenario the release restriction exists to prevent.

Until then the honest summary is this: no evidence of compromised releases, a serious compromise of the machinery that produces them, and a set of precautions that cost almost nothing to follow.

Pin the versions. Pause the upgrades. Read the logs. The rest is HashiCorp's investigation to finish.

---

*Sources: [HCSEC-2026-64, HashiCorp security bulletin](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844), 7 December 2026; [The Hacker News, "HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack"](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html), 8 December 2026, citing Aikido Security, SafeDep, and StepSecurity analyses.*
