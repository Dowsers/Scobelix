# Architecture traceability — Scobelix signature databases parameterization specification

This document traces each requirement of [../specification-parametrage/parametrage-signatures.md](../specification-parametrage/parametrage-signatures.md) to its implementation in the code of the Scobelix repository: file, function, and a concise explanation of the actual mechanism. The sections follow the order of the source document; paths are relative to the repository root. When a requirement does not correspond to any specific code, this is stated explicitly.

## 1. Overview

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-01**: selector, topic0 and key form | `scobelix/utils/sigdb.py` — `function_selector()`, `event_topic()`, `_key_int()`; `scobelix/tools/build_local_sigs.py` — `compute_selector()` | `function_selector()` takes the first 4 bytes of `keccak256(signature)`, `event_topic()` the whole hash; `_key_int(value, 4)` reads a textual key with `int(value, 16)` (`0x` prefix and case accepted) and rejects a value that does not fit in 4 bytes; the tool writes `"0x" + digest.hex()`, that is 8 lowercase digits. |
| **FR-PARAM-02**: canonical signature, accepted types and aliases | `scobelix/utils/sigdb.py` — `_IDENTIFIER`, `_canonical_elementary()`, `_ELEMENTARY_ALIASES`, `_type_info()`, `_split_types()`, `_parse_params()`, `canonical_signature()` | `_IDENTIFIER` is `[A-Za-z_$][A-Za-z0-9_$]*`; `_canonical_elementary()` accepts the scalars, `u?int<M>` (M a multiple of 8, at most 256), `bytes<1..32>`, `u?fixed<M>x<N>` (N at most 80) and replaces the aliases of `_ELEMENTARY_ALIASES`; `_type_info()` removes the `_ARRAY_SUFFIX` suffixes, recognizes `tuple` (components required by `_parse_params()`) and tuples written in expanded form, split by `_split_types()`. |
| **FR-PARAM-03**: schema of an entry | `scobelix/utils/sigdb.py` — `_make_entry()`, `_parse_params()` | `_make_entry()` reads `abi.get("name")` and `abi.get("inputs", [])`; `_parse_params()` requires a list of objects with a textual `type`, keeps `p.get("name") or ""`, the `components` of a tuple and, for an event, `bool(p.get("indexed"))`; rejections follow `_Rejected` and `_fill()` (see [resolution-signatures.md](resolution-signatures.md), FR-SIG-03). |

## 2. Local signatures file

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-04**: JSON object from selectors to function entries | `scobelix/utils/sigdb.py` — `_read_selector_json()`, `_read_selector_table()`, `_make_entry()` | `json.loads()` of the whole file read as UTF-8; each pair gives `(valeur, FUNCTION, _key_int(clé, 4))`; since the kind is `function`, `_make_entry()` also uses `outputs` and `stateMutability` if they are present. |
| **FR-PARAM-05**: empty or synthetic names | `scobelix/utils/sigdb.py` — `_is_generic()`, `_representative()`, `_NAMES_PRIORITY`; `scobelix/utils/signatures.py` — `fix_input_names()`; `scobelix/tools/build_local_sigs.py` — `main()` | `_GENERIC_NAME` recognizes `param<k>` and the empty string; `_NAMES_PRIORITY` puts the local source last and `_representative()` prefers a member with non-generic names; `fix_input_names()` replaces an empty name when an entry point is displayed; the tool writes `param<k>` when there is no name. |
| **FR-PARAM-06**: form produced by the tool, tolerant reading | `scobelix/tools/build_local_sigs.py` — `main()`; `scobelix/utils/sigdb.py` — `_read_selector_json()` | `OUT_PATH.write_text(json.dumps(out, indent=2, sort_keys=True), encoding="utf-8")`: sorting at all levels, default `ensure_ascii`, no final line break; reading by `json.loads()` ignores the formatting. |
| **FR-PARAM-07**: JSON document valid as a whole, optional file | `scobelix/utils/sigdb.py` — `_fill()`, `_read_selector_json()`, `_open_default()` | `_fill()` calls the reader outside the `try` specific to each entry: a `JSONDecodeError` interrupts `build()`, and `_open_default()` makes the database unavailable; a missing file is only reported (`signature source local not found`). Verified in a sandbox with a file reduced to `{`. |
| **FR-PARAM-08**: key equal to the selector of the canonical signature | `scobelix/utils/sigdb.py` — `_make_entry()` | The signature is recomposed with the canonical types (`uint` becomes `uint256`) before hashing; a key computed on `k(uint)` raises `_Rejected("keccak-mismatch")` (verified in a sandbox). |

