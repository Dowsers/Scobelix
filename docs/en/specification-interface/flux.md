# Incoming and outgoing flows of Scobelix

This document lists everything Scobelix receives from its environment and from the other tools of the Dowsers ecosystem, and everything it hands over to them: for each flow, the **provider** (who produces the data), the **consumer** (who reads it), the medium of the exchange and the format exchanged. The formats themselves — fields, types, default values — are gathered in [formats.md](formats.md).

This is a grouping view: it creates no requirement. Each row points to the section of the functional specification ([architecture](../specification-fonctionnelle/architecture.md), [decompilation pipeline](../specification-fonctionnelle/pipeline-decompilation.md), [signature resolution](../specification-fonctionnelle/resolution-signatures.md), [Solidity generation](../specification-fonctionnelle/generation-solidity.md), [outputs](../specification-fonctionnelle/sorties.md), [integration](../specification-fonctionnelle/integration.md)) or of the [parameterization](../specification-parametrage/parametrage-signatures.md) specification that is authoritative, and to its `FR-…` requirements; in case of discrepancy, those documents prevail. The flows are identified `IF-FLX-NN` and the formats `IF-FMT-NN`, solely so that they can cite one another.

## 1. Overview

Scobelix is an EVM bytecode decompiler delivered as the `scobelix` command and as a Python library: it runs synchronously in the process of its caller, exposes no route, listens on no port and reads no message queue (architecture §1). It is a provider of pseudo-code, a JSON AST, a combined JSON payload, a Solidity reconstruction and a verification report; it is a consumer of a runtime bytecode or an address, of local signature data and, on request, of a Solidity compiler and of EVM machines. Its only online exchanges are the reading of an address's code from an Ethereum node and the explicitly authorized download of a Solidity compiler.

```mermaid
flowchart LR
    subgraph fournisseurs["Providers"]
        APP["Calling program, tarkastus_server, operator"]
        NODE["Ethereum node"]
        SIG["Signature data of the package"]
        ABI["User ABI files"]
        SOLC["Solidity compiler"]
        BIN["binaries.soliditylang.org"]
        EVM["EVM machines pyrevm and py-evm"]
        SIGDB["Signature database (user cache or SCOBELIX_SIGDB)"]
        GIT["Remote repository"]
    end
    SCO["Scobelix"]
    subgraph consommateurs["Consumers"]
        APP2["Calling program, tarkastus_server, operator"]
        FS["File system"]
        ENV["Installation environment"]
        GIT2["Remote repository"]
    end
    APP -- "arguments, environment, bytecode or address, Python calls" --> SCO
    NODE -- "deployed code of an address" --> SCO
    SIG -- "function, event and error signatures" --> SCO
    ABI -- "JSON ABI to convert" --> SCO
    SOLC -- "version, compilation results" --> SCO
    BIN -- "compiler list and binaries" --> SCO
    EVM -- "level L3 executions" --> SCO
    SIGDB -- "verified and merged signatures" --> SCO
    GIT -- "pushes, existing tags, versioning secret" --> SCO
    SCO -- "pseudo-code, JSON AST, combined payload, Solidity, verification report" --> APP2
    SCO -- "log, summaries, exit code" --> APP2
    SCO -- "signature database, downloaded compilers, profile, regenerated local signatures file" --> FS
    SCO -- "Python package, reference bytecodes" --> ENV
    SCO -- "version commit and tag" --> GIT2
```

## 2. Incoming flows

Scobelix is the consumer; the "Consumer" column specifies which component of the repository reads the data.

