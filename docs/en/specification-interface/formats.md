# Data formats exchanged by Scobelix

This document groups the format of each piece of data exchanged between Scobelix, its environment and the other tools of the Dowsers ecosystem: the command line, the Python interface, the data read (Ethereum node, signatures, Solidity compiler), the outputs of decompilation, the Solidity reconstruction and its verification report, the logs and the files written. Each `IF-FMT-NN` format is attached to the `IF-FLX-NN` flows of [flux.md](flux.md) that carry it.

Like [flux.md](flux.md), this is a consolidated view: the complete rule of each field (tolerated values, behavior on an absent or invalid value) remains stated by the cited `FR-…` requirement, in the functional specification or in the parameterization specification. The Python function names cited come from the [architecture traceability](../specification-architecture/architecture.md), the only part of the documentation that cites the code.

## 1. Command line

### 1.1 Arguments, environment and exit code

**IF-FMT-01** — arguments, environment variables and exit code of the `scobelix` command, which can also be invoked through the Python interpreter in module mode under the same name (flows IF-FLX-01 and IF-FLX-18; architecture §7, FR-ARCH-46).

| Argument | Form | Default | Role |
|---|---|---|---|
| Input | positional, exactly one | — | bytecode, address, comma-separated list or `-` (IF-FMT-02) |
| Forced bytecode | `--bytecode` | absent | makes a 42-character argument be read as a bytecode (FR-ARCH-48) |
| Function filter | `--function <préfixe>` | empty: all functions | decompiles only the functions whose displayed name starts with this prefix (FR-ARCH-09, FR-ARCH-54) |
| Logging level | `-v <niveau>` | INFO (20) | level name, case-insensitive, or integer (FR-ARCH-51) |
| JSON AST | `--json` | text | main output IF-FMT-11 |
| Solidity reconstruction | `--solidity` | text | main output IF-FMT-13 |
| Combined payload | `--combined-json` | text | main output IF-FMT-12 |
| Validation | `--validate-solidity` | absent | compiles the generated code; status in IF-FMT-12 or IF-FMT-15 |
| Verification | `--verify` | absent | generates with the verification loop; report IF-FMT-14 |
| Verification duration | `--verify-timeout <secondes>` | 300 | total duration of the loop, strictly positive and finite number |
| Target version | `--target-solc X.Y.Z` | chosen by the generator (FR-SOL-09) | compiler version the code is written for |
| Compiler download | `--allow-solc-download` | variable `SCOBELIX_ALLOW_SOLC_DOWNLOAD` | allows IF-FLX-09 |
| Rewrite level | `--idiom-level` | `full` | `full` or `exact` |
| Global time budget | `--time-budget <secondes>` | variable `SCOBELIX_TIME_BUDGET`, otherwise none | bounds the decompilation of each input; strictly positive and finite number (FR-ARCH-78) |
| Profile | `--profile` | absent | writes `scobelix.prof`; no effect on a list of inputs (FR-ARCH-52, FR-ARCH-53) |
| Diagnostics | `--verbose`, `--explain` | absent | active by the sole presence of the word among the process arguments (FR-ARCH-58) |

The format flags follow a strict precedence: `--combined-json` prevails over `--solidity`, which prevails over `--json`, which prevails over text; a single main output is produced per input (FR-ARCH-55). Any unambiguous abbreviation of a declared option is accepted; an undeclared option or an ambiguous abbreviation is rejected (FR-ARCH-60).

*Contextual note: the options `--validate-solidity`, `--verify`, `--verify-timeout`, `--target-solc`, `--allow-solc-download` and `--idiom-level` used without `--solidity` are ignored without any message, their values still being checked (architecture §7, FR-ARCH-56).*

| Environment variable | Default | Role | Requirement |
|---|---|---|---|
| `PANORAMIX_FUNCTION_TIMEOUT` | 720 | budget, in seconds, for the decompilation of a function | FR-ARCH-21 |
| `PANORAMIX_VM_RUN_TIMEOUT` | 600 | budget, in seconds, for the symbolic execution of a function | FR-ARCH-22 |
| `PANORAMIX_WHILES_TIMEOUT` | 600 | limit, in seconds, for the simplification of a function | FR-ARCH-23 |
| `PANORAMIX_LOADER_TIMEOUT` | 120 | budget, in seconds, for the discovery of functions | FR-ARCH-24 |
| `PANORAMIX_MAX_NODE_COUNT` | 500000 | maximum number of exploration nodes per symbolic execution | FR-ARCH-26 |
| `SCOBELIX_TIME_BUDGET` | none | global time budget of the command, in the absence of `--time-budget` | FR-ARCH-78 |
| `WEB3_PROVIDER_URI` | none | Ethereum node endpoint, read by the Ethereum access library | FR-ARCH-28 |
| `SCOBELIX_SIGDB` | file in the user cache directory | signature database file | FR-ARCH-30 |
| `SCOBELIX_SOLC_DIR` | none | compiler directory consulted first and destination of downloads | FR-ARCH-30 |
| `SCOBELIX_ALLOW_SOLC_DOWNLOAD` | refusal | allows the download when it is `1`, `true`, `yes` or `on` | FR-ARCH-30 |
| `SCOBELIX_ABI_ROOTS` | empty | directories scanned by the regeneration tool, separated by colons | FR-ARCH-29, FR-SIG-37 |
| `SCOBELIX_SIGS_OUT` | local signatures file of the package | file written by the regeneration tool | FR-ARCH-29, FR-SIG-44 |

The `PANORAMIX_*` variables are read only once, when the system is loaded; a zero value of a time budget disables the corresponding limit, a non-integer value causes an error as soon as the system is loaded (FR-ARCH-20, FR-ARCH-25, FR-ARCH-27). No configuration file is read (architecture §4).

*Contextual note: two prefixes coexist: the per-stage budgets keep the `PANORAMIX_` prefix inherited from the upstream tool, the variables specific to the system carry the `SCOBELIX_` prefix (architecture §4).*

| Exit code | Meaning (FR-ARCH-61) |
|---|---|
| 0 | main output produced — including when functions are among the failures, when verification or validation could not run and, with `--combined-json`, when the Solidity generation failed or was discarded by the global budget (key `solgen_error`) |
| 1 | any other uncaught exception (invalid logging level, invalid address, Ethereum node error); with `--solidity` without `--combined-json`, exception of the generation or of the validation, generation skipped or interrupted by the global budget; an exception trace is written to the error output |
| 2 | argument parser error (missing positional argument, undeclared option, ambiguous abbreviation, rejected value, rejected time budget); invalid input, which is not a hexadecimal string |

The signature regeneration tool is invoked as a dedicated module of the package (`scobelix.tools.build_local_sigs` according to the traceability); it reads no argument, is driven only by `SCOBELIX_ABI_ROOTS` and `SCOBELIX_SIGS_OUT` and, when the former is absent or empty, prints a help message on the standard output (variable to set, example invocation) then terminates normally without writing any file (architecture §9, FR-ARCH-75, FR-ARCH-76; signature resolution §5, FR-SIG-36).

