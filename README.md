# IAM Permissions Explorer: Associate PM assignment

Dec 15, 2026 @Harshal Pohwani

## Submission overview

This submission designs an IAM Permissions Explorer for AccuKnox: a view that helps cloud security teams find excessive or unused IAM permissions and remove them without breaking production.

| Deliverable | Where to find it |
| --- | --- |
| Problem statement and user persona | Sections 1 and 2 of this document |
| Wireframes: 3 annotated screens | Figma file (view link to be added before submission); PNG and SVG exports in the `wireframes/` folder |
| Write-up: features, prioritization, success metrics | Section 3 of this document (one page) |

The three screens follow one flow: **Overview** (where do I start?) → **Identity detail** (what does this identity actually need?) → **Fix** (change it without breaking anything).

## 1. Problem statement

Cloud security teams know their IAM is over-permissioned, but they cannot remove the excess fast enough to matter.

**The scale.** Across Microsoft's customer base, only 2% of granted cloud permissions were used in 2023, and Microsoft rated half of all granted permissions high risk ([Microsoft 2024 report, summarised by NHI Mgmt Group](https://nhimg.org/cloud-entitlement-statistics-guide)). Machines hold most of the excess: in Sonrai's data, 87% of identities with unused sensitive permissions were service accounts, pipeline roles or integrations, not people ([Sonrai Security](https://sonraisecurity.com/blog/why-92-percent-cloud-permissions-never-used/)).

**Two kinds of problem.**

- **Unused access:** permissions an identity holds but hasn't used during the observation window. Example: a role can reach 40 services but uses 3.
- **Excessive access:** permissions in use but broader than needed. Examples: `s3:*` when only `s3:GetObject` is called; `Resource: "*"` when one bucket is touched; `iam:PassRole` plus `ec2:RunInstances`, which together let an identity escalate its own privileges.

**Why it stays unfixed.** Detection is largely solved: AWS IAM Access Analyzer already flags unused roles, keys and actions and suggests tighter policies ([AWS Security Blog](https://aws.amazon.com/blogs/security/refine-unused-access-using-iam-access-analyzer-recommendations)). The gap is the last mile. Findings arrive unranked, security rarely owns the roles it wants changed, and a removal that misses an occasional job breaks production, so teams leave the risk in place ([Sonrai Security](https://sonraisecurity.com/blog/why-92-percent-cloud-permissions-never-used/)).

> **Problem statement:** Cloud security engineers can see that their IAM is over-permissioned, but they can't fix it at a pace that matters. They get long, unranked lists of findings, don't own the identities that need changing, and can't prove a removal won't break production. So findings pile up, and least privilege stays a goal on paper.

**Opportunity:** move from "show me what's unused" to "help me remove the riskiest access first, safely". AccuKnox's CIEM module already lists AWS identities, their policies and their access graph ([AccuKnox docs](https://help.accuknox.com/faqs/roadmap/)). This design adds the triage-and-fix workflow on top.

## 2. User persona

The primary user is the cloud security engineer who runs the triage, but every fix has to convince the engineer who owns the role.

**Primary: Priya, Cloud Security Engineer**

- **Context:** mid-size SaaS company, about 15 AWS accounts, thousands of identities, most of them machines. A security team of 5 to 10 people covering 11,000+ identities in one AWS organization is common ([Sonrai Security](https://sonraisecurity.com/blog/why-92-percent-cloud-permissions-never-used/)).
- **Goals:** shrink the attack surface, pass SOC 2 and ISO 27001 access reviews, and show her lead that risk is going down.
- **Pain points:** thousands of findings with no clear order; she doesn't own the roles, so every fix means persuading a dev team; no proof that a removal is safe; the same issues return next quarter.
- **Job to be done:** "When I sit down for weekly triage, I want to know which few identities to fix first and hand each owner a change they'll trust, so risk actually drops."

**Secondary: Arjun, Platform / DevOps engineer.** Owns the roles and receives fix requests. Needs a change that is ready to apply, in Terraform or JSON, and confidence that nothing will break.

**Tertiary: Security lead or CISO.** Reads trends and audit evidence. Not a daily user.

**Design principle:** built for Priya; every output must convince Arjun.

## 3. Write-up

### Proposed features

Three screens take a security engineer from a finding to a verified fix.

1. **Overview:** four clickable headline numbers; a quick-wins strip (unused roles, stale keys, unused admin) fixable in bulk; identities ranked by risk, each with plain-language reasons, owner and fix confidence.
2. **Identity detail:** granted vs used actions by service, each marked *Remove* (never used) or *Scope down* (used but too broad), plus activity, trust, reach and the policy granting the excess.
3. **Fix:** an impact summary, current vs recommended policy in JSON or Terraform, a "keep this action" option, and a Jira or Slack handoff to the owner. The next scan confirms the fix.

**The key idea is fix confidence, kept separate from risk.** It rates how safe a removal is from how long usage was observed, repeating patterns such as a monthly job, and live workload use. AWS warns that rarely run roles need extra review ([AWS Security Blog](https://aws.amazon.com/blogs/security/refine-unused-access-using-iam-access-analyzer-recommendations)).

### Prioritization

Features were ranked by three tests: does it complete the find → understand → fix loop, does it reduce the fear of breaking production, and does it run on read-only data.

| Priority | Features | Why at this priority |
| --- | --- | --- |
| P0 | Risk-ranked list with reasons; granted vs used view; recommended policy with JSON/Terraform export; fix confidence; quick-win bulk actions | The minimum find → fix loop, on read-only data. Ranking and confidence do the most to make owners act |
| P1 | Jira/Slack handoff to owner; exceptions with expiry; progress and audit report | Security rarely owns the role; accepted risk must come back for review |
| P2 | Reversible removal (park, watch, restore); Kubernetes-to-cloud identity chain; guardrail in infrastructure-as-code pull requests | High value, but needs write access or new data joins |
| Not now | Azure and GCP; just-in-time access | Prove the loop on AWS first |

### Success metrics

Success means risk removed and confirmed by the next scan, not findings shown. Targets are starting points until baseline data exists.

| Metric | Proposed target |
| --- | --- |
| **North star:** high-risk unused permissions removed | 50% fewer within 90 days |
| New accounts that export or ticket a first fix | 60% within 14 days |
| Viewed recommendations confirmed applied | 40% |
| Median days from finding to confirmed fix | Under 14 |
| **Guardrail:** fixes rolled back or causing access-denied errors | Under 2%; higher means the confidence model needs work |

## Wireframes

Three annotated screens. The numbered pink markers match the notes panel beside each screen. Editable source: the Figma file linked above; SVG sources are in `wireframes/`.

### Screen 1: Overview
![Screen 1: Overview](wireframes/01-overview.png)

### Screen 2: Identity detail
![Screen 2: Identity detail](wireframes/02-identity-detail.png)

### Screen 3: Fix permissions
![Screen 3: Fix permissions](wireframes/03-fix-permissions.png)

## Sources

- [Cloud Entitlement Statistics](https://nhimg.org/cloud-entitlement-statistics-guide), NHI Mgmt Group, summarising Microsoft's 2024 State of Multicloud Security Risk Report
- [Why 92% of Cloud Permissions Are Never Used](https://sonraisecurity.com/blog/why-92-percent-cloud-permissions-never-used/), Sonrai Security
- [Refine unused access using IAM Access Analyzer recommendations](https://aws.amazon.com/blogs/security/refine-unused-access-using-iam-access-analyzer-recommendations), AWS Security Blog
- [AccuKnox roadmap FAQ](https://help.accuknox.com/faqs/roadmap/), AccuKnox Help