| Flow | Provider | Consumer | Medium | Format | Reference |
|---|---|---|---|---|---|
| **IF-FLX-01** — Arguments and environment variables | operator at the terminal; calling program, including the Scobelix worker of tarkastus_server | `scobelix` command; Python interface, for the environment variables and, among the host process arguments, only for the words `--verbose` and `--explain` (FR-ARCH-58); signature regeneration tool, for its two variables | process arguments and environment | IF-FMT-01 | architecture §4, §7 and §9 (FR-ARCH-20 to FR-ARCH-30, FR-ARCH-46 to FR-ARCH-60, FR-ARCH-75, FR-ARCH-78) |
| **IF-FLX-02** — Input to decompile: runtime bytecode or contract address | operator; calling program | `scobelix` command; decompilation functions of the Python interface | positional argument, standard input (value `-`, always read as a bytecode) or function parameter | IF-FMT-02 | architecture §2 and §7 (FR-ARCH-07, FR-ARCH-08, FR-ARCH-47 to FR-ARCH-50); decompilation pipeline §2 (FR-DEC-03, FR-DEC-04) |
| **IF-FLX-03** — Python interface calls | host Python program, including the build of the `scobelix` image of tarkastus_server (early construction of the signature database, list of installed compilers) | Python programming interface: decompilation, generation, validation, verification, proxy slots, signature database | function call, in the process and on the execution thread of the caller | IF-FMT-03 | architecture §8 (FR-ARCH-62 to FR-ARCH-74) |
| **IF-FLX-04** — Deployed code of a contract | Ethereum node (JSON-RPC endpoint) | decompilation from an address | request issued by the Ethereum access library to the endpoint of `WEB3_PROVIDER_URI`, otherwise to a default local node | IF-FMT-04 | integration §1 (FR-INT-01 to FR-INT-06); architecture §4 (FR-ARCH-28) |
| **IF-FLX-05** — Embedded signature data | Scobelix package (`abi_dump.xz`, `extra_sigs.json`, `local_sigs.json`) | construction of the signature database | files read inside the installed package | IF-FMT-05 | parameterization §1 to §4; signature resolution §2 (FR-SIG-01 to FR-SIG-08); integration §3 (FR-INT-15) |
| **IF-FLX-06** — Signature database | Scobelix itself (one-time construction, at the first lookup); administrator who designates, through `SCOBELIX_SIGDB`, an already built database | naming of entry points and of text, Solidity generator, Python interface of the database | SQLite file `sigdb-<schéma>-<empreinte>.sqlite` in the user cache directory, opened read-only | IF-FMT-06 | signature resolution §3 (FR-SIG-09 to FR-SIG-25); parameterization §6 (FR-PARAM-28, FR-PARAM-29); integration §3 (FR-INT-13, FR-INT-14) |
| **IF-FLX-07** — ABI files to convert | user of the regeneration tool (no such file is shipped with the repository) | signature regeneration tool | `abi*.json` files read recursively under the directories of `SCOBELIX_ABI_ROOTS` | IF-FMT-07 | parameterization §5 (FR-PARAM-20 to FR-PARAM-27); signature resolution §5 (FR-SIG-36 to FR-SIG-43) |
| **IF-FLX-08** — Version and results of the Solidity compiler | `solc` compiler installed or downloaded (optional external binary) | generation (check of storage declarations), validation, verification | child process: `--version`, `--standard-json` through standard input and output, `--bin` on a temporary file | IF-FMT-08 | integration §2.1 (FR-INT-07 to FR-INT-09); Solidity generation §5 (FR-SOL-52 to FR-SOL-56) |
| **IF-FLX-09** — Official compiler list and binaries | `https://binaries.soliditylang.org` | compiler resolution, on explicit authorization only | HTTPS, requests carrying a `User-Agent` header specific to the system | IF-FMT-09 | integration §2.1 (FR-INT-10); architecture §4 (FR-ARCH-30) |
| **IF-FLX-10** — Executions of the EVM machines | pyrevm and py-evm (`verify` installation option) | level L3 of the verification | library calls, in the process | no format of its own; results carried into IF-FMT-14 | integration §2.2 (FR-INT-11, FR-INT-12); architecture §5 (FR-ARCH-37) |
| **IF-FLX-24** — Pushes, existing tags and versioning secret | remote repository: pushes of commits and merge requests on the working branch (`Tokenix`, name observed in the workflows) or `master`, existing `vX.Y.Z` tags; repository administrator, for the `BUMP_VERSION_TOKEN` secret | test workflow; versioning workflow | repository triggers and secret; git history | IF-FMT-18 | integration §5 (FR-INT-24 to FR-INT-31) |

*Contextual note: the nature of the positional argument is decided on its length alone, without checking its content: a 20-byte runtime code written with its `0x` prefix (42 characters) is taken for an address and triggers IF-FLX-04, unless `--bytecode` is passed; an address written without its `0x` prefix is decompiled as a bytecode (architecture §7, FR-ARCH-48). A 21-byte bytecode written without a prefix (42 digits) is also taken for an address, but the conversion to checksum format rejects it before any access to the node (integration §1, FR-INT-02): the command ends with code 1 and an exception trace, without IF-FLX-04. The contextual note that follows FR-ARCH-48 announces, on the contrary, an access to the node for this case; the code follows FR-INT-02.*