### 1.2 Input to decompile

**IF-FMT-02** — runtime bytecode or contract address (flow IF-FLX-02 and, for the reference bytecodes of the test suite, IF-FLX-23). Only a runtime bytecode is accepted: neither source code nor ABI; a creation bytecode would be decompiled as is (FR-ARCH-04). A reference bytecode is a runtime bytecode written on a single hexadecimal line, without `0x` prefix or final line break (integration §6, FR-INT-34).

| Form | Recognized by | Rule | Requirement |
|---|---|---|---|
| Hexadecimal bytecode | argument of a length other than 42 characters, or `--bytecode`; content of the standard input; parameter of the decompilation function, which also accepts a byte sequence | two digits per byte, lowercase or uppercase, optional `0x` or `0X` prefix, surrounding whitespace ignored | FR-ARCH-07, FR-DEC-03 |
| Contract address | argument of exactly 42 characters without `--bytecode`; decompilation-by-address function | alphanumeric characters only; converted to lowercase then to checksum format, a conversion that rejects a string that is not a valid hexadecimal address; only then triggers IF-FLX-04 | FR-ARCH-48, FR-INT-02 |
| List | argument containing at least one comma | elements processed successively in the same process, without trimming their spaces; an error interrupts the following ones | FR-ARCH-50 |
| Standard input | value `-` | entire content read, surrounding whitespace removed, always treated as a bytecode | FR-ARCH-49 |
| Empty code | empty string, or bytecode reduced to the compiler metadata block | "no code" result, without error | FR-ARCH-14 |

An invalid input is rejected before any analysis, with one of the following reasons (FR-DEC-04):

| Reason | Case |
|---|---|
| `not hexadecimal: '<caractère>' at position <n>` | non-hexadecimal character, including internal whitespace |
| `odd number of hex digits (<n>): the last byte is incomplete` | odd number of digits |
| `expected a hex string, got <type>` | input that is neither a string nor a byte sequence (Python interface) |

## 2. Python interface

**IF-FMT-03** — public functions and result objects of the Python programming interface (flows IF-FLX-03 and IF-FLX-19; architecture §8).

| Capability | Function | Inputs | Return | Requirement |
|---|---|---|---|---|
| Decompilation of a bytecode | `decompile_bytecode()` | bytecode (IF-FMT-02); optional function name prefix; optional named parameter `time_budget`, in seconds | decompilation result | FR-ARCH-62 |
| Decompilation of an address | `decompile_address()` | address (IF-FMT-02); same optional parameters | decompilation result | FR-ARCH-62 |
| Solidity generation | `generate_solidity()` | decompilation result, or only its JSON AST in degraded mode; named parameters `verify`, `target_solc`, `idiom_level`, `budget`, `allow_solc_download`, `contract_name` | generation result | FR-ARCH-66, FR-SOL-05 |
| Validation | `validate()`, `validate_solidity()` | generation result, or source text; download authorization, timeouts, preferred version, path of an imposed compiler | validation result | FR-ARCH-67 |
| Verification loop budget | `SearchBudget` | `time_limit` (300 s by default, no limit if zero), `max_rounds` (20), `l4` (true, false or null), `l4_max_size` (4096 bytes), `verify` (verifier budget) | value of the `budget` parameter of `generate_solidity()`, which also accepts a verifier budget or a dictionary of these fields | FR-ARCH-66, FR-SOL-71 |
| Verification | `verify()` | original runtime bytecode (bytes or hexadecimal), Solidity code, contract name; options of FR-ARCH-68 | report IF-FMT-14 | FR-ARCH-68 |
| Verification tooling | `available_backends()`, `installed_solcs()`, `find_solc()`, `compile_standard_json()`; types `Budget`, `Settings`, `VerificationReport`, `LevelResult`, `FunctionReport`, `Verdict` | target version and download authorization; compilation sources and settings | list of available EVM machines; dictionary from version to path of the installed compilers; compiler path of a version; output of the in-memory compilation | FR-ARCH-68 |
| Proxy slots | `detect_proxy_slots()` | disassembled lines (position, mnemonic, immediate) | list of hints, in the format of `proxy_hints` (IF-FMT-11) | FR-ARCH-69 |
| Signature database | `lookup_function()`, `lookup_error()`, `lookup_event()` | 4-byte selector or 32-byte topic0: integer, hexadecimal string or, for a topic0, byte sequence | ranked list of candidates | FR-ARCH-74, FR-SIG-20 to FR-SIG-25 |
| Signature database management | `default_path()`, `ensure_built()`, `build()`, `SigDB`, `set_default()`, `function_selector()`, `event_topic()`, `canonical_type()`, `canonical_signature()` | location, sources, canonical signature or type | default location; database path, built only if it is not complete; build statistics; database opened read-only; selector or topic0; canonical form | FR-ARCH-73, FR-ARCH-74 |

Decompilation result object (FR-ARCH-63):

| Field | Type | Content |
|---|---|---|
| `text` | string | pseudo-code (IF-FMT-10) |
| `asm` | list of strings | disassembly, one string per instruction: `<position en hexadécimal>, <mnémonique>, <immédiat en hexadécimal>` (FR-DEC-11) |
| `json` | dictionary | AST (IF-FMT-11), guaranteed JSON-serializable, or `{}` (FR-ARCH-64) |
| `proxy_hints` | list of dictionaries | proxy slot hints, same objects as the key of the same name in the AST |
| `bytecode` | string | complete code in hexadecimal without prefix, metadata block included |
| `metadata` | dictionary or null value | compiler metadata, same object as the key of the same name in the AST |
| `dispatcher` | dictionary or null value | dispatch analysis, same object as the key of the same name in the AST |
| `functions` | dictionary | identifier of each decompiled function to its in-memory function object, which carries its exact trace and its payability |
| `time_budget` | object or null value | state of the global time budget: duration in seconds, exhaustion, identifiers of the functions left aside |

Generation result object (FR-ARCH-66, FR-SOL-08); it converts to JSON:

| Field | Type | Content |
|---|---|---|
| `solidity` | string | generated code (IF-FMT-13) |
| `confidence` | dictionary | identifier of each function to `high`, `medium`, `low` or `none` |
| `warnings` | list of strings | generator warnings (FR-SOL-63) |
| `functions` | dictionary | per-function table, in the format of `solgen_functions` (IF-FMT-12) |
| `target_solc` | string | target compiler version |
| `verification` | report or null value | verification report (IF-FMT-14), null when no verification was possible |
| `storage_layout` | list of objects | declared state variables, in slot order: `name`, `slot`, `offset`, `type`, `public`, `id`, `encoding`, `bytes` |

The result also carries the contract name, the original compiler and the requested rewrite level (FR-SOL-08).

Validation result object (FR-ARCH-67):

