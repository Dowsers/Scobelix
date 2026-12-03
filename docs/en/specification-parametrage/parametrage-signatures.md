# Parameterization specification of the Scobelix signature databases

This document states, in the form of numbered requirements (prefix `FR-PARAM`), the **format** that signature data, external to the code, must follow to be usable by the system: the local signatures file, the organized signatures file, the compressed signature dump, the ABI files accepted as input by the regeneration tool, and the signature database file designated by the `SCOBELIX_SIGDB` variable.

This document describes a format, not data: the actual entries (1,534,891 lines in the dump, 1,004 entries in the organized signatures file and 557 entries in the local signatures file as of today, live figures) are not reproduced here; they are shipped with the package and can be regenerated or replaced. The behavior of **building** the signature database, of **resolution** and of **regeneration** that uses this data is described in [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md); the location of these files and of the cache in the runtime environment is described in [integration.md](../specification-fonctionnelle/integration.md), section 3. See [README.md](../README.md) for the table of contents of the `docs/` directory.

Each requirement is identified by a code FR-PARAM-NN. Unless stated otherwise ("SHOULD", "MAY", "MUST NOT"), a requirement is mandatory ("MUST").

## 1. Overview

Four signature sources feed the system's signature database. Three are data files shipped with the package, which can be regenerated or replaced: the local signatures file (section 2), the organized signatures file (section 3) and the compressed dump (section 4). The fourth is an internal table that is part of the system itself (section 7). Each entry is checked and stored when the database is built, which happens automatically as soon as one of these sources changes (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), sections 2 and 3).

- **FR-PARAM-01**: A function or error selector MUST designate the first 4 bytes of the keccak-256 hash of the canonical signature (FR-PARAM-02), and the topic0 of an event the whole hash (32 bytes). A data file key MUST be a hexadecimal integer of at most 4 bytes, with an optional `0x` prefix and in any letter case; the form `0x` followed by exactly 8 lowercase hexadecimal digits, written by the regeneration tool, is the recommended form.
- **FR-PARAM-02**: The canonical signature MUST be written `nom(t1,t2,…)`, with no spaces and no parameter names, the name being an identifier (letter, `_` or `$`, then letters, digits, `_` or `$`) and each type being written in its canonical form. The accepted types are the following, each of which may be followed by any number of array suffixes `[]` or `[<k>]`; an alias is replaced by its canonical form before the hash is computed:

  | Family | Accepted types | Alias |
  |---|---|---|
  | Integers | `uint<M>` and `int<M>` for M a multiple of 8 from 8 to 256 | `uint` = `uint256`, `int` = `int256` |
  | Scalars | `address`, `bool`, `string`, `bytes`, `function` | — |
  | Fixed bytes | `bytes1` to `bytes32` | `byte` = `bytes1` |
  | Fixed point | `fixed<M>x<N>` and `ufixed<M>x<N>` for M a multiple of 8 from 8 to 256 and N from 0 to 80 | `fixed` = `fixed128x18`, `ufixed` = `ufixed128x18` |
  | Tuples | type `tuple` accompanied by the list `components` of its components, or a tuple written in expanded form `(<t1>,<t2>,…)`; the canonical form is the expanded one | — |

- **FR-PARAM-03**: A signature entry MUST be an object carrying a name (`name`, identifier) and, optionally, the list `inputs` of its parameters (absent: no parameters); each parameter MUST be an object carrying a textual type (`type`) and MAY carry a name (`name`, a possibly empty string), the list `components` of a tuple type and, for an event, the flag `indexed`. A malformed entry, an entry whose canonical signature does not hash to its key and a placeholder (name `unknown` followed by the 8 hexadecimal digits of its own key) are ignored and counted (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 2).

## 2. Local signatures file

- **FR-PARAM-04**: The local signatures file (`local_sigs.json`) MUST contain a single JSON object whose every key is a function selector (FR-PARAM-01) and every value an entry `{"name": <chaîne>, "inputs": [ {"type": <chaîne>, "name": <chaîne>}, … ]}` (FR-PARAM-03); all its entries are functions. An entry MAY additionally carry `outputs` and `stateMutability`, used in the same way as in the organized signatures file (FR-PARAM-11).
- **FR-PARAM-05**: Parameter names MAY be empty. An empty or synthetic name (`param<k>`, written by the regeneration tool) never takes precedence over the name supplied by another source for the same signature, and an empty name is replaced when an entry point is displayed (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), sections 2 and 4).
- **FR-PARAM-06**: The file produced by the regeneration tool MUST be sorted by key at every level, indented with two spaces, encoded in UTF-8 with non-ASCII characters escaped, and with no final line break; when reading, any valid JSON document encoded in UTF-8 and complying with the schema of FR-PARAM-04 MUST be accepted, whatever its formatting.
- **FR-PARAM-07**: The file MUST be a valid JSON document as a whole: a syntax error makes the database build fail, and the database becomes unavailable for all sources and not only for this file (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3). The file MAY be absent: the database is then built without it, with a warning.
- **FR-PARAM-08**: Each key MUST be the selector of the canonical signature of its entry: a key computed on a non-canonical spelling of the types (`f(uint)` instead of `f(uint256)`) does not match the hash of the canonical signature, and the entry is rejected when the database is built.