*Contextual note: an endpoint designated by `WEB3_PROVIDER_URI` but unreachable is silently replaced by a reachable local node; the system applies neither retry nor timeout of its own to this exchange (integration §1, FR-INT-04 and FR-INT-05).*

*Contextual note: no online signature service is ever consulted: the four signature sources are local, the fourth being an internal table that is part of the system and not of its data (architecture §1, FR-ARCH-03; signature resolution §2, FR-SIG-01 and FR-SIG-08).*

## 3. Outgoing flows

Scobelix is the provider; the "Provider" column specifies which component of the repository produces the data.

| Flow | Provider | Consumer | Medium | Format | Reference |
|---|---|---|---|---|---|
| **IF-FLX-11** — Text pseudo-code | command without format flag; `text` field of the decompilation result | operator; calling program | standard output; `text` key of the combined payload; Python return value | IF-FMT-10 | outputs §2 (FR-SOR-03 to FR-SOR-34); outputs §4 (FR-SOR-47) |
| **IF-FLX-12** — JSON AST | command with `--json`; `json` field of the decompilation result | calling program; Solidity generator in degraded mode | standard output; `json` key of the combined payload; Python return value | IF-FMT-11 | outputs §3 (FR-SOR-35 to FR-SOR-45); outputs §4 (FR-SOR-47) |
| **IF-FLX-13** — Combined JSON payload | command with `--combined-json` | any calling program, including the Scobelix worker of tarkastus_server: it is the generic integration contract of the system | standard output, one JSON object on a single line per input | IF-FMT-12 | outputs §4 (FR-SOR-46 to FR-SOR-51, FR-SOR-64, FR-SOR-65) |
| **IF-FLX-14** — Reconstructed Solidity code | Solidity generator (command with `--solidity`; generation function) | operator; calling program; Solidity compiler that validates or verifies it | standard output; `solidity` key of the combined payload; `solidity` field of the generation result | IF-FMT-13 | outputs §5 (FR-SOR-52); Solidity generation §2 (FR-SOL-09 to FR-SOL-21) |
| **IF-FLX-15** — Verification report | verification (command with `--combined-json --solidity --verify`; verification function; generation with verification) | calling program | `solgen_verification` key of the combined payload; Python return value | IF-FMT-14 | outputs §4 and §6 (FR-SOR-50, FR-SOR-55 to FR-SOR-58) |
| **IF-FLX-16** — Verification summary and validation status | command with `--solidity` without `--combined-json`, accompanied by `--verify` or `--validate-solidity`; with `--combined-json`, this information goes through the `solgen_verification` and `solgen_validation` keys of IF-FLX-13 | operator | error output, never standard output | IF-FMT-15 | outputs §5 (FR-SOR-52 to FR-SOR-54) |
| **IF-FLX-17** — Logging and invalid-input message | command; Python interface, through the logging hierarchy of the host program | operator; calling program | error output of the command | IF-FMT-16 | outputs §7 (FR-SOR-59 to FR-SOR-62); architecture §8 (FR-ARCH-72) |
| **IF-FLX-18** — Exit code | `scobelix` command | calling program; operator | process return code | IF-FMT-01 | architecture §7 (FR-ARCH-61) |
| **IF-FLX-19** — Python interface results | public functions of the Python interface | host Python program, including the build of the `scobelix` image of tarkastus_server | return value and exceptions | IF-FMT-03 | architecture §8 (FR-ARCH-63 to FR-ARCH-70) |
| **IF-FLX-20** — Files written | construction of the signature database; compiler resolution; validation; `--profile` option | later Scobelix processes; operator (standard profile analysis tools) | file system: user cache directory, `SCOBELIX_SOLC_DIR`, temporary directory, current directory | IF-FMT-06, IF-FMT-17 | integration §3 (FR-INT-13 to FR-INT-18); outputs §7 (FR-SOR-63) |
| **IF-FLX-21** — Regenerated local signatures file | signature regeneration tool | construction of the signature database of subsequent processes (IF-FLX-05), for the default destination only; a file written elsewhere through `SCOBELIX_SIGS_OUT` is never read by the decompilation (FR-SIG-46); operator, for the messages | file designated by `SCOBELIX_SIGS_OUT`, by default the file shipped in the package; messages on standard output | IF-FMT-05, IF-FMT-17 | signature resolution §5 (FR-SIG-44 to FR-SIG-46); parameterization §2 (FR-PARAM-06) |
| **IF-FLX-22** — Python package and version tag | package construction; versioning workflow | environment that installs Scobelix, including the build of the `scobelix` image of tarkastus_server, which clones the working branch (or a tag), installs the package and reads the `v<X.Y.Z>` tags to pin the version it publishes; remote repository | `scobelix` package built by poetry-core; version commit and git tag `v<X.Y.Z>` | IF-FMT-18 | integration §4 and §5 (FR-INT-19 to FR-INT-23, FR-INT-28 to FR-INT-31) |
| **IF-FLX-23** — Reference bytecodes of the test suite | test suite of the repository (`tests/fixtures/bytecode/*.hex` files) | test suite; smoke test of the build of the `scobelix` image of tarkastus_server, which decompiles `FunctionTraits.hex` | files of the cloned repository | IF-FMT-02 | integration §6 (FR-INT-34) |

