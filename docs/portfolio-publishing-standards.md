# Portfolio publishing standards

## Repository boundaries

The public profile repository contains brand assets, portfolio summaries and sanitized technical documentation. Application source repositories remain private unless separately reviewed and explicitly approved for release.

## Case study format

1. Project name and status
2. Business problem and objective
3. Implemented scope versus planned capabilities
4. High-level architecture and technology stack
5. Workflow behavior and validation evidence
6. Known limitations and next steps
7. Public case study or demonstration links, where available

## Pre-publication checklist

- [ ] Confirm the project status and factual claims against available evidence.
- [ ] Remove credentials, API tokens, secrets and authorization headers.
- [ ] Remove personal data, client records, internal identifiers and live webhook URLs.
- [ ] Use synthetic or redacted example data.
- [ ] Check permission to publish client names, screenshots, and other materials.
- [ ] Review all diagrams, screenshots, workflow exports and file metadata.
- [ ] Verify links and Markdown rendering.
- [ ] Label prototypes and planned features clearly.
- [ ] Avoid unsupported performance metrics and production-readiness claims.

No private implementation files are copied into the public portfolio by default.

## Asset layout

- `assets/` — public brand assets and approved diagrams
- `portfolio/` — project index and future case studies
- `docs/` — publishing and documentation standards
