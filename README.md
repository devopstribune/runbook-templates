<div align="center">

# 🧩 Runbook Templates

**Copy-paste templates for incidents, handovers, postmortems and rollbacks.**

[![Stars](https://img.shields.io/github/stars/devopstribune/runbook-templates?style=for-the-badge)](https://github.com/devopstribune/runbook-templates/stargazers)
[![Forks](https://img.shields.io/github/forks/devopstribune/runbook-templates?style=for-the-badge)](https://github.com/devopstribune/runbook-templates/forks)
[![Issues](https://img.shields.io/github/issues/devopstribune/runbook-templates?style=for-the-badge)](https://github.com/devopstribune/runbook-templates/issues)
[![Last commit](https://img.shields.io/github/last-commit/devopstribune/runbook-templates?style=for-the-badge)](https://github.com/devopstribune/runbook-templates/commits/main)
[![DevOps Tribune](https://img.shields.io/badge/DevOps%20Tribune-read%20more-blue?style=for-the-badge)](https://www.devopstribune.com/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates)

[🚀 Quick Start](#quick-start) · [🧩 Templates](#templates) · [🔥 Trending](#trending-on-devops-tribune) · [💬 Discussions](https://github.com/devopstribune/runbook-templates/discussions) · [⭐ Star](https://github.com/devopstribune/runbook-templates)

[![Watch: DevOps Tribune Is Live](https://img.youtube.com/vi/TkOe-j00IiY/maxresdefault.jpg)](https://youtu.be/TkOe-j00IiY)<br>▶️ **Watch:** [DevOps Tribune Is Live: 144 Kubernetes, SRE & Platform Engineering Runbooks](https://youtu.be/TkOe-j00IiY)

</div>

## Table of Contents

- [Quick Start](#quick-start)
- [Templates](#templates)
- [The Runbook Skeleton](#the-runbook-skeleton)
- [Handover Checklist](#handover-checklist)
- [Trending on DevOps Tribune](#trending-on-devops-tribune)
- [Official Docs](#official-docs)
- [Explore the Pack](#explore-the-pack)

## Quick Start

```bash
git clone https://github.com/devopstribune/runbook-templates.git
cd runbook-templates
```

Pick a template below, copy it into your wiki or repo, and fill in the blanks during a calm afternoon — not during the incident.

## Templates

| Template | Use it when | Time to fill |
|---|---|---|
| Incident runbook | An alert fires | 15 min |
| On-call handover | Shift changes | 5 min |
| Postmortem | Incident is resolved | 30 min |
| TLS expiry | Certificate under 30 days | 10 min |
| CrashLoopBackOff | Pods restarting | 10 min |
| Database failover | Primary is unhealthy | 20 min |
| Rollback | A deploy went wrong | 5 min |

## The Runbook Skeleton

<details open>
<summary><b>📋 Copy this skeleton</b></summary>

```markdown
# <Service> — <Failure mode>

## Trigger
What alert or symptom starts this runbook?

## Impact
Who is affected, and how badly? What still works?

## First 5 minutes
1. Confirm the symptom (dashboard / command).
2. Check recent deploys, config and certificates.
3. Mitigate now, or diagnose first?

## Diagnosis
Commands to run, and what each output means.

## Fix
The exact command or manifest change.

## Verify
Metric, log line or user-visible check that proves recovery.

## Escalate
Who to page, and at what point.

## Prevention
Follow-up that stops this page happening again.
```

</details>

<details>
<summary><b>📝 Postmortem — expand outline</b></summary>

- **Summary:** one paragraph, no blame
- **Timeline:** detection → mitigation → resolution, with timestamps
- **Impact:** users, duration, error budget burned
- **Root cause:** the mechanism, not the person
- **Action items:** owner + date for every item

</details>

<details>
<summary><b>🔁 Rollback — expand decision guide</b></summary>

```bash
kubectl rollout history deployment/<app> -n <ns>
kubectl rollout undo deployment/<app> -n <ns>
kubectl rollout status deployment/<app> -n <ns>
```

Roll back first, investigate second — users do not care whose fault it was.

</details>

## Handover Checklist

- [ ] Active incidents and current status
- [ ] Risky deploys or changes in flight
- [ ] Certificates expiring in the next 30 days
- [ ] Alerts expected to fire (and which to ignore)
- [ ] Who is secondary on-call

## Trending on DevOps Tribune

| Article | Pair it with |
|---|---|
| [CrashLoopBackOff troubleshooting](https://www.devopstribune.com/articles/kubernetes-crashloopbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates) | CrashLoopBackOff template |
| [ImagePullBackOff troubleshooting](https://www.devopstribune.com/articles/kubernetes-imagepullbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates) | Incident runbook |
| [Golden Signals, RED and USE](https://www.devopstribune.com/articles/golden-signals-red-use-method/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates) | Postmortem impact section |
| [Postgres on Kubernetes with CloudNativePG](https://www.devopstribune.com/articles/postgres-on-kubernetes-cloudnativepg/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates) | Database failover template |

## Official Docs

- [Google SRE Workbook — incident response](https://sre.google/workbook/incident-response/) — roles and coordination
- [Kubernetes deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — rollout and rollback semantics
- [GitHub Discussions](https://docs.github.com/en/discussions) — ask questions in the open

## Explore the Pack

| Repository | Use it for |
|---|---|
| [awesome-devops-runbooks](https://github.com/devopstribune/awesome-devops-runbooks) | Worked runbook examples |
| [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets) | Commands by symptom |
| [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) | TLS expiry prevention |
| [dt-cli-docs](https://github.com/devopstribune/dt-cli-docs) | CLI documentation |

---

⭐ **Saved you time on-call? [Star the repo](https://github.com/devopstribune/runbook-templates).** 💬 Share your variant in [Discussions](https://github.com/devopstribune/runbook-templates/discussions) or open an [Issue](https://github.com/devopstribune/runbook-templates/issues).