## 3. Organized signatures file

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-09**: JSON object with `abi` key | `scobelix/utils/sigdb.py` — `_read_curated()`, `data_hash()`, `_fill()` | `_read_curated()` returns `json.loads(…)["abi"]`: a `JSONDecodeError` or a `KeyError` occurring there falls outside the `try` of the entries and interrupts `build()`; the other keys are read only by `data_hash()`, which hashes the whole file. Verified in a sandbox (invalid JSON, missing `abi` key). |
| **FR-PARAM-10**: kind of each entry | `scobelix/utils/sigdb.py` — `_read_curated()`, `_fill()` | The decoder reads `abi["type"]` (`KeyError` counted as `malformed`) and returns `None` outside `KINDS`, which `_fill()` skips without counting; the expected key is `None`. |
| **FR-PARAM-11**: return types, mutability, event flags | `scobelix/utils/sigdb.py` — `_mutability()`, `_make_entry()`, `_parse_params()` | `_make_entry()` parses `abi["outputs"]` with `_parse_params()`, which raises `_Rejected("bad-params")` for a value that is not a list; `_mutability()` reads `stateMutability`, `constant` and `payable`; `indexed` and `anonymous` are converted to booleans; `_parse_params()` keeps no other field. |
| **FR-PARAM-12**: ABI types required for an event or an error | `scobelix/utils/sigdb.py` — `_make_entry()` | `library = canon is None`; `if library and kind not in (FUNCTION, None): raise _Rejected("bad-params")`. |

## 4. Compressed signature dump

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-13**: xz archive of JSON Lines in UTF-8 | `scobelix/utils/sigdb.py` — `_read_dump()` | `lzma.open(str(path), "rt", encoding="utf-8")`, read line by line. |
| **FR-PARAM-14**: `selector` and `abi` keys, kind, events under the topic0 prefix | `scobelix/utils/sigdb.py` — `_read_dump()`, `_make_entry()` | `d = json.loads(line)`, `abi = d["abi"]`, kind `abi.get("type")` kept if it is in `KINDS`, otherwise `None`; key `_key_int(d["selector"], 4)` compared with the first 4 bytes of the hash, including for an event whose stored key is the whole hash. |
| **FR-PARAM-15**: optional `inputs`, fields used | `scobelix/utils/sigdb.py` — `_make_entry()` | `abi.get("inputs", [])`; for a `None` kind, a list of a single parameter of type `""` becomes `[]`; `outputs` and the mutability are read only if the kind is given (`kind is not None`). |
| **FR-PARAM-16**: invalid line ignored and counted | `scobelix/utils/sigdb.py` — `_fill()` | Decoding takes place in the `try` of each entry: `KeyError`, `TypeError`, `ValueError` (including `JSONDecodeError`) and `AttributeError` are counted as `malformed` (verified in a sandbox: two invalid lines, build completed). |
| **FR-PARAM-17**: placeholders, invalid names, wrong hashes ignored | `scobelix/utils/sigdb.py` — `_read_dump()`, `_make_entry()` | `_read_dump()` recognizes, without JSON parsing, a line `"name": "unknown<sélecteur>"`; `_make_entry()` raises `placeholder`, `bad-name` (an object `{}` has no name) or `keccak-mismatch`. |
| **FR-PARAM-18**: uniqueness of valid keys per namespace | `scobelix/utils/sigdb.py` — `_fill()`, `_row()`, `_SCHEMA_SQL` | A dump entry whose key is absent from the small sources is inserted directly at rank 0; a second valid entry with the same key violates `PRIMARY KEY (selector, rank)` or `(topic0, rank)` and raises `sqlite3.IntegrityError`. Verified in a sandbox: failure with two identical lines, success when the internal table also carries the key. |
| **FR-PARAM-19**: complete and readable archive | `scobelix/utils/sigdb.py` — `_read_dump()`, `_fill()` | The line generator is traversed by the `for item in items` loop, outside the `try` of the entries: `EOFError` or `lzma.LZMAError` interrupts `build()` (`tests/test_sigdb.py::test_damaged_bundled_data_leaves_lookups_empty`). |

Contextual note of the source document (dump delivered without repeated keys, taking modifications into account): confirmed — the database `sigdb-2-22573342bc08ca5b.sqlite` is built from the delivered dump; `data_hash()` hashes the bytes of the dump, and `build()` replaces the database with `os.replace()`.

