# Steve Marshall

**Director, Cloud & Product Operations at Progress Software** · Madison, Wisconsin

I lead global cloud and product operations across multiple SaaS products. In more than 18 years of software support and operations, I’ve built a global incident response team, introduced production readiness standards, and worked with engineering and security leaders to make compliance part of everyday operations.

I started in technical support and managed file transfer. That experience still shapes how I measure reliability. A dashboard can be green while a customer is still waiting for a critical file.

**Can the customer complete the transfer?** That’s the question I ask during an incident and the test I want recovery automation to pass.

## What I’ve built and led

- **Global incident response.** I built a team providing 24/7 coverage across time zones and led responses to major production and security incidents. I expect every handoff to cover customer impact, actions already taken, and who owns the next decision.
- **Production readiness.** I introduced service-level objectives, runbooks, and readiness reviews across SaaS teams. When several teams repeat the same manual checks, I look for ways to build those checks into a shared deployment workflow.
- **Cloud cost management.** I’ve led efforts to reduce cloud spending across SaaS environments. I evaluate savings alongside the capacity we need at peak demand and the resources we’ll need during a failure.

## Observability & service reliability

A transfer service can accept every upload while a queue quietly backs up. The API looks healthy, but files arrive late. That’s why I start with the customer’s deadline and work backward.

- **Measure the outcome.** Use the percentage of transfers delivered intact and on time as a service-level indicator (SLI). Track p95 and p99 delivery times to see delays that averages can hide.
- **Page on customer impact.** Set a service-level objective (SLO) for on-time delivery. Alert the on-call engineer when failures are consuming the error budget fast enough to require action.
- **Find the delay.** Correlate queue age, distributed traces, structured logs, and deployment events to distinguish time spent waiting from time spent processing or retrying.
- **Verify recovery.** Send a synthetic transfer through the full workflow and check that the backlog is draining. A fresh test can pass while older customer files are still stuck.

## Security, compliance & cloud governance

I’ve worked with engineering and security teams to translate **PCI DSS, SOC 2, and HIPAA** requirements into operational practices. My broader experience includes **GDPR, ISO/IEC 27701, and GovRAMP**.

For each control, I want the team to know who owns it, how to test it, and where to find the evidence. One way I evaluate a release process is to pick a production change and ask whether we can trace it from the reviewed commit to the running service. That trail should also show who approved any exception and when it expires.

## AI, SRE bots & self-healing systems

Consider a release that causes file transfers to fail. An SRE bot could compare error rates across versions, identify the failing step in a trace, and link the engineer to the relevant logs. If the previous version is also failing, that’s a clue to investigate a shared dependency before rolling back.

Here’s how I’d divide responsibility during recovery.

| Role | Responsibility |
| --- | --- |
| **AI-assisted SRE bot** | Summarize customer impact, rank likely causes, and link each hypothesis to evidence. |
| **Recovery controller** | Check the proposed action against policy, enforce retry limits, and record the outcome. |
| **On-call engineer** | Decide how to proceed when evidence conflicts, recovery fails, or customer data is at risk. |

## Continuous compliance & policy as code

I’m exploring how to apply the same controls to routine deployments and emergency recovery. A rollback is a production change, even when a bot initiates it.

- **Before a change**, check infrastructure code for excessive permissions and require approval for exceptions.
- **During recovery**, restrict the controller to preapproved actions and stop if it can’t verify that the change is safe to reverse.
- **After recovery**, retain the policy version, decision, action, and verification results without recording customer file contents or credentials.

## Planned projects

### Automated recovery from a failed release

I plan to run a containerized transfer service on Kubernetes in an AWS environment provisioned with Terraform. I’ll introduce the same failure under three conditions — manual response, AI-assisted diagnosis, and a policy-controlled rollback.

I’ll instrument the service with OpenTelemetry, collect metrics with Prometheus, and use Grafana to show deployment events alongside queue age and delivery times. I’ll compare time to detection, time to verified recovery, and unnecessary interventions across all three scenarios.

I’ll count the service as recovered when repeated test files arrive intact, on time, and exactly once, and the oldest queued file is back within the delivery target.

### Continuous compliance for cloud infrastructure

I plan to use GitHub Actions, Checkov, and Open Policy Agent to test Terraform changes before deployment, then use AWS Config to detect drift. I’ll test the same overly broad access rule in two places — a pull request and a simulated out-of-band change in a sandbox.

The goal is to show what the pipeline prevents, what monitoring catches, and what evidence a control owner can use to verify the fix.