## 3. Organized signatures file

- **FR-PARAM-09**: The organized signatures file (`extra_sigs.json`) MUST contain a single JSON object whose key `abi` is a list of ABI entries; the other keys (`format`, `description`) are unconstrained and are not used. A file that is not valid JSON or that has no `abi` key makes the database build fail, and the database becomes unavailable (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3).
- **FR-PARAM-10**: Each entry MUST carry a kind (`type`): `function`, `event` or `error`; an entry of another kind (`constructor`, `fallback`, `receive`) is ignored without being counted, and an entry without a kind is rejected as malformed. Entries do not carry a key: each is stored under the hash of its own signature.
- **FR-PARAM-11**: A function SHOULD carry its return types (`outputs`, list of parameters) and its mutability (`stateMutability`: `pure`, `view`, `nonpayable` or `payable`, or failing that the legacy flags `constant` and `payable`): without an `outputs` list, return types and mutability are considered unknown, and an `outputs` value that is not a list causes the entry to be rejected. An event SHOULD carry the `indexed` flag of each of its parameters (absent: not indexed) and MAY carry `anonymous`. The other fields (`internalType`, `gas`, …) are ignored.
- **FR-PARAM-12**: The types of the parameters of an event or an error MUST be accepted types (FR-PARAM-02), otherwise the entry is rejected; a function one of whose types is not accepted (library function, for example `Lib.Data storage`) is kept with its types as written and marked as such.

## 4. Compressed signature dump

- **FR-PARAM-13**: The dump (`abi_dump.xz`) MUST be an xz-compressed file containing JSON Lines encoded in UTF-8: one line per entry, each line being a complete JSON object.
- **FR-PARAM-14**: Each line MUST carry a `selector` key (4-byte key, FR-PARAM-01) and an `abi` key (entry, FR-PARAM-03). For a typed signature, `abi.type` MUST be `function`, `event` or `error`; when absent or of another value, the entry is an untyped signature, stored among the functions. An event MUST be stored under the first 4 bytes of its topic0.
- **FR-PARAM-15**: The `inputs` field MAY be absent (no parameters); an untyped signature without parameters MAY be written with a single parameter of empty type, read as an empty list. In addition, `outputs`, `stateMutability`, `constant` and `payable` are used for a typed function (FR-PARAM-11), and `indexed` and `anonymous` for an event; the other fields are ignored.
- **FR-PARAM-16**: A line that is not valid JSON, or that does not carry the expected keys in the expected form, MUST be ignored and counted as malformed, without interrupting the database build.
- **FR-PARAM-17**: A placeholder entry (name `unknown` followed by the 8 hexadecimal digits of its own key), an entry whose name is not an identifier and an entry whose canonical signature does not hash to its key MUST be ignored and counted; an empty `abi` object is thus an entry without a name, ignored.
- **FR-PARAM-18**: The dump MUST NOT contain two valid entries with the same key in the same namespace (same selector for functions and untyped signatures, which share a namespace, or for errors; same topic0 for events), unless the internal table, the organized signatures file or the local signatures file also carries that key in that namespace: otherwise the build fails on a uniqueness violation, and the database is unavailable (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3).
- **FR-PARAM-19**: The archive MUST be complete and readable: a truncated or damaged archive makes the database build fail, and the database becomes unavailable.

*Contextual note: the shipped dump contains no repeated key, as confirmed by the success of its build; the violation of FR-PARAM-18 was reproduced in a sandbox with a simulated dump containing the same line twice. A modification of the dump, like that of any other source, is taken into account without intervention: it changes the name of the expected database file, which is built at the next lookup, the build replacing the database atomically (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3).*

## 5. Input ABI files of the regeneration tool

