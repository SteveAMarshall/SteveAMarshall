# Steve Marshall

**Director, Cloud & Product Operations at Progress Software** · Madison, Wisconsin

I lead global cloud and product operations across multiple SaaS products. My 18+ years in software operations started in technical support and managed file transfer. That experience still shapes how I measure reliability.

A dashboard can be green while a customer is still waiting for a critical file. When someone says the service is back, my first question is **can the customer complete the transfer?**

That’s the question I want our recovery automation to answer, too.

---

## AI, SRE bots, and self-healing systems

I’m interested in where AI can save an on-call engineer time during an incident and where a system can safely restore service on its own.

Consider a release that causes file transfers to fail. An SRE bot could pull together the deployment timeline, compare error rates across versions, and summarize the relevant logs. If the previous version is also failing, that’s evidence the engineer needs before spending valuable minutes on a rollback.

Here’s how I’d divide responsibility in a self-healing system.

| Component | Responsibility |
| --- | --- |
| **AI-assisted SRE bot** | Summarize customer impact, rank likely causes, and link each hypothesis to supporting evidence. |
| **Recovery automation** | Run a preapproved action only when explicit checks pass. Limit retries and record every action. |
| **On-call engineer** | Decide how to proceed when evidence conflicts, recovery fails, or a change puts customer data at risk. |

---

## What I’ve built and led

### Global incident response

I built a team providing 24/7 incident coverage across time zones and led responses to major production and security incidents. A good handoff gives the incoming team a clear picture of customer impact, what’s already been tried, and who owns the next decision.

### Production readiness and platform engineering

I introduced service-level objectives, runbooks, and readiness reviews across SaaS teams. When several teams repeat the same manual checks before a release, I look for ways to build those checks into a shared deployment workflow.

### Cloud cost management

I’ve led cloud cost reductions across SaaS environments. I evaluate savings alongside the capacity we’ll need during peak demand and the resources we’ll need if a service fails.

### Security and compliance

I’ve worked with engineering and security teams to turn PCI DSS, HIPAA, and SOC 2 requirements into operational practices. That includes defining who owns each control, how teams test it, and what evidence they retain.

---

## Planned project · Automated recovery from a failed release

> **How much faster can we restore successful file transfers, and which part of the automation makes the difference?**

I plan to use Terraform to provision an AWS environment, deploy a containerized transfer service on Kubernetes, and introduce a faulty release. Prometheus and Grafana will track transfer success rates and latency across versions.

I’ll repeat the same failure under three conditions.

- **Manual response** — An engineer investigates and follows the recovery runbook.
- **AI-assisted response** — An SRE bot assembles the evidence and recommends a next step. The engineer decides and acts.
- **Automatic recovery** — A controller rolls back once if failures are isolated to the new version, the previous version is healthy, and the release is safe to reverse. Otherwise, it pages the engineer.

I’ll measure time to detection, time to verified recovery, and how often automation intervenes unnecessarily. Recovery means repeated test transfers reach their destination with the correct contents and no duplicates.
