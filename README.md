# Steve Marshall

**Director, DevOps Engineering | Cloud Product Operations at Progress Software** · Madison, Wisconsin

I lead global cloud and product operations across multiple SaaS products. In more than 20 years of software support and operations, I’ve built a global incident response team, introduced maturity & production readiness standards, and worked with engineering and security leaders to make compliance part of everyday operations.

I started in technical support, assisting Enterprise customers with their managed file transfers. That experience still shapes how I measure reliability. A dashboard can be green while a customer is still waiting for a critical file.

**Can the customer complete the transfer?** That’s the question I ask during an incident and the test I want recovery automation to pass.

## What I’ve built and led

- **Operational standards.** I established common practices for incident response, security, and production operations across SaaS teams. A useful standard makes clear who owns a service, how changes are approved, and when to escalate.
- **Automation and platform engineering.** I’ve helped teams adopt infrastructure as code, GitOps, and CI/CD. I prioritize repetitive work where a missed step can affect customers, such as checking a deployment configuration before release.
- **Global incident response.** I built a team providing 24/7 coverage across time zones and led responses to major production and security incidents.
- **Production readiness.** I introduced service-level objectives, runbooks, and readiness reviews so teams could agree on how to detect a failed release and restore service before going live.
- **Observability and service reliability.** An API can accept every upload while a growing queue delays delivery. I look at on-time delivery rates and p95 and p99 latency, then use queue age, logs, and traces to locate the bottleneck.
- **Cloud cost management.** I’ve led efforts to reduce cloud spending while preserving the capacity needed for peak demand and service recovery.

## Security, compliance & cloud governance

I’ve worked with engineering and security teams to translate **PCI DSS, SOC 2, and HIPAA** requirements into operational practices. My broader experience includes **GDPR, ISO/IEC 27701, and GovRAMP**.

For each control, I want the team to know who owns it, how to test it, and where to find the evidence. One way I evaluate a release process is to pick a production change and ask whether we can trace it from the reviewed commit to the running service. That trail should also show who approved any exception and when it expires.

## AIOps, SRE bots & self-healing systems

I’m exploring how AI for IT operations (AIOps) can help on-call engineers recognize related alerts and restore service faster.

Suppose queue depth, retries, and delivery times all spike after a deployment. An SRE bot could group those alerts into one incident, flag unusual behavior against the service’s normal traffic patterns, and compare traces across versions. If both versions are waiting on the same storage service, the engineer has a reason to investigate that dependency before rolling back.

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

### AIOps and automated recovery from a failed release

I plan to run a containerized transfer service on Kubernetes in an AWS environment provisioned with Terraform. I’ll introduce the same failure under three conditions — manual response, AI-assisted diagnosis, and a policy-controlled rollback.

I’ll instrument the service with OpenTelemetry, collect metrics with Prometheus, and use Grafana to show deployment events alongside queue age and delivery times. I’ll compare how many alerts reach the on-call engineer, how long detection and verified recovery take, and how often the controller intervenes unnecessarily.

I’ll trigger an alert when late transfers consume the error budget too quickly. I’ll count the service as recovered when repeated synthetic transfers arrive intact, on time, and exactly once, and the oldest queued file is back within the delivery target.

### Continuous compliance for cloud infrastructure

I plan to use GitHub Actions, Checkov, and Open Policy Agent to test Terraform changes before deployment, then use AWS Config to detect drift. I’ll test the same overly broad access rule in two places — a pull request and a simulated out-of-band change in a sandbox.

The goal is to show what the pipeline prevents, what monitoring catches, and what evidence a control owner can use to verify the fix.