- **FR-PARAM-20**: An input ABI file MUST have a name that starts with `abi` and ends with `.json`, and MAY be located at any depth under one of the directories designated by `SCOBELIX_ABI_ROOTS`.
- **FR-PARAM-21**: The content MUST be JSON, read as UTF-8, undecodable bytes being ignored; content that is not valid JSON causes the file to be ignored.
- **FR-PARAM-22**: The content MUST take one of the following forms: (a) a list of ABI entries; (b) an object whose key `abi` is a list of ABI entries; (c) an object whose key `result` is an object whose key `abi` is a list of ABI entries; (d) any other JSON object, whose character strings, at any depth, are parsed as text (FR-PARAM-27). A JSON document whose root is neither a list nor an object produces no signature.

*Contextual note: a block explorer response whose `result` key contains the ABI as a JSON string (and not as an object) falls under form (d): this string is then parsed as text; since a JSON-serialized ABI contains no signature written in the form `nom(types)`, it produces no signature in practice. Such a response must be converted into one of the forms (a) to (c) before regeneration.*

- **FR-PARAM-23**: In forms (a) to (c), only entries of type `function` with a non-empty name MUST be retained; their `inputs` list MAY be absent (function without parameters), and each parameter MUST carry a `type`, as well as, for a tuple type, the list `components` of its components.
- **FR-PARAM-24**: The parameter types accepted by the tool MUST be the following, each of which may be followed by any number of array suffixes `[]` or `[<k>]`:

  | Family | Accepted types |
  |---|---|
  | Integers | `uint`, `int`, `uint<M>` and `int<M>` for M a multiple of 8 from 8 to 256 |
  | Scalars | `address`, `bool`, `string`, `bytes`, `function` |
  | Fixed bytes | `bytes1` to `bytes32` |
  | Fixed point | `fixed<M>x<N>` and `ufixed<M>x<N>` for M a multiple of 8 from 8 to 256 and N from 1 to 32 |
  | Tuples | any type starting with `tuple`, flattened into `(<t1>,<t2>,…)` followed by its array suffix, from its components |

- **FR-PARAM-25**: A function one of whose parameters has a type that is not accepted MUST be ignored entirely.
- **FR-PARAM-26**: Types SHOULD be written in their canonical form (`uint256` rather than `uint`, for example): the tool does not canonicalize types and computes the selector on the signature as written; a function written with an abbreviated type is therefore stored under a key that is not the selector of its canonical signature, and its entry is rejected when the database is built (FR-PARAM-08).

*Contextual note: for a tuple, a component of a type that is not accepted is silently removed from the flattened signature as long as at least one accepted component remains; the resulting signature, and therefore the selector, are then inaccurate, and the entry, consistent with the key thus computed, is accepted by the database although it cannot name the actual function.*

- **FR-PARAM-27**: In form (d), a string MUST be recognized as a signature if it contains `function <nom>(<paramètres>)` or `<nom>(<paramètres>)`, where the name is an identifier (letter or `_`, then letters, digits or `_`) other than `function` and where each parameter, separated by a comma, is reduced to its first word (the type); a string without parentheses of the form `<type>:<nom>`, where the type is accepted and the name is an identifier, MUST be recognized as the signature without parameters `<nom>` followed by an empty list. Tuple types in parentheses are not recognized in this form: a signature that contains one is ignored.

## 6. Signature database file

- **FR-PARAM-28**: A file designated by `SCOBELIX_SIGDB` MAY be provided already built; it MUST then be a database produced by the system's build, that is, a SQLite database whose metadata table `meta` indicates the current schema version (`schema` is `2`) and a completed build (`complete` is `1`). A signature database that is incomplete or of another schema version is rebuilt in its place; an absent or empty file is built.
- **FR-PARAM-29**: The variable MUST NOT designate a file of another nature (data file, SQLite database of another program, unreadable database, directory): such a file is never replaced or modified, no file is created next to it, and the database is unavailable for the process (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 3).

## 7. Internal table (outside parameterization)

- **FR-PARAM-30**: The priority internal table MUST follow the input schema of the local signatures file (FR-PARAM-04), its keys being the selectors of their canonical signatures, but it is part of the system and not of its data: it MUST NOT be considered a parameterization, and any change to its content constitutes a change to the system (see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md), section 2).

---

For the behavior of building, resolution and regeneration that uses this data, see [resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md); for their place in the runtime environment, see [integration.md](../specification-fonctionnelle/integration.md); for the overview of the system, see [architecture.md](../specification-fonctionnelle/architecture.md). See [README.md](../README.md) for the table of contents of the `docs/` directory.
