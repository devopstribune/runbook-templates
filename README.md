# Runbook Templates

Copy-paste templates for the documents on-call engineers actually write: incident runbooks, on-call handovers, postmortems, TLS expiry, CrashLoopBackOff, database failover and rollback.

## The template

Every runbook in this collection follows the same shape, so a tired engineer at 2 a.m. always knows where to look:

```markdown
# <Service> — <Failure mode>

## Trigger
What alert or symptom starts this runbook?

## Impact
Who is affected, and how badly? What is still working?

## First 5 minutes
1. Confirm the symptom (dashboard / command).
2. Check recent changes (deploys, config, certificates).
3. Decide: mitigate now or diagnose first?

## Diagnosis
Commands to run, and what each output means.

## Fix
The change to make, with the exact command or manifest.

## Verify
How you know it worked — metric, log line or user-visible check.

## Escalate
Who to page, and at what point, if the fix does not work.

## Prevention
Follow-up that stops this page happening again.
```

## Templates covered

- **Incident runbook** — the skeleton above, filled in per failure mode.
- **On-call handover** — active incidents, risky changes, expiring certificates, who is watching what.
- **Postmortem** — timeline, impact, root cause, what went well, action items with owners.
- **TLS expiry** — check days-to-expiry, renewal state and issuer health before users notice.
- **CrashLoopBackOff** — previous logs, exit codes, probes and resource limits.
- **Database failover** — promote, verify replication, repoint clients, watch error rates.
- **Rollback** — decide fast, roll back cleanly, verify, then investigate.

Worked examples live in [awesome-devops-runbooks](https://github.com/devopstribune/awesome-devops-runbooks), and the commands behind them in [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets).

## Contributing

Improved a template in a real incident? Open a pull request or start a discussion with what changed and why. Further reading: [DevOps Tribune runbooks](https://www.devopstribune.com/?utm_source=github&utm_medium=referral&utm_campaign=runbook-templates).