| Field | Type | Content |
|---|---|---|
| `status` | string | `valid`, `invalid` or `skipped` |
| `errors` | list of strings | compiler error lines (FR-SOL-56) |
| `warnings` | list of strings | compiler and validation warnings |
| `solc_version` | string or null value | version used, if known |
| `via_ir` | boolean | true when only the IR pipeline accepts the text |
| `out_of_time` | boolean | true when the total timeout cut a compiler run short or left none for the second compilation |

A signature candidate describes its signature in the manner of an ABI entry: kind, name, parameters (name, canonical type, components of a tuple, `indexed` flag of an event), return types and mutability of a function (value absent if unknown), `anonymous` flag of an event, `selector` key on 8 hexadecimal digits or `topic0` on 64; it also carries its canonical signature, the list of its sources and the marks "generic names", "untyped" and "library" (FR-SIG-25).

Errors and call constraints:

| Situation | Effect | Requirement |
|---|---|---|
| Invalid input | dedicated error, subclass of the standard value error | FR-ARCH-70 |
| Global time budget rejected (zero, negative, infinite, non-numeric, boolean) | value error, raised before the discovery of functions | FR-ARCH-78 |
| Unknown rewrite level, target version that is not `X.Y.Z`, contract name rejected by the compiler | value error | FR-ARCH-66 |
| Invalid address, Ethereum node error | exception propagated without retry | FR-ARCH-44 |
| Compiler not found, code rejected by the compiler, EVM machine unavailable | dedicated errors of the verification tooling: `SolcNotFound`, `CompilationError`, `BackendUnavailable` | FR-ARCH-68 |
| Failure of a function, function left aside by the global budget | normal return; function listed in `problems` of the AST | FR-ARCH-70 |
| Call outside the main thread of execution | no exception, but all functions end up among the failures | FR-ARCH-71 |

*Contextual note: successive calls in the same process share caches and the set of storage slots already named, which can influence the naming of the following decompilations; a caller that requires strictly independent results launches one process per decompilation (architecture §6, FR-ARCH-40).*

## 3. Data read

### 3.1 Ethereum node

**IF-FMT-04** — exchange with the Ethereum node in address mode, the only network exchange of the system apart from the authorized download of a compiler (flow IF-FLX-04).

| Element | Content | Requirement |
|---|---|---|
| Endpoint | that of `WEB3_PROVIDER_URI` (scheme `http`/`https`, `ws`/`wss`, or `file` for an IPC socket), then the default local endpoints (IPC socket, HTTP, WebSocket); the first one reachable is retained | FR-INT-04 |
| Request | standard JSON-RPC method for reading the code of an account, for the address in checksum format and the latest block | FR-INT-02, FR-INT-03, FR-INT-06 |
| Response | runtime bytecode in hexadecimal, decompiled like a directly supplied bytecode; an account without code gives the "no code" result | FR-INT-03, FR-INT-06 |
| Errors | propagated to the caller without transformation, without retry or timeout of their own | FR-INT-05 |

### 3.2 Signature data

**IF-FMT-05** — the three signature files shipped in the package, and the file that the regeneration tool writes (flows IF-FLX-05 and IF-FLX-21; parameterization §1 to §4).

| File | Container | Key of an entry | Kinds | Requirement |
|---|---|---|---|---|
| `local_sigs.json` (local signatures) | a single JSON object, selector to entry | function selector | functions only | FR-PARAM-04 to FR-PARAM-08 |
| `extra_sigs.json` (organized signatures) | a single JSON object whose `abi` key is a list of ABI entries; the `format` and `description` keys are free | none: each entry is filed under the hash of its own signature | `function`, `event`, `error` | FR-PARAM-09 to FR-PARAM-12 |
| `abi_dump.xz` (compressed dump) | xz archive of UTF-8 JSON Lines, one object per line carrying `selector` and `abi` | `selector`, 4-byte key; for an event, the first 4 bytes of its topic0 | `function`, `event`, `error`, or untyped signature | FR-PARAM-13 to FR-PARAM-19 |

A key is a hexadecimal integer of at most 4 bytes, optional `0x` prefix and case-insensitive; the recommended form is `0x` followed by 8 lowercase digits (FR-PARAM-01). The canonical signature is written `nom(t1,t2,…)`, without spaces or parameter names, type aliases being replaced by their canonical form (FR-PARAM-02). Fields of an entry (FR-PARAM-03, FR-PARAM-10, FR-PARAM-11, FR-PARAM-14, FR-PARAM-15):

| Field | Type | Mandatory | Role |
|---|---|---|---|
| `name` | string, identifier | yes | name of the function, event or error |
| `inputs` | list of parameters | no — absent: no parameters | parameters |
| `inputs[].type` | string | yes | parameter type (FR-PARAM-02) |
| `inputs[].name` | string | no — may be empty | parameter name |
| `inputs[].components` | list of parameters | for a `tuple` type | components of the tuple |
| `inputs[].indexed` | boolean | no — absent: not indexed | indexed parameter of an event |
| `type` | `function`, `event` or `error` | yes in `extra_sigs.json`; in the dump, absent or other: untyped signature; not applicable in `local_sigs.json` | kind of the entry |
| `outputs` | list of parameters | no — absent: return types and mutability unknown | return types of a function |
| `stateMutability` | `pure`, `view`, `nonpayable` or `payable` | no — otherwise, legacy flags `constant` and `payable` | mutability of a function |
| `anonymous` | boolean | no | anonymous event |

The other fields (`internalType`, `gas`…) are ignored. Form of an entry of the local signatures file (FR-PARAM-04):

```json
{
  "<sélecteur>": {
    "name": "<nom>",
    "inputs": [{"type": "<type>", "name": "<nom du paramètre>"}]
  }
}
```

The file written by the regeneration tool is sorted by key at all levels, indented by two spaces, encoded in UTF-8 with non-ASCII characters escaped, and without a final line break; its keys have the form `0x` followed by 8 lowercase digits and its unnamed parameters are called `param<k>` (FR-PARAM-06, FR-SIG-41). The tool entirely replaces the previous content and ends with the message `wrote <fichier> with <N> signatures (<C> conflicts skipped)` on the standard output; a nonexistent directory produces `warning: <répertoire> does not exist, skipping` there (FR-SIG-38, FR-SIG-44, FR-SIG-45). Without a directory to scan, the standard output carries only the help message of IF-FMT-01, which begins with `SCOBELIX_ABI_ROOTS is not set - nothing to scan.` (text observed in the code), and no file is written (FR-SIG-36).

*Contextual note: a local or organized signatures file that is not valid JSON, like a truncated dump archive, makes the signature database unavailable for all sources, and not for that file alone (parameterization §2 to §4, FR-PARAM-07, FR-PARAM-09, FR-PARAM-19).*

*Contextual note: the regeneration tool computes the selector on the types as written, without canonicalizing them: a function written with `uint` receives a key that is not the selector of its canonical signature, and its entry is rejected when the database is built (parameterization §5, FR-PARAM-26). A scan in which no directory exists writes an empty file, which replaces the shipped file when `SCOBELIX_SIGS_OUT` is not defined (signature resolution §5).*

### 3.3 Signature database

**IF-FMT-06** — signature database file (flows IF-FLX-06 and IF-FLX-20).

