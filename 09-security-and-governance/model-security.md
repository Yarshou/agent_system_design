# Model Security

## What it is
Model security covers the protection of model artifacts, serving endpoints, dependencies, and surrounding supply chain from misuse or compromise.

## Why it matters
Even when prompts are safe, the underlying model platform can still be attacked through stolen weights, poisoned dependencies, or exposed endpoints.

## How it works
Controls include access restrictions on model artifacts, secure deployment pipelines, image and dependency scanning, signed releases, endpoint authentication, and runtime abuse monitoring. Security must cover both third-party models and internally fine-tuned variants.

## Key components / parameters
- Artifact access control.
- Supply-chain validation.
- Endpoint authentication.
- Runtime abuse protection.
- Patch and upgrade policy.

## Trade-offs
- Strong controls increase safety but can slow delivery.
- Third-party dependencies speed development but expand risk.
- Strict endpoint security may add operational friction.

## Where it is used in system design
In model-serving platforms, fine-tuning pipelines, and enterprise AI infrastructure.

## Common mistakes
- Focusing only on prompt-level threats.
- Treating model files as ordinary static assets.
- Ignoring open-source dependency risk.

## Metrics / how to evaluate
- Vulnerability remediation time.
- Unauthorized access attempts.
- Endpoint abuse rate.
- Supply-chain scan coverage.

## Interview questions
- What are the main parts of model security?
- Why is supply-chain security relevant to AI systems?
- How should model artifacts be protected?

## Related topics
- [Model Registry](../06-mlops/model-registry.md)
- [Guardrails](./guardrails.md)
- [AI Governance](./ai-governance.md)

## TODO / Deep dive
- Supply-chain controls for ML artifacts.
- Secure model deployment patterns.
- Threat modeling for AI platforms.
