## Summary

- **Decision: no HTML change** to the stack, verb line, always-on strip, decision table, or 7-row picker. No new delivery job. Stamp-only footer so the public card stays monthly.
- Picker stays full by constraint: batch-size (Trunk-based), ci (Actions / Pipelines), reversible-cutover (feature flags), iac (Bicep / Terraform), observability (Azure Monitor), visibility (Azure Boards), human-gate (Approvals / checks).
- Incumbent releases are not a swap: Terraform v1.17.2 (same IaC row), Bicep v0.49.2 (24d, not fresh), Actions runner v2.338.2, FeatureManagement-Dotnet 4.8.0. Argo CD v3.6.3, Flux v2.10.1, and OpenTelemetry v1.63.0 stay off-card — GitOps and telemetry brands for jobs already covered.
- Deferred: LaunchDarkly, OpenFeature, Jira, ServiceNow, and GitHub-search noise (90DaysOfDevOps, Jenkins tutorials, homelab, sealed-secrets, flux v1, dashboards, Digger, werf, Jenkins X, argo-workflows, terrascan, gaia, devtron).
- Footer is `v2026.49 · Reviewed 1 Dec 2026 · Next: January` (not “week of”). **Changed** is “Monthly review — picker and jobs unchanged”. Docs URLs untouched. Watchlist `onCard` unchanged.
- Discovery ran 2026-12-01: 19 candidates / 7 not-on-card / 4 fresh. Branch is `chore/monthly-refresh-2026-12`.

## Card preview

The review agent will compare this HTML to live.