| Element | Content | Requirement |
|---|---|---|
| Name | `sigdb-<schéma>-<empreinte>.sqlite`; current schema 2; fingerprint of 16 hexadecimal digits, derived from the schema version and from the content of each source | FR-SIG-09 |
| Location | file of `SCOBELIX_SIGDB` when it is defined, the only location then tried, without fallback; otherwise user cache directory of the `scobelix` application (on Linux `~/.cache/scobelix`, or the `scobelix` subdirectory of `XDG_CACHE_HOME`) and, failing a usable cache, private directory `scobelix-<uid>` of the temporary directory, permissions 0700 | FR-INT-13, FR-INT-14, FR-SIG-14, FR-SIG-16 |
| Nature | SQLite database whose metadata table `meta` indicates `schema` = `2` and `complete` = `1`, and records the data fingerprint, the build date and the build statistics | FR-PARAM-28, FR-SIG-12 |
| Namespaces | functions, untyped signatures included (4-byte key); events (full 32-byte topic0); errors (4-byte key) | FR-SIG-04 |
| Neighboring files | exclusive lock `<nom>.lock`; temporary file atomically renamed in place of the database | FR-SIG-11 |
| Opening | read-only and immutable, without lock or journal; several processes read it simultaneously | FR-SIG-13 |

A file designated by `SCOBELIX_SIGDB` that is not a signature database (data file, SQLite database of another program, unreadable database, directory) is never replaced or modified: the database is then unavailable and the decompilation continues without names (FR-PARAM-29, FR-SIG-15, FR-SIG-19).

### 3.4 ABI files of the regeneration tool

**IF-FMT-07** — JSON files read by the regeneration tool (flow IF-FLX-07; parameterization §5). Their name begins with `abi` and ends with `.json`; they are read in UTF-8, at any depth under the designated directories (FR-PARAM-20, FR-PARAM-21).

| Form of the content | Reading | Requirement |
|---|---|---|
| (a) list of ABI entries | entries of type `function` that have a non-empty name | FR-PARAM-22, FR-PARAM-23 |
| (b) object whose `abi` key is a list of ABI entries | as (a) | FR-PARAM-22, FR-PARAM-23 |
| (c) object whose `result` key is an object whose `abi` key is a list of ABI entries | as (a) | FR-PARAM-22, FR-PARAM-23 |
| (d) any other JSON object | character strings parsed as text, at any depth: `function <nom>(<paramètres>)`, `<nom>(<paramètres>)` or `<type>:<nom>` | FR-PARAM-22, FR-PARAM-27 |

Each parameter carries a `type` and, for a tuple, the `components` list; the accepted types are those of FR-PARAM-24, and a function with a parameter of an unaccepted type is ignored entirely (FR-PARAM-25). Any non-conforming file, entry or signature is ignored without a message (FR-SIG-40).

*Contextual note: a block explorer response whose `result` key contains the ABI as a JSON string falls under form (d) and in practice produces no signature; it must be converted into one of forms (a) to (c) (parameterization §5).*

### 3.5 Solidity compiler

**IF-FMT-08** — what the system expects from the `solc` binary, launched as a child process (flow IF-FLX-08; integration §2.1).

| Invocation | Input | Expected output | Usage | Requirement |
|---|---|---|---|---|
| `--version` | — | output containing `Version: X.Y.Z`, without prerelease suffix | identification of each candidate, never from its name | FR-INT-07, FR-INT-08 |
| `--standard-json` | JSON document on the standard input | JSON result on the standard output | generation and verification, which compile in memory | FR-INT-07, FR-INT-18 |
| `--bin <fichier>` | file `Decompiled.sol` of a temporary directory | non-zero exit code on failure; diagnostics on the error output, lines beginning with `Error` or `Warning` | validation | FR-INT-07, FR-SOL-53, FR-SOL-56 |
| `--via-ir --optimize --bin <fichier>` | same file; version at least 0.8.13 | as `--bin` | second compilation when the first reports "Stack too deep" | FR-INT-07, FR-SOL-54 |

The installed compilers are searched in the order of FR-INT-08 (`SCOBELIX_SOLC_DIR`, application cache, directories of the usual version managers, `PATH`); a script is never retained. The version used is chosen according to FR-INT-09; failing a compiler, the stage is declared impossible (validation `skipped`, level L0 `skipped`). Each validation run is bounded to 30 seconds by default (FR-SOL-53).

### 3.6 Official compiler binaries

**IF-FMT-09** — HTTPS exchanges with `https://binaries.soliditylang.org`, on authorization only (flow IF-FLX-09; integration §2.1, FR-INT-10).

| Exchange | Request | Data read |
|---|---|---|
| List of versions | `list.json` of the directory of the current platform: `linux-amd64`, `macosx-amd64` or `windows-amd64` | name of the binary of the requested version and its SHA-256 fingerprint |
| Binary | binary of the version, in the same directory | file whose SHA-256 fingerprint is checked against the list, then the announced version against the requested version |

The binary is installed only after these two checks, by an atomic rename, under the name `solc-<version>` in `SCOBELIX_SOLC_DIR` or, failing that, in the `solc` directory of the user cache directory. The requests carry a `User-Agent` header specific to the system.

## 4. Outputs of the decompilation

### 4.1 Text pseudo-code

**IF-FMT-10** — text in the style of the upstream tool (flow IF-FLX-11; outputs §2). Its detailed syntax — statements (outputs §2.3, FR-SOR-14 to FR-SOR-25) and expressions (outputs §2.4, FR-SOR-26 to FR-SOR-33) — is not repeated here; only its organization is.

| Block, in order | Form | Presence | Requirement |
|---|---|---|---|
| Header | line `# Palkeoramix decompiler. `, trailing space included | always, except for empty code | FR-SOR-03 |
| Proxy slots | comment block `Detected known proxy storage slot(s):`, one line per hint | at least one recognized slot | FR-SOR-04 |
| Failures | comment block `I failed with these: `, one line per failed function | at least one failure | FR-SOR-05 |
| Constants | one line `const <nom> = <valeur>` per constant | if there are any | FR-SOR-06 |
| Storage | line `def storage:`, then one line `<nom> is <type> at storage <emplacement>` per definition | at least one definition | FR-SOR-07 |
| Getters, then regular functions | header `def <nom>[ payable]: <commentaire>`, body indented by two spaces then by four per level; separator `Regular functions` between the two groups | depending on the contract | FR-SOR-06, FR-SOR-08, FR-SOR-11, FR-SOR-12 |
| Time limit mark | line `# (simplification stopped at its time limit: exact, not fully simplified)` before the regular function concerned | simplification stopped | FR-SOR-09 |
| Empty code | sole line `# No code found for this contract.`, without header | empty bytecode or reduced to its metadata | FR-SOR-10 |

The name of a function is `nom(type nom, …)`, `_fallback(?)` for the fallback function or `_receive(?)` for the receive function; a selector without a known signature gives `unknown` followed by its eight hexadecimal digits, completed by the inferred parameters (FR-SOR-11, FR-SIG-26 to FR-SIG-28).

