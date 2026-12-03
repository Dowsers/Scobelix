# Architecture traceability of Scobelix

This directory traces each functional requirement of [../specification-fonctionnelle/](../specification-fonctionnelle/) and [../specification-parametrage/](../specification-parametrage/) to its actual implementation in the code of the Scobelix repository: the precise file, function or element, and an explanation of the effective mechanism.

Unlike the two other directories — deliberately "black box", with no reference to the code — this one exists precisely to bridge the requirement and the implementation: each table below cites file paths relative to the repository root, names of functions, classes or constants, and, for configuration files (project manifest, continuous integration workflows), the relevant key or step.

## Table of contents

| File | Traces the requirements of |
|---|---|
| [architecture.md](architecture.md) | [../specification-fonctionnelle/architecture.md](../specification-fonctionnelle/architecture.md) (`FR-ARCH-01` to `81`) |
| [pipeline-decompilation.md](pipeline-decompilation.md) | [../specification-fonctionnelle/pipeline-decompilation.md](../specification-fonctionnelle/pipeline-decompilation.md) (`FR-DEC-01` to `108`) |
| [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md) | [../specification-fonctionnelle/reconstruction-fonctions-stockage.md](../specification-fonctionnelle/reconstruction-fonctions-stockage.md) (`FR-STOR-01` to `41`) |
| [resolution-signatures.md](resolution-signatures.md) | [../specification-fonctionnelle/resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md) (`FR-SIG-01` to `46`) |
| [generation-solidity.md](generation-solidity.md) | [../specification-fonctionnelle/generation-solidity.md](../specification-fonctionnelle/generation-solidity.md) (`FR-SOL-01` to `73`) |
| [sorties.md](sorties.md) | [../specification-fonctionnelle/sorties.md](../specification-fonctionnelle/sorties.md) (`FR-SOR-01` to `65`) |
| [integration.md](integration.md) | [../specification-fonctionnelle/integration.md](../specification-fonctionnelle/integration.md) (`FR-INT-01` to `38`) |
| [parametrage-signatures.md](parametrage-signatures.md) | [../specification-parametrage/parametrage-signatures.md](../specification-parametrage/parametrage-signatures.md) (`FR-PARAM-01` to `30`) |

The 482 functional requirements of the `docs/` directory are covered — each identifier has exactly one row in the traceability document of its domain, in the order of the functional document, mechanically verified. For a consolidated view of this coverage (one row per requirement: abridged subject and location, without the detailed explanation), see [matrice-couverture.md](matrice-couverture.md).

## How to read a traceability table

Each document reproduces exactly the sections and the order of the corresponding functional document; an introductory section without requirements is summarized in one sentence. Each row associates:
- **Requirement** — the identifier (`FR-<PRÉFIXE>-NN`) followed by a very short summary; the full statement remains in the functional document, not here.
- **File — Function/element** — the path relative to the repository root and the precise name of the function, method (`Classe.méthode()`), class, constant, configuration key or workflow step concerned.
- **Explanation** — how this code concretely satisfies the requirement (not a restatement of the requirement itself).

The contextual notes of the functional documents are reproduced under the tables, in the form "Contextual note of the source document (…): confirmed by …". When a requirement has no direct translation into a precise point of code — a documentation convention, an absence of mechanism, a behavior delegated to a third-party dependency (node provider of the Ethereum access library, Solidity compiler, EVM engines used for verification, signal mode of the timeout library, format of the logging library) — this is stated explicitly rather than arbitrarily attached to a file.

## Methodology note and limits

These code citations are a snapshot of the state of the repository as of 2026-10-15, updated on 2026-10-21 for the global time budget, the generation failure in the combined payload, the nature of the command input and the version targeted by the Cancun constructs: the code may evolve without this directory being updated in parallel. In case of doubt about a citation, check directly in the cited source file rather than trusting the age of the document. The live figures (number of tests and of reference bytecodes, rows of the signature database, size of the database file) are dated there.

The behaviors whose mention reads "verified in a sandbox" were reproduced by running the repository code outside the repository, with no network access and no write to the repository: existing signature database opened read-only, or a dedicated database designated by `SCOBELIX_SIGDB` in a temporary directory; Solidity compilers already installed and EVM engines of the `verify` option for the verified generation; reference bytecodes from `tests/fixtures/`. The other behaviors — notably the address mode against a real node and the download of a compiler — are established by reading the code.

Several real discrepancies between the stated intent and the effective behavior of the code are documented explicitly, in the functional document (contextual note) as well as in the traceability, rather than silently corrected — for example: a readability heuristic that compares the true branch of a test with itself ([../specification-fonctionnelle/pipeline-decompilation.md](../specification-fonctionnelle/pipeline-decompilation.md), section 9.1); an inherited rule that displays a multiple of 86 400 seconds as a number of hours × 24 × 3600, that is 24 times the real value ([../specification-fonctionnelle/sorties.md](../specification-fonctionnelle/sorties.md), section 2.4); the Solidity generator options parsed but silently ignored in the absence of `--solidity` ([../specification-fonctionnelle/architecture.md](../specification-fonctionnelle/architecture.md), section 7); an invalid signature source file that makes the whole database unavailable, and not that source alone ([../specification-fonctionnelle/resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3). These are not errors of this directory: this is the real behavior of the code — a useful lead for a later code review. The list of known limits that remain open is in the [TODO.md](../../../TODO.md) of the repository.

See [../README.md](../README.md) for the complete table of contents of the `docs/` directory.
