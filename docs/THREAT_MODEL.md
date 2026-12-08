<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CONFORMANCE-WITNESS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- subject artefacts;
- criterion packs;
- oracle outputs.

They grant no authority to:

- let a subject certify itself;
- drop a failed criterion;
- accept an incomplete pack.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Self-certification by the implementation's own tests | The evaluator is independent of the subject and records both identities |
| A failed criterion omitted from the certificate | Every criterion result is sealed, failed and inapplicable included |
| An incomplete criterion pack | The pack is checked for completeness before evaluation and refused if incomplete |

## Residuals named, not removed

- **Criteria scope.** A certificate covers the criteria in its pack and no more.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