The text always contains ANSI color escape sequences, whether it is intended for a terminal or not; a consumer that wants plain text removes them (FR-SOR-34).

*Contextual note: the inherited header does not carry the name of the system (architecture §1, FR-ARCH-05). The pseudo-code is an interpretation: unreported readability heuristics apply to it (decompilation pipeline §9.1, FR-DEC-91). An inherited rule displays a multiple of 86,400 in the form `<n> * 24 * 3600` where n is a number of hours, that is 24 times the actual value; the JSON AST keeps the exact value (outputs §2.4, FR-SOR-32).*

### 4.2 JSON AST

**IF-FMT-11** — JSON object with six keys, in the order of the table (flow IF-FLX-12; outputs §3, FR-SOR-35). With `--json`, it is printed indented by two spaces, non-ASCII characters escaped, followed by a line break (FR-SOR-45). It is the empty object `{}`, without any key, for an empty bytecode and in case of serialization failure (FR-SOR-44).

| Key | Type | Content | Requirement |
|---|---|---|---|
| `problems` | object | identifier of each failed function to its displayed name; empty in the absence of failure | FR-SOR-36 |
| `stor_defs` | list | storage definitions, quadruplets `["def", <nom>, <emplacement>, <type>]` | FR-SOR-37 |
| `functions` | list of objects | one entry per successfully decompiled function | FR-SOR-38 |
| `proxy_hints` | list of objects | recognized proxy slot hints | FR-SOR-41 |
| `metadata` | object or `null` | compiler metadata | FR-SOR-42 |
| `dispatcher` | object | dispatch analysis | FR-SOR-43 |

The identifier of a function is `_fallback`, `_receive`, or a selector written `0x` followed by eight lowercase hexadecimal digits (FR-SOR-36).

In `stor_defs`, the slot is an integer and the type is one of the forms `["mapping", T]`, `["array", T]` or `["mask", <taille>, <décalage>]`, T being a size in bits, the string `"struct"` or `["struct", <N>]`.

*Contextual note: `stor_defs` is a list, empty if no storage is accessed, but is the empty object `{}` when the reconstruction of the storage failed: a consumer must accept both types (outputs §3, FR-SOR-37).*

Entry of `functions`, keys in this order (FR-SOR-38 to FR-SOR-40):

| Key | Type | Content |
|---|---|---|
| `hash` | string | function identifier |
| `name` | string | displayed name |
| `color_name` | string | name with colored parameter names |
| `abi_name` | string | `nom(type,type)`, `_fallback(?)` or `_receive(?)` |
| `length` | pair of integers | `[nombre de lignes, nombre de caractères]` of the function text, color sequences included |
| `getter` | expression or `null` | expression read by the getter |
| `const` | statement or `null` | return statement of the constant |
| `payable` | boolean | the function accepts a value |
| `print` | string | function text as displayed, with colors |
| `trace` | list | unfolded tree trace of the display view |
| `params` | object | offset of the parameter, as a decimal string (`"4"`, `"36"`), to the pair `[<type>, <nom>]` |
| `time_limited` | `true` | present only when the simplification was stopped by its time limit |

The `trace` key uses the vocabulary of the intermediate representation — statements `if`, `while`, `continue`, `require`, `setvar`, `setmem`, `store`, `log`, `call`, `return`, `revert`, `undefined`…, expressions `mask_shl`, `stor`, `cd`, `mem`, `param`… — defined by the decompilation pipeline §11 (FR-DEC-100 to FR-DEC-107). On serialization, tuples become lists, `None` becomes the value `null`, and any non-native object becomes its textual representation (FR-SOR-39, FR-DEC-108).

*Contextual note: `trace` must not be taken for the exact semantics of the function: it is the display trace, to which the readability heuristics apply; the exact trace is exposed only by the in-memory functions of the Python interface (outputs §3, FR-SOR-39).*

*Contextual note: the AST writes its integers in decimal, with no length limit; a code copy of about 1,786 bytes or more becomes in it an integer of more than 4,300 digits, which recent Python interpreters refuse to convert by default. A consumer written in Python must raise this limit, or read these numbers in another form, in order to parse IF-FMT-11 as well as IF-FMT-12 (outputs §4).*

Entry of `proxy_hints` (FR-SOR-41):

| Key | Type | Content |
|---|---|---|
| `line` | integer | position of the instruction |
| `slot` | string | constant in lowercase hexadecimal, prefixed with `0x` |
| `name` | string | slot name (`eip1967.proxy.implementation`, `eip1967.proxy.admin`, `eip1967.proxy.beacon`, `PROXIABLE`) |
| `description` | string | slot description (FR-STOR-38) |

`metadata` object, keys in this order (FR-SOR-42):

| Key | Type | Content |
|---|---|---|
| `compiler` | string | `solc` or `vyper` |
| `version` | string or `null` | exact version `X.Y.Z` when the block indicates it |
| `version_range` | pair or `null` | `[minimum, maximum]` when only a range can be deduced |
| `prerelease` | string or `null` | full text of a prerelease version |
| `hash_kind` | string or `null` | `ipfs`, `bzzr0` or `bzzr1` |
| `hash` | string or `null` | hash in hexadecimal |
| `experimental` | boolean | `experimental` flag of the metadata block |
| `offset`, `length` | integers | position and size in bytes of the block in the bytecode |
| `raw` | object | decoded content of the block, byte strings in hexadecimal |

`dispatcher` object, keys in this order (FR-SOR-43):

| Key | Type | Content |
|---|---|---|
| `selectors` | list of objects | per selector: `selector`, `function`, `target`, `callvalue_hoisted` |
| `fallback` | object | `function`, `target`, `kind` (`nomatch`, `short`, `empty` or `whole_code`), `present`, `default_revert`, `consistent` |
| `receive` | object or `null` | `function`, `target`, `kind` |
| `callvalue_hoisted` | boolean | test of the transferred value hoisted above the dispatcher for all selector entry points (FR-DEC-20) |
| `regular` | boolean | false when an exit had to begin at a condition or an instruction that the dispatcher does not recognize (FR-DEC-15) |
| `exits` | list of objects | dispatcher exits: `kind`, `target`, `function` |
| `guard_reverts` | integer | analysis counter, whose meaning the specification does not state |
| `duplicates` | list of objects | selectors reached with another target: `selector`, `target`, `ignored_target` |

A code without selector dispatch gives an empty `selectors` list and a fallback function of kind `whole_code` at position 0.

### 4.3 Combined JSON payload

**IF-FMT-12** — single JSON object printed per input on a single line, without indentation, separators `, ` and `: `, non-ASCII characters and color sequences escaped, followed by a single line break (flow IF-FLX-13; outputs §4, FR-SOR-46). It is the generic integration contract of the system (FR-SOR-51). The keys appear in the order of the table.

