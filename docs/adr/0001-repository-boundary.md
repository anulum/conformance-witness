<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CONFORMANCE-WITNESS — repository foundation
-->

# Decision: keep conformance evaluation in the independent Conformance Witness

## Context

A conformance claim made by the implementation's own tests checks the implementation against itself. An independent tool with versioned criterion packs and normative sources lets any subject be evaluated the same way, with every failure kept.

## Decision

**What Conformance Witness owns:**

- criterion pack;
- subject;
- criterion result;
- certificate.

**What it imports:** none from the group's other repositories; it reads their public records by digest.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the subjects under evaluation | their own projects |
| compilation | SCPN QC Compiler |
| hardware adapters | SCPN QC HAL |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Criterion packs are versioned and cite their sources.
- Certificates keep every criterion result.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
