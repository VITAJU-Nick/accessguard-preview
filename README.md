# VITAJU AccessGuard Preview
**Documentation only — not a live API.**

Spot role, action and tenant-policy mismatches in a synthetic matrix before implementation.

## What the concept illustrates
Compare expected access decisions against exact declared role/resource rules. A conflicting explicit deny takes precedence; unknown is not an approval.

## Fixed example
See [EXAMPLE.json](EXAMPLE.json) for a single fictional example and illustrative outcome. It is not a live request, real test response, actual authority decision or customer result.

## Scope and limitations
Declared exact synthetic tenant, subject, role, resource and action identifiers only. No real identity, tenant database, role inheritance, ABAC, wildcard or enforcement.

Private engineering candidate: V1 + S5 local verification. No external deployment, business result, production-readiness or customer validation claim.

Documentation-only product concept. No hosted or callable API, no live endpoint, no subscription, no billing, no promised service or SLA. All examples are fixed and fictional. Do not submit requests, sign up or pay. Never provide actual credentials, client data, logs or personal information.

## Feedback
Which role conflict or cross-tenant policy behavior is hardest to test in your workflow? Proposed future feedback channel: GitHub Issues in repository `accessguard-preview`, if published and verified. No current feedback URL is promised. Feedback should describe the workflow or desired behavior using invented examples only. Do not share actual requests, private source, customer records, sensitive configuration, credentials or logs.