| Key | Type | Presence | Content | Requirement |
|---|---|---|---|---|
| `text` | string | always | pseudo-code (IF-FMT-10), colors included | FR-SOR-47 |
| `json` | object | always | AST (IF-FMT-11), possibly `{}` | FR-SOR-47 |
| `solidity` | string | with `--solidity` | generated code (IF-FMT-13); empty string when the generation failed | FR-SOR-48, FR-SOR-64 |
| `solgen_confidence` | object | with `--solidity` | identifier of each function to `high`, `medium`, `low` or `none` | FR-SOR-48 |
| `solgen_warnings` | list of strings | with `--solidity` | generator warnings | FR-SOR-48 |
| `solgen_functions` | object | with `--solidity` | per-function table, below | FR-SOR-49 |
| `solgen_verification` | object | with `--solidity --verify` | verification report (IF-FMT-14) completed with the `search` key | FR-SOR-50 |
| `solgen_validation` | object | with `--solidity --validate-solidity` | three keys: `status` (`valid`, `invalid` or `skipped`), `errors`, `warnings` | FR-SOR-48 |
| `solgen_error` | string | only after a failure of the generation or of the validation | failure message, below | FR-SOR-64 |
| `time_budget` | object | only under a global time budget | state of the budget, below | FR-SOR-65 |

Entry of `solgen_functions`, per function identifier — `0x` followed by the selector, `_fallback` or `_receive` (FR-SOR-49; meaning in Solidity generation §1, FR-SOL-08):

| Field | Content |
|---|---|
| `name`, `signature`, `selector`, `kind` | declared name and signature (null for a routed function, the fallback and the receive); selector `0x…` (null for the fallback and the receive); kind `function`, `fallback` or `receive` |
| `routed`, `payable`, `mutability` | routed function, value acceptance, declared mutability |
| `tier`, `passes`, `disabled_passes` | level `exact`, `idiomatic` or `partial`; rewrites applied; rewrites withdrawn by the verification |
| `verdict`, `calls`, `coverage` | `unverified` or a verdict of IF-FMT-14; number of calls compared and coverage obtained (0 and null without verification) |
| `flags`, `guards` | indicators of the function; those for which the static guards left it exact (FR-SOL-60) |
| `folded` | declaration whose generated accessor replaces the function, null otherwise |
| `abi`, `arith`, `loops`, `naming`, `modifiers` | observations of the corresponding rewrites, null when they did nothing |
| `confidence` | `high`, `medium`, `low` or `none` (FR-SOL-62) |
| `counterexample`, `reason` | present only when the verification found a difference, or gave a reason |

`flags` and `guards` are lists of strings. The indicators that keep the function exact, and can therefore appear in `guards`, are `problem`, `unstructured`, `loop_exit_unstructured`, `wide_int`, `code_unknown`, `json_trace`, `json_storage_ambiguous` and `engine:*`; the other indicators are `label_lowered`, `arr_expanded`, `codecopy_blob`, `signature_rejected`, `signature_name_reserved`, `dispatcher_inconsistent`, `dispatcher_duplicate`, `abi:*`, `anonymous_event_form` and `time_limited` (FR-SOL-60). A function on which the decompiler failed, written as a function that reverts, carries `problem` and `unstructured` (FR-SOL-21).

`solgen_warnings` contains the generator warnings in the order of FR-SOL-63. Several have a fixed form, including `<n> function(s) kept in exact form by the static guards (risk flags): <clés>` (FR-SOL-60), `the decompiler failed on <n> function(s), written as stubs that revert: <clés>` (FR-SOL-21) and those of the verification, which begin with `verification` (FR-SOL-66 to FR-SOL-71); any list of keys there is limited to its first eight elements, followed by `, ...` when there are more (FR-SOL-63).

Generation failure (FR-SOR-64): the requested set of keys remains present, empty — `solidity` is the empty string, `solgen_confidence` and `solgen_functions` the empty object, `solgen_warnings` the list reduced to the message — and `solgen_error` carries this message:

| Cause | Value of `solgen_error` |
|---|---|
| Exception of the generation, verification included, or of the validation | `<type de l'exception>: <texte de l'exception>` |
| Generation skipped by the global time budget | `time budget exhausted before the Solidity generation` |
| Generation interrupted by the global time budget | `Solidity generation interrupted by the time budget` |

Fallback objects published in this case, and report published when no verification could be established (FR-SOR-50, FR-SOR-64):

```json
{
  "solgen_verification": {"passed": false, "levels": {}, "summary": {}, "functions": {}, "warnings": ["<message>"]},
  "solgen_validation": {"status": "skipped", "errors": [], "warnings": ["<message>"]}
}
```

An exception of the validation alone keeps the generated code and the other keys. A validation that the global budget did not leave time to launch produces no `solgen_error`: its status `skipped` and its warning `time budget exhausted before the Solidity validation` are enough.

`time_budget` object (FR-SOR-65):

| Key | Type | Content |
|---|---|---|
| `seconds` | decimal number | budget, in seconds (for example `240.0`) |
| `exhausted` | boolean | true when the budget ran out before the end of the work or cut a stage short |
| `skipped` | list of strings | identifiers of the functions left aside, in the format of the keys of `problems`, in the order in which the decompilation reached them |

The combined payload is the only output that exposes the state of the budget; the functions left aside also appear in `problems`.

*Contextual note: the identifiers of the fallback and of the receive differ from one table to another: `_fallback` and `_receive` in the AST, `solgen_confidence`, `solgen_functions` and `time_budget`, but `fallback` and `receive` in the `functions` table of the verification report (outputs §4 and §6, FR-SOR-49 and FR-SOR-56).*

## 5. Solidity reconstruction and verification

### 5.1 Solidity code

**IF-FMT-13** — Solidity 0.8 source text: one contract, preceded where applicable by the interfaces of the rewritten calls (flow IF-FLX-14; Solidity generation §2, FR-SOL-12). The translation of each construct is specified by Solidity generation §3 and §4; only the elements that a consumer can read mechanically are repeated here.

| Element | Form | Requirement |
|---|---|---|
| First line | `// SPDX-License-Identifier: UNLICENSED` | FR-SOL-10 |
| Header comment | `// Reconstructed from runtime bytecode by Scobelix (solgen v2).`, then the lines `original compiler`, `target compiler`, `idiom level`, `entry points`, `not decompiled` where applicable, and `verification` or the verification summary; legend of the labels | FR-SOL-11, FR-SOL-72 |
| Directives | `pragma solidity ^<V>;`, V at least 0.8.2; `pragma abicoder v1;` when the original decoder is judged to be v1 | FR-SOL-10 |
| Contract | line `/// @custom:scobelix reconstructed tier=<niveau demandé>`, then `contract <nom> {`; name `Decompiled` by default | FR-SOL-12, FR-SOL-05 |
| Named entry point | external function carrying the name and the types of the retained signature | FR-SOL-13 |
| Routed entry point | private function `_fn_<sélecteur>`, called by the fallback function after a `msg.sig` test | FR-SOL-16, FR-SOL-17 |
| Entry point folded into an accessor | declaration `<type> public <nom>` or `<type> public constant <nom> = <valeur>;`, with no function or labels; reported by the `folded` field of `solgen_functions` (IF-FMT-12) | FR-SOL-43 |
| Labels per written entry point | `/// @notice selector 0x<sélecteur> (<signature>)`, then `/// @custom:scobelix tier=<niveau> verdict=<verdict>` followed by the optional lists `passes=`, `off=`, `flags=`, `guards=` | FR-SOL-19 |
| Untranslated construct, failed function | `revert("scobelix: unsupported construct");` preceded by a comment `// scobelix: not translated (…)` | FR-SOL-06, FR-SOL-21 |

