# Shamwari AI

**An AI companion for Africa and emerging markets, built in Zimbabwe.**

_Shamwari_ means _friend_ in Shona. A friend serves; a friend does not
control.

[shamwari.ai](https://shamwari.ai) · [Docs](https://docs.shamwari.ai) ·
[The Nyuchi Architecture, §9](https://github.com/nyuchi/.github/blob/main/profile/canonical/NYUCHI_ARCHITECTURE.md#9-shamwari--the-ai-layer)

---

## What Shamwari is

Shamwari supports everyday questions, agriculture, weather intelligence,
research, informal trade and building with AI. Zimbabwe is the first country,
not the limit; law and policy are early proof of grounded retrieval, not the
product's scope. The knowledge and evaluation direction centres on African
languages, communities and contexts that frontier models often underserve.

- **Mind**: the intended on-device, open-weight model for personal scope.
- **Ground**: permissioned, attributable knowledge and live first-party data.
- **Cloud**: routed inference for community and platform questions, never
  for personal data.

Two rules are enforced in code: personal-scope content is never sent to
a third-party model, and only open-weight output trains Shamwari Mind.

## Where it is today

Shamwari is a Research Preview, not generally available. Availability and
accuracy vary while the product evolves.

The [product repository](https://github.com/shamwari-ai/shamwari) is the
canonical home for application, site, documentation and engineering status.
Read its [product direction](https://github.com/shamwari-ai/shamwari/blob/main/docs/product-positioning.md)
and release evidence rather than treating historical plans as live status.
Weather, news, places and other first-party services are part of the
platform; each integration has its own test and deployment gates.

## Repositories

| Repository                                                              | What it is                                                              |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [`shamwari`](https://github.com/shamwari-ai/shamwari)                   | Product, app, site, docs and compatibility service code. Apache 2.0.    |
| [`shamwari-core`](https://github.com/shamwari-ai/shamwari-core)         | Core scope, provenance and data-service contract; Rust migration.       |
| [`shamwari-gateway`](https://github.com/shamwari-ai/shamwari-gateway)   | The edge API gateway on Cloudflare Workers.                             |
| [`shamwari-mind`](https://github.com/shamwari-ai/shamwari-mind)         | The Mind training pipeline, QLoRA configuration and evaluation harness. |
| [`shamwari-sandbox`](https://github.com/shamwari-ai/shamwari-sandbox)   | Sandbox execution and project environment work.                         |
| [`shamwari-web`](https://github.com/shamwari-ai/shamwari-web)           | Historical public-site repository; canonical site is in the main repo.  |
| [`shamwari-platform`](https://github.com/shamwari-ai/shamwari-platform) | `platform.shamwari.ai`, the API key and usage console.                  |
| [`docs`](https://github.com/shamwari-ai/docs)                           | Legacy public documentation source; consolidation tracked in docs#40.   |

## The canonical documents

- [The Nyuchi Architecture](https://github.com/nyuchi/.github/blob/main/profile/canonical/NYUCHI_ARCHITECTURE.md),
  which wins wherever documents disagree
- [The Mukoko Manifesto](https://github.com/mukoko-dev/.github/blob/main/profile/canonical/MUKOKO_MANIFESTO.md)
- [The Bundu Order](https://github.com/bundu-labs/.github/blob/main/profile/canonical/BUNDU_ORDER.md)

## Contributing

Engineering rules and the lint gate are shared across the estate from
[`nyuchi/.github`](https://github.com/nyuchi/.github). Read this
organisation's
[`CONTRIBUTING.md`](https://github.com/shamwari-ai/.github/blob/main/CONTRIBUTING.md)
and [`nyuchi/.github`'s `AGENTS.md`](https://github.com/nyuchi/.github/blob/main/AGENTS.md)
before opening a PR.

Shamwari is Bundu Foundation IP, sold commercially under Nyuchi Africa.
