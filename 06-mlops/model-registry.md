# Model Registry

## What it is
A model registry is a controlled inventory of versioned models and related artifacts that are approved for use in different environments.

## Why it matters
Without a registry, teams lose clarity on which model is current, tested, or safe to deploy.

## How it works
The registry stores versions, metadata, evaluation results, lineage, approval status, and deployment targets. It may track base models, adapters, embedding models, prompt bundles, and supporting assets. Promotion workflows move artifacts from experimentation to staging and production.

## Key components / parameters
- Versioning scheme.
- Approval state.
- Linked evaluations.
- Deployment environment mapping.
- Rollback references.

## Trade-offs
- Strict governance improves safety but slows releases.
- Loose registries move faster but increase deployment risk.
- Centralization helps consistency but may become a bottleneck.

## Where it is used in system design
In enterprise AI platforms, regulated systems, and teams operating multiple model variants.

## Common mistakes
- Storing binaries without evaluation context.
- Forgetting prompts and adapters are deployable artifacts too.
- Lacking rollback metadata.

## Metrics / how to evaluate
- Promotion lead time.
- Rollback speed.
- Artifact traceability.
- Number of unregistered production assets.

## Interview questions
- What belongs in a model registry besides model weights?
- Why is approval status important?
- How does a registry support safe rollout?

## Related topics
- [Experiment Tracking](./experiment-tracking.md)
- [Serving Frameworks](../02-llm-systems/serving-frameworks.md)
- [AI Governance](../09-security-and-governance/ai-governance.md)

## TODO / Deep dive
- Registry schemas for prompts and adapters.
- Promotion workflows.
- Registry integration with deployment systems.