With `--solidity` without `--combined-json`, the command prints this text, which already ends with a line break, followed by an additional line break; nothing is printed when the generation fails (FR-SOR-52).

Enumerated values carried by the text and by the tables: function level `exact`, `idiomatic` or `partial` (FR-SOL-59); confidence `high`, `medium`, `low` or `none` (FR-SOL-62); verdict `unverified` or one of those of IF-FMT-14; indicators and guards of FR-SOL-60.

*Contextual note: without a requested version, the target version depends on the compilers installed on the machine and on the download authorization: for the same input, the text may differ from one environment to another (Solidity generation §2, FR-SOL-09, FR-SOL-64). The `valid` status of the validation attests only that the code compiles, never that it behaves like the original bytecode (FR-SOL-58).*

### 5.2 Verification report

**IF-FMT-14** — JSON object comparing a Solidity code with the original runtime bytecode (flow IF-FLX-15; outputs §6). The keys appear in the order of the table (FR-SOR-55).

| Key | Type | Content |
|---|---|---|
| `passed` | boolean | true when all the levels executed passed and at least one passed; `L4` is not taken into account in the report produced by the generation |
| `levels` | object | per level `L0` to `L4`: an object carrying at least `status` and `reason` |
| `summary` | object | number of functions per verdict, absent verdicts omitted |
| `functions` | object | per function: detail below |
| `sequences` | object | call sequences executed |
| `original` | object | `size` and `metadata` of the original bytecode |
| `candidate` | object | contract, compiler and settings of the compiled code |
| `backend` | object | `bulk`, `confirm` and `available` list of the EVM machines available (IF-FLX-10) |
| `warnings` | list of strings | verifier warnings |
| `elapsed` | number | duration, in seconds |
| `search` | object | present only in the report produced by the generation: what the verification loop did (FR-SOR-50, FR-SOL-73) |

| Level | Subject of the comparison |
|---|---|
| `L0` | the text compiles |
| `L1` | same external interface: selectors, mutability, events, errors |
| `L2` | same storage layout |
| `L3` | equivalent behavior, observed by differential execution function by function |
| `L4` | identical bytecode, metadata and immutables aside |

The `status` of a level is `pass`, `fail`, `inconclusive`, `skipped` or `error`; a level not requested is `skipped` with the reason `not requested` (FR-SOR-55). `L3` is `fail` when at least one function diverges in a way the environment does not explain, and `inconclusive` when the only differences are due to the environment or when the time budget ran out for some functions (FR-SOR-57). An identical bytecode (`L4`) is a bonus, whose absence is not a failure (FR-SOL-70).

Entry of `functions`, identified by `0x` followed by the selector, `fallback` or `receive` (FR-SOR-56):

| Field | Content |
|---|---|
| `key`, `signature`, `selector` | identifier, signature and selector of the function |
| `origin` | provenance of the entry |
| `abi` | interface status: `MATCH`, `MISSING`, `EXTRA`, `ROUTED` or `null` |
| `verdict`, `reason` | verdict below and its reason |
| `calls`, `original_success` | calls compared; calls accepted by the original |
| `divergences`, `sequence_divergences`, `env_divergences`, `gas_divergences` | counts of the differences, by kind |
| `kinds` | kinds of the differences observed |
| `coverage`, `checked_bytes` | coverage obtained; bytes checked |
| `payable` | value acceptance on each side |
| `counterexample` | counterexample below, or `null` |
| `elapsed` | duration, in seconds |

| Verdict | Meaning |
|---|---|
| `EQUIVALENT` | no difference, on calls of which some were accepted by the original |
| `EQUIVALENT_REVERTS_ONLY` | no difference, but the original rejected all the calls tried |
| `DIVERGENT` | at least one difference |
| `MISSING` | selector of the original absent from the compared code |
| `EXTRA` | selector unknown to the original |
| `ROUTED` | function served by the fallback function of the compared code, not executed |
| `INCONCLUSIVE` | difference that the environment can explain; reason beginning with `env:` (FR-SOR-57) |
| `SKIPPED` | behavior not verified |

Counterexample of a function (FR-SOR-58); binary data is written there in hexadecimal truncated to 1,024 bytes, and lists are bounded:

| Field | Content |
|---|---|
| `kinds` | kinds of the differences |
| `label` | `per_call`, `sequence` or `dirty_storage` |
| `backend` | EVM machine that showed the difference |
| `call` | `sender`, `via`, `value`, `calldata`, `mutation`, `reentry` |
| `prestate` | `storage`, `balances`, `mocks`, `block`, `stub_code_at_hardcoded_addresses` |
| `original`, `candidate` | for each side: `success`, `error`, `output`, `logs`, `storage_changes` and, where applicable, `calls`, `created`, `contract` |
| `sequence` | present when the difference appears only after a series of calls |

The `search` key describes the verification loop: status of each level, number of functions per verdict and per rewrite level, number of executions and maximum, compiled texts, duration and time limit, exhaustion of the budget and its cause (`time`, `rounds`), whether the final execution of the whole text took place, entry points repaired, divergent, unverified, rewrites withdrawn per entry point and for the whole contract, variables excluded, L0 withdrawals, detail of L2 and L4 (FR-SOL-73). When no report could be established, the combined payload publishes the fallback object of IF-FMT-12, which carries only `passed`, `levels`, `summary`, `functions` and `warnings`.

*Contextual note: the verification observes the behavior on the calls tried, it does not prove it; `EQUIVALENT_REVERTS_ONLY` covers only the rejection paths (Solidity generation §7). Without an EVM machine or without a compiler, the generation with verification produces its code without error, the functions being written in their exact form and unverified (integration §2.2, FR-INT-12).*

### 5.3 Verification summary and validation status

**IF-FMT-15** — comment lines written on the error output by the command with `--solidity` without `--combined-json` (flow IF-FLX-16; outputs §5, FR-SOR-53, FR-SOR-54).