## 5. Input ABI files of the regeneration tool

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-20**: name `abi*.json`, at any depth | `scobelix/tools/build_local_sigs.py` — `main()` | `root.rglob("abi*.json")` for each root of `ABI_ROOTS`. |
| **FR-PARAM-21**: JSON read as UTF-8, invalid bytes ignored, invalid file ignored | `scobelix/tools/build_local_sigs.py` — `load_abi()` | `path.read_text(encoding="utf-8", errors="ignore")` in a `try`; any exception returns `[]`, without a message. |
| **FR-PARAM-22**: four content forms | `scobelix/tools/build_local_sigs.py` — `load_abi()`, `main()` | List → list; object with `abi` list → `data["abi"]`; object with `result` object containing `abi` list → `res["abi"]`; other object → returned as is and traversed by `walk_misc_signatures()`; root neither a list nor an object → `[]`. |

Contextual note of the source document (ABI as a JSON string in `result`): confirmed — `load_abi()` requires `isinstance(data["result"], dict)` then `isinstance(res["abi"], list)`; a string makes it fall back to the whole object, whose strings go through `parse_signature_string()`.

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-23**: named `function` entries, optional `inputs`, `type` and `components` | `scobelix/tools/build_local_sigs.py` — `abi_functions()`, `format_type()` | Filters `item.get("type") != "function"` and `if not name`; `inputs = item.get("inputs") or []`; `format_type()` reads `entry.get("type")` and, for a `tuple`, `entry.get("components")`. |
| **FR-PARAM-24**: types accepted by the tool, array suffixes, flattened tuples | `scobelix/tools/build_local_sigs.py` — `is_supported_type()`, `format_type()` | Suffixes `\[[0-9]*\]$` removed in a loop; regular expressions for `u?int<M>`, `bytes<1..32>`, `fixed<M>x<N>`, `ufixed<M>x<N>` (N from 1 to 32) and the list `address`, `bool`, `string`, `bytes`, `function`, plus `uint`/`int`; tuple → `f"({inner}){suffix}"`. |
| **FR-PARAM-25**: an unaccepted type → function ignored | `scobelix/tools/build_local_sigs.py` — `abi_functions()` | A null `format_type()` result empties `types` and interrupts the loop; `if not types and inputs: continue`. |
| **FR-PARAM-26**: canonical types recommended, rejection at build time | `scobelix/tools/build_local_sigs.py` — `is_supported_type()`, `signature()`, `compute_selector()`; `scobelix/utils/sigdb.py` — `_make_entry()` | `uint` and `int` are accepted and copied as is into `signature()`, whose written form `compute_selector()` hashes; `_make_entry()` hashes the canonical form and rejects the entry (`keccak-mismatch`). |

Contextual note of the source document (unaccepted tuple component removed): confirmed — `",".join(filter(None, (format_type(c) for c in components)))` discards null components and `format_type()` returns `None` only if no component remains; `main()` records for each parameter the same flattened type (`format_type(inp)`), so that `_make_entry()` recomposes the reduced signature and finds it consistent with its key.

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-27**: signatures recognized in strings of form (d) | `scobelix/tools/build_local_sigs.py` — `parse_signature_string()`, `walk_misc_signatures()`, `main()` | Form `type:nom` (without `function` or `(`) → `f"{name}()"`; otherwise `function\s+nom\s*\(…\)` then `nom\s*\(…\)`, the name being an identifier other than `function`, parameters reduced to `raw.strip().split(" ")[0]`; `main()` rejects the signature if one of the types fails `is_supported_type()`, which discards tuples between parentheses. |

## 6. Signature database file

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-28**: provided database built, schema and completion mark | `scobelix/utils/sigdb.py` — `ensure_built()`, `_is_complete()`, `_check_replaceable()`, `SigDB` | `ensure_built()` returns the path as is if `_is_complete()` finds `schema` equal to `SCHEMA_VERSION` and `complete` equal to `"1"` in `meta`; otherwise `_check_replaceable()` admits a database that has `meta` or an empty file, which `build()` replaces; the `SigDB` constructor refuses another schema (`ValueError`). |
| **FR-PARAM-29**: no other file at this location | `scobelix/utils/sigdb.py` — `_check_replaceable()`, `_has_meta_table()`, `_open_default()` | `FileExistsError` refusal before any file creation; `_open_default()` logs the unavailability and returns `None` (`tests/test_sigdb.py::test_a_file_that_is_no_database_is_never_replaced`). |

## 7. Internal table (outside parameterization)

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-PARAM-30**: same schema as the local file, part of the system | `scobelix/utils/supplement.py` — `LOCAL_SIGS`; `scobelix/utils/sigdb.py` — `default_sources()`, `_read_selector_table()` | Module literal, read by the same `_read_selector_table()` as the local file, hence subject to the same checks; it is read from no external file; `tests/test_sigdb.py::test_bundled_small_sources_are_consistent` verifies that none of its 121 entries is rejected. |

---

Navigation: [../specification-parametrage/parametrage-signatures.md](../specification-parametrage/parametrage-signatures.md) · [../README.md](../README.md)
