---
title: "Developer Tools"
description: "Community-built x402 packages and tools."
---

Curated set of third-party tools that provide alternatives to the official x402 reference implementations or additional utilities.

- [Third-Party SDKs](/dev-tools/third-party-sdks) — Community maintained SDKs
- [Third-Party Extensions](/dev-tools/third-party-extensions) — Interoperable protocol extensions and adjacent utilities from ecosystem partners
- [Facilitators](/dev-tools/facilitators) — Production facilitator services

## Listing criteria

Each request covers one tool and one table.

To request a listing, open a pull request that adds the row.

### All listings

- The same package or service has one row across all tables. Separate products of one vendor, such as an SDK and a facilitator, are separate tools.
- Every link in the row resolves.
- The description says what the tool does in one sentence, without prices or marketing claims.

### SDKs, extensions and utilities

- The tool is something an x402 developer uses to build a client, server or facilitator. A hosted service that is only paid for over x402 is not a developer tool; publish it through a discovery layer such as the [Bazaar](/extensions/bazaar) instead.
- The tool is open source, and the row links its repository. The repository contains the source of the tool itself, not only a client for a closed-source service.
- The repository is not archived or marked as deprecated.
- The request cites the file and line where the tool integrates with x402. For an interoperable extension, that is where it reads or writes `extensions`.

### Facilitators

A facilitator may be closed source, paid, or require an API key.

- It exposes `/supported`, `/verify` and `/settle`, so it works with the official SDKs. `/supported` is publicly reachable without credentials and returns a valid protocol v2 response that includes at least one mainnet network. `/verify` and `/settle` are described in public API documentation.
- It settles real payment volume, or the network it serves names it as a facilitator. For the latter, the request links the network's official documentation that names it, or evidence that the network's foundation operates it.

### Removal

A row is removed when its tool no longer meets these criteria. A maintainer first posts a notice on the original request, naming the criterion and mentioning the requester. If the tool does not meet the criteria again within 30 days, the row is removed. A listing that puts users at risk is removed immediately. A removed tool can be requested again.