| Line | Presence | Requirement |
|---|---|---|
| `# verification: L0=<statut>  L1=<statut>  L2=<statut>  L3=<statut>  L4=<statut>` | with `--verify`, when a report was established | FR-SOR-53 |
| `# verification: unavailable` | with `--verify`, when no report could be established | FR-SOR-53 |
| `#   <ligne>` for each other summary line of the code header: `verdicts: …`, `tiers: …`, `loop: …` and, as the case may be, `L0:`, `L2:`, `backed off:`, `L4:`, the budget line and the line `NOT EQUIVALENT: …` when entry points differ | with `--verify`, when a report was established | FR-SOR-53, FR-SOL-72 |
| `#   time: <secondes> s`, to one decimal | with `--verify`, when a report was established | FR-SOR-53 |
| `#   <avertissement>` for each generator warning that begins with `verification` | with `--verify` | FR-SOR-53 |
| `# solc validation: <statut>` | with `--validate-solidity`, after the verification summary if any | FR-SOR-54 |
| `#   compiles with --via-ir --optimize only: the default pipeline of solc reports 'Stack too deep'` | code accepted by the IR pipeline of the compiler alone | FR-SOR-54 |
| `#   time budget exhausted before the Solidity validation` | validation that the global time budget did not leave time to launch | FR-SOR-54 |
| `#   <erreur>` for each compilation error | code rejected by the compiler | FR-SOR-54 |

The compiler warnings are not printed. These lines are never written on the standard output, which carries only the generated code.

## 6. Logs, files and package

### 6.1 Logging

**IF-FMT-16** — lines of text written on the error output by the command (flow IF-FLX-17; outputs §7). The Python interface does not configure logging: its messages go through the standard logging hierarchy of the interpreter (FR-ARCH-72).

Format of a line, at the level chosen by `-v` (FR-SOR-59):

```
<AAAA-MM-JJ HH:MM:SS,mmm> <hôte> <composant>[<processus>] <NIVEAU> <message>
```

| Message | Level | Moment | Requirement |
|---|---|---|---|
| `Fetching code for <adresse>...` | INFO | address mode, before IF-FLX-04 | FR-SOR-60 |
| `Running light execution to find functions.` | INFO | discovery of functions | FR-SOR-60 |
| `Decompiling <nom>...` | INFO | start of each function | FR-SOR-60 |
| ` -> Interpreting EVM on function...` then ` -> Cleaning up AST, identifying loops...` | INFO | each function | FR-SOR-60 |
| `Functions decompilation finished, now doing post-processing.` | INFO | end of the functions | FR-SOR-60 |
| `the standard input is read as a bytecode of 20 bytes; to decompile the address <adresse>, pass it as the argument` | WARNING | standard input that has the form of an address (text observed in the code) | FR-ARCH-49 |
| `Building the signature database <chemin> (once)...` then `signature database <chemin> built in <durée>s` | INFO | first build of the database | FR-SIG-10 |
| `<nom>: not decompiled, the time budget (<budget> s) is exhausted` | WARNING | function left aside by the global budget | FR-SOR-61 |
| `<nom>: simplification stopped at its time limit (…): the code is exact but not fully simplified` | WARNING | simplification stopped at its time limit | FR-SOR-61, FR-DEC-77 |
| `signature database unavailable…` | WARNING | signature database unavailable | FR-SIG-17, FR-SIG-18 |
| `Problem with <nom>`, with the exception trace | ERROR | failure of a function | FR-SOR-61 |
| `<message>: the text and the AST are printed without it` | WARNING | Solidity generation skipped or interrupted by the global time budget, with `--combined-json` | FR-SOR-61, FR-SOR-64 |
| `the time budget cannot bound the Solidity generation outside the main thread` | WARNING | Solidity generation under a global time budget, outside the main thread of execution | FR-SOR-61 |
| `Solidity generation failed (<message>): the text and the AST are printed without it` | ERROR | exception of the generation, with `--combined-json` | FR-SOR-64 |
| `Solidity validation failed (<message>): the source is printed unvalidated` | ERROR | exception of the validation, with `--combined-json` | FR-SOR-64 |
| `Failed json serialization.` | ERROR | non-serializable AST, replaced by `{}` | FR-ARCH-43 |

Invalid input message, the only line written in this case, without an exception trace (FR-SOR-62):

```
scobelix: error: invalid bytecode: <raison>
```

The reason is one of those of IF-FMT-02.

### 6.2 Files written

**IF-FMT-17** — files that the system writes outside its standard outputs (flows IF-FLX-20 and, for the local signatures file, IF-FLX-21; integration §3, FR-INT-15 to FR-INT-18).

| File | Location | Nature | Requirement |
|---|---|---|---|
| Signature database, its lock and its temporary files | user cache directory, or fallback locations | IF-FMT-06 | FR-INT-13, FR-INT-14 |
| `solc-<version>` | `SCOBELIX_SOLC_DIR`, otherwise `solc` directory of the user cache directory | official compiler binary (IF-FMT-09) | FR-INT-10 |
| `Decompiled.sol` | temporary directory specific to each validation, deleted at the end, including on failure | Solidity code (IF-FMT-13) | FR-INT-17, FR-SOL-53 |
| `scobelix.prof` | current directory, on request (`--profile`) | statistics of the standard Python profiler | FR-INT-16, FR-SOR-63 |
| Local signatures file | installed package, or file of `SCOBELIX_SIGS_OUT`; written by the regeneration tool alone | IF-FMT-05 | FR-INT-15, FR-SIG-44 |

The verification compiles in memory and writes no file. Files of older versions of the database are never deleted (integration §3).

### 6.3 Python package

**IF-FMT-18** — installable package and version tag (flows IF-FLX-22 and IF-FLX-24; integration §4 and §5).

| Element | Content | Requirement |
|---|---|---|
| Build | poetry-core engine, version 1.2.0 or later; single version `X.Y.Z` declared in the project manifest | FR-INT-19 |
| Entry point | console script `scobelix` | FR-INT-20, FR-ARCH-46 |
| Interpreter | Python `>=3.9,<4`; Windows platforms not supported | FR-ARCH-32, FR-ARCH-33 |
| Runtime dependencies | colored logging, HTTP client, Ethereum access library pinned to 6.0.0-beta.8, signal-based timeouts, user directories | FR-INT-20, FR-ARCH-34 |
| `verify` installation option | EVM machines pyrevm 0.3.7 and py-evm 0.12.1b1 | FR-INT-20, FR-ARCH-37 |
| Embedded data | the three signature files of IF-FMT-05; the installation is functional without any additional download | FR-INT-21, FR-ARCH-38 |
| Solidity compiler | not declared as a dependency: optional external binary (IF-FMT-08) | FR-ARCH-36 |
| Published version | commit `chore: bump version [skip ci]` and tag `v<nouvelle version>`, created by the versioning workflow on each push to the working branch, from the greater of the manifest version and the most recent `vX.Y.Z` tag, and pushed by means of the repository secret `BUMP_VERSION_TOKEN` | FR-INT-28 to FR-INT-31 |

*Contextual note: the installation environment must provide a Python build tooling (setuptools) older than version 81; this constraint is not declared by the package. Without it, address mode and the regeneration tool fail, while the decompilation of a bytecode, the generation, the validation and the verification remain possible (integration §4, FR-INT-23).*

## 7. JSON schemas

No JSON schema is versioned in this repository: the JSON AST (IF-FMT-11), the combined payload (IF-FMT-12), the verification report (IF-FMT-14) and the signature files (IF-FMT-05) are described only by the tables above and by the requirements cited.
