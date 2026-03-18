# AI Governance

## What it is
AI governance is the organizational framework for controlling how AI systems are built, approved, monitored, and retired.

## Why it matters
Security protects systems from attack, but governance defines ownership, accountability, acceptable use, and auditability.

## How it works
Governance sets policies for data use, model approval, risk classification, documentation, human oversight, incident response, and change management. It connects technical controls with legal, compliance, product, and leadership processes.

## Key components / parameters
- Ownership model.
- Risk tiers.
- Approval workflow.
- Documentation standards.
- Monitoring and audit requirements.

## Trade-offs
- Strong governance reduces unmanaged risk but can slow experimentation.
- Weak governance increases speed but creates hidden liability.
- Central governance helps consistency but may reduce local autonomy.

## Where it is used in system design
In regulated environments, enterprise AI platforms, and any organization deploying models broadly.

## Common mistakes
- Treating governance as paperwork only.
- Not defining ownership for models and prompts.
- Separating governance from observability.

## Metrics / how to evaluate
- Audit completeness.
- Policy exception rate.
- Approval lead time.
- Incident response coverage.

## Interview questions
- What does AI governance include beyond security?
- Why do prompts and datasets need governance too?
- How does governance affect rollout speed?

## Related topics
- [Model Registry](../06-mlops/model-registry.md)
- [Data Leakage](./data-leakage.md)
- [Alerting](../08-observability/alerting.md)

## TODO / Deep dive
- Risk-tier frameworks.
- Governance operating models.
- Documentation templates for model changes.
