# Documentation review

These pages are the public contract of the ArcSite API: customers and partners
write code from them. Merging to `master` publishes to dev.arcsite.com at once.
Review whether an integrator who follows the page gets a working result.
[CLAUDE.md](CLAUDE.md) holds the content conventions.

## What to check

- **One field, every place.** A request or response field appears in the example
  JSON, the field table, often a second endpoint, and the webhook payload in
  `webhooks.md`. Compare names, types, nullability, "optional" and enum values
  across all of them.
- **Existing integrations.** A field, event or status that is removed, renamed or
  described differently tells customers their code is wrong. The page says when a
  value can be absent and from when a new one appears.
- **Examples that run.** cURL, JavaScript and Python tabs show the same request
  as the endpoint line and the parameter table. The JSON is valid, and ids are
  strings.
- **Release order.** The page describes behavior that is live in production. A PR
  that documents a backend change names it and waits until it is released.
- **Public content.** Examples hold no real customer data, token, signed link or
  internal host.

## Risk tiers

The automatic review (`.github/workflows/claude-review.yml`) first sorts each PR
into a tier and labels high-risk ones `risk:high`. A PR is **high risk** when its
diff does any of these:

- removes, renames or redefines a documented endpoint, parameter, response field,
  status, webhook event or error;
- changes what integrators are told about authentication, webhook signatures,
  retries, rate limits or pagination;
- documents an operation that changes or deletes customer data and cannot be
  undone;
- adds what looks like a real credential or customer record;
- changes the deployment workflow, the custom domain, a GitHub Action that
  receives credentials, or this list.

Everything else is **standard**, including a new optional field, a new read-only
endpoint, wording, layout and images. High-risk PRs get a deeper review, and the
author answers every finding before merging. Neither tier blocks a merge.

Draft, Dependabot and fork PRs are skipped, because GitHub gives a fork's run no
secrets. Apply the tiers by hand to a PR from a fork.

## Evidence and proportionality

- The backend is in the private cloudservice repository and cannot be read from
  here. Report contradictions inside the docs as findings. State a claim about
  real API behavior as something to confirm, not as a defect.
- A finding names the page and line, and what an integrator would send, parse or
  expect wrongly because of it.
- Tables are realigned when a column widens. Read past those lines to the rows
  whose content changed.
- Leave wording preferences alone. Tag a defect the PR did not introduce
  `[Pre-existing]` and leave it out of the count. At most three nits per review.

## Validation and re-review

CI builds the site and checks internal links and anchors. It does not send the
example requests. The automatic review reads source and the discussion it is
given only, and never calls the API.

On a new push, revisit earlier findings, acknowledge the fixed ones, inspect the
new diff, and do not reopen a settled finding because its line or wording
changed. Lead with the actionable finding count. Zero findings is a valid
result.
