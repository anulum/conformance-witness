<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CONFORMANCE-WITNESS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Conformance Witness is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Declare.** A criterion pack is declared with every criterion's source, oracle and acceptance rule.
2. **Identify.** The subject is identified at one exact version.
3. **Evaluate.** Each criterion is evaluated; failed and inapplicable results are kept.
4. **Seal.** The certificate seals every result for that subject and pack.

## Ownership

**This project owns** the planned Conformance Witness records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the subjects under evaluation | their own projects |
| compilation | SCPN QC Compiler |
| hardware adapters | SCPN QC HAL |

## Interpretation

- **All verdicts kept.** A certificate shows failures and inapplicable criteria, not only passes.
- **Independence.** The evaluator is never the subject.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
