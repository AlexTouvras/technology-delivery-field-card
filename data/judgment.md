## Summary

- **Decision: no HTML change** to the stack, verb line, always-on strip, decision table, or 7-row picker. No new delivery job. Stamp-only footer so the public card stays monthly.
- Picker stays full by constraint: batch-size (Trunk-based), ci (Actions / Pipelines), reversible-cutover (feature flags), iac (Bicep / Terraform), observability (Azure Monitor), visibility (Azure Boards), human-gate (Approvals / checks).
- Incumbent releases are not a swap: GitHub Actions runner v2.339.1, Bicep v0.50.24, Terraform v1.17.3 (30d, not fresh), FeatureManagement-Dotnet 4.8.0. Argo CD v3.6.7, Flux v2.10.2, and OpenTelemetry v1.64.0 stay off-card — GitOps and telemetry brands for jobs already covered.
- Deferred: LaunchDarkly, OpenFeature, Jira, ServiceNow, and GitHub-search noise (90DaysOfDevOps, Jenkins tutorials, homelab, Clouds-Against-Humanity, sealed-secrets, flux v1, dashboards, Digger, werf, argo-workflows, terrascan, gaia, devtron).
- Footer is `v2026.53 · Reviewed 1 Jan 2027 · Next: February` (not “week of”). **Changed** is “Monthly review — picker and jobs unchanged”. Docs URLs untouched. Watchlist `onCard` unchanged.
- Discovery ran 2027-01-01: 19 candidates / 7 not-on-card / 4 fresh. Branch is `chore/monthly-refresh-2027-01`.
- Link check: 13 docs URLs OK. `https://alextouvras.com` and `/delivery-field-card/` return 402 `DEPLOYMENT_DISABLED` on Vercel. GitHub Pages still serves `v2026.49`. Those card URLs were left as-is; no replacement URLs invented.

## Card preview

The review agent will compare this HTML to live.
