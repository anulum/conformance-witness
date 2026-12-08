<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CONFORMANCE-WITNESS — repository foundation
-->

<p align="center">
  <img src="docs/assets/conformance_witness_header.png" width="1280" alt="Conformance Witness — an independent test rack maps observed behaviour to versioned conformance criteria">
</p>

# Conformance Witness

[![Repository correctness](https://github.com/anulum/conformance-witness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/conformance-witness/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981608.svg)](https://doi.org/10.5281/zenodo.24981608)

Conformance Witness is being built as an independent evidence tool: it evaluates one named subject — a software development kit, converter, compiler front end, provider route or hardware adapter, at one version — against one declared, versioned criterion pack, and seals the evidence per criterion. It covers:

- versioned criterion packs, each criterion with its normative source, oracle, acceptance rule and applicability;
- subject identity at an exact version;
- one result per criterion, failed and inapplicable ones included;
- a sealed certificate that preserves every verdict.

Conformance Witness is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no certify or inspect command, no registered record format, and no criterion pack, result or certificate.

**What does not exist yet:**

- a criterion pack or its CI;
- a subject or criterion-result record;
- a certificate;
- a registered record schema.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Criterion pack | A versioned set of criteria, each with its normative source, oracle, acceptance rule and applicability |
| Subject | The implementation evaluated, at one exact version |
| Criterion result | The outcome of one criterion: passed, failed or inapplicable |
| Certificate | The sealed set of all criterion results for one subject and pack |

**Static imports:** none from the group's other repositories; it reads their public records by digest. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| Subjects under evaluation | their released artefacts and documentation, by digest |
| Normative sources | specifications and published contracts, cited by clause |

**Downstream:** library and command-line users, and the Studio typed-document viewer, read its certificates by digest.

**Explicit non-claims and operating boundaries:**

- A subject cannot certify itself, and an incomplete criterion pack is refused.
- Failed and inapplicable criteria are preserved in the certificate and in every view of it.
- It is independent of what it checks: it never imports another repository's internals and reads only public records and releases, by digest.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every certificate will carry one result per criterion with its normative source and oracle output, and will be refused if the criterion pack is incomplete or the subject is its own evaluator.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981608](https://doi.org/10.5281/zenodo.24981608), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a criterion pack, a criterion result or a certificate.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
