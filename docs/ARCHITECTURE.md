<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CONFORMANCE-WITNESS — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Criterion pack | A versioned set of criteria, each with its normative source, oracle, acceptance rule and applicability | Normative source of every criterion |
| Subject | The implementation evaluated, at one exact version | Name, version and artefact digest |
| Criterion result | The outcome of one criterion: passed, failed or inapplicable | Oracle output and acceptance rule |
| Certificate | The sealed set of all criterion results for one subject and pack | Every result kept, none dropped |

## Isolation

- **No subject internals.** The tool reads released artefacts only.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `conformance_witness.pack.v1`
- `conformance_witness.subject.v1`
- `conformance_witness.criterion_result.v1`
- `conformance_witness.certificate.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