*Contextual note: a database that is already complete and designated by `SCOBELIX_SIGDB` is not rebuilt and has no fingerprint in its name: a regenerated local signatures file, even at the default location, is not taken into account in it as long as this database remains in place (signature resolution §3, FR-SIG-12, FR-SIG-14; parameterization §6, FR-PARAM-28; architecture §8, FR-ARCH-74).*

*Contextual note: the specifications of this repository describe no integration with a particular calling program: in them, Scobelix is a standalone tool, which any program uses through its command or its Python interface (integration, preamble; outputs §4, FR-SOR-51). Its packaging as a Redis queue worker is carried by tarkastus_server, which launches the command and reads the combined payload (IF-FLX-13): the queue, the task message, the result and the events belong to the specification of tarkastus_server and are not flows of this repository.*

*Contextual note: the command writes its main output only once the input has been entirely processed; a process stopped from outside before that moment writes none of it. A caller that imposes a timeout must grant the global time budget plus a margin, which that budget does not bound (architecture §4, FR-ARCH-81).*

*Contextual note: the `--explain` flag writes intermediate steps to standard output before the main output: it makes flows IF-FLX-12 and IF-FLX-13 invalid, as they cease to be JSON (architecture §7, FR-ARCH-59).*

*Contextual note: the legacy Jenkins pipeline and shell script contained in the repository are not part of the integration contract and carry no flow of this document (integration §7, FR-INT-38).*

## 4. Flows by facade

The same capabilities are reached through two invocation facades, to which is added the satellite signature regeneration tool (architecture §2, §7 to §9); not all of them use the same flows.

| Facade | Incoming flows of its own | Outgoing flows of its own |
|---|---|---|
| `scobelix` command | IF-FLX-01 (arguments and environment), IF-FLX-02 (positional argument or standard input) | a single main output per input among IF-FLX-11 to IF-FLX-14, according to the precedence of the format flags; IF-FLX-15 in the combined payload only; IF-FLX-16 (with `--solidity` without `--combined-json` only), IF-FLX-17 and IF-FLX-18; profile file of IF-FLX-20 |
| Python interface | IF-FLX-02 and IF-FLX-03 (function parameters); the environment variables of IF-FLX-01, except `SCOBELIX_TIME_BUDGET`, never read by this facade, and except `SCOBELIX_ABI_ROOTS` and `SCOBELIX_SIGS_OUT`, reserved for the regeneration tool (FR-ARCH-29); the words `--verbose` and `--explain` of the host process arguments (FR-ARCH-58) | IF-FLX-19, whose objects carry IF-FLX-11, IF-FLX-12, IF-FLX-14 and IF-FLX-15; the disassembly, the bytecode and the in-memory functions, exposed by this facade alone; IF-FLX-17 under the control of the host program |
| Signature regeneration tool | IF-FLX-07; the `SCOBELIX_ABI_ROOTS` and `SCOBELIX_SIGS_OUT` variables of IF-FLX-01 | IF-FLX-21 |

Flows IF-FLX-05 and IF-FLX-06 are common to the two decompilation and generation facades, as are the writes of IF-FLX-20 other than the profile file (signature database, downloaded compilers, temporary directory of the validation). IF-FLX-04 exists only in address mode; IF-FLX-08 to IF-FLX-10 are used only by generation, validation and verification, all of which tolerate the absence of the compiler and of the EVM machines. IF-FLX-22 to IF-FLX-24 depend on no facade: they describe the distribution of the system, its test suite and its continuous integration.
