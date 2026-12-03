# Architecture traceability — Reconstruction of functions, parameters and storage structure

This document traces each requirement of [../specification-fonctionnelle/reconstruction-fonctions-stockage.md](../specification-fonctionnelle/reconstruction-fonctions-stockage.md) to its implementation in the code of the Scobelix repository: file, function, and a concise explanation of the actual mechanism. The sections follow the order of the source document; paths are relative to the repository root. When a requirement corresponds to no specific code, this is stated explicitly. "Verified in the sandbox" denotes a behavior observed by decompiling a bytecode from `tests/fixtures/bytecode/`.

## 1. Overview

Introductory section with no numbered requirement: the function-by-function characterization is carried by the `Function` constructor (`scobelix/function.py`), which keeps the exact trace in `orig_trace` and works on the display trace `trace`; parameter inference reads `orig_trace` (`Function.make_params()`); contract-level storage reconstruction is carried by `Contract.postprocess()` (`scobelix/contract.py`), which calls `rewrite_functions()` (`scobelix/sparser.py`) once on the `trace` of all functions. None of these steps writes `orig_trace`.

## 2. Characterization of a function

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-01**: non-payable through a `callvalue` test at the head, or through a test hoisted from the dispatcher | `scobelix/function.py` — `Function.analyse()`, `_memory_seed_length()`; `scobelix/decompiler.py` — `_decompile_with_loader()` | `k = _memory_seed_length(self.trace)` skips the initial `setmem`; if `self.trace[k]` is an `if` whose `simplify_bool(cond)` is `callvalue` and whose true branch starts with `("revert", None)` or `invalid` (or the reverse for `iszero(callvalue)`), `self.trace = self.trace[:k] + autre branche` and `payable = False`; otherwise `payable = not self.callvalue_guarded`, a value passed by the decompiler (`hash in callvalue_guarded`). Verified in the sandbox: in `DispatchBoth`, `b()` is payable and `a()`, `s()` are not; in `DispatchAllNonPayable`, no function is. |
| **FR-STOR-02**: read-only through textual search | `scobelix/function.py` — `Function.analyse()`, `STATE_CHANGING_OPS` | `for op in STATE_CHANGING_OPS: if f"'{op}'" in str(self.trace): self.read_only = False`, the list being `store`, `tstore`, `selfdestruct`, `call`, `delegatecall`, `callcode`, `create`, `create2`, `log`; the quotes rule out `staticcall`. Verified in the sandbox: `ping()` of `FunctionTraits`, which emits an event, is not read-only; `stamp()` and `ownBalance()` are. |
| **FR-STOR-03**: constant | `scobelix/function.py` — `Function.analyse()`, `is_constant()`, `PURE_OPS` | `body = self.trace[k:]`; `self.const = body[0]` if the function is read-only, `len(body) == 1`, `body[0]` is `("return", val)` with `val` not `None` and `is_constant(val)` (an integer, or a head of `PURE_OPS` over constants); `_print()` displays `val`. Verified in the sandbox: `fortyTwo()` of `FunctionTraits` gives `const = ("return", 42)`; `ping()`, which also returns 42, is not constant. |
| **FR-STOR-04**: getter | `scobelix/function.py` — `Function.analyse()` | For a non-constant, read-only function with a single return: `bool(storage)`, `mask_shl(…, storage)` (the read is retained), `storage`, or `data` all of whose terms read the same slot or `add(k, loc)`, or `sha3` terms carrying the same slot (< 1000), which gives `("struct", ("loc", loc))`. Verified in the sandbox: `total()` of `FunctionTraits` has the getter `("storage", 256, 0, 0)`. |
| **FR-STOR-05**: string getter, copy folded in the display trace | `scobelix/function.py` — `Function.find_string_getter()`, `fold_string_copies()`, `STRING_COPY_RETURN` | `find_string_getter()` requires the function to be read-only, at least one return and the `STRING_COPY_RETURN` pattern on the same `loc` for all of them, and returns `("storage", 256, 0, ("array", ("range", 0, ("storage", 256, 0, ("length", loc))), loc))`; `fold_string_copies()` replaces with `("return", getter)` the blocks of `setmem`/`setvar`/`while` ending with this return, recursively inside `if` statements. Verified in the sandbox: `labelChecked()` of `FunctionTraitsLegacy` is a string getter whose display trace keeps its `require`. |
| **FR-STOR-06**: regular function | `scobelix/function.py` — `Function.__init__()` | `self.is_regular = self.const is None and self.getter is None`. |
| **FR-STOR-07**: display order | `scobelix/function.py` — `Function.priority()`, `Function.ast_length()`; `scobelix/decompiler.py` — `_decompile_with_loader()` | `priority()` returns −1 if `"selfdestruct"` appears in the trace, otherwise the length in characters of the rendered text; `func_list.sort(key=lambda f: f.priority())`. |

## 3. Parameter inference

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-08**: known signature → offsets 4 + 32k | `scobelix/function.py` — `Function.make_params()` | `params = get_func_params(self.hash)`; if non-empty, `res[idx] = (p["type"], p["name"])` with `idx` starting at 4 in steps of 32. |
| **FR-STOR-09**: inference on the exact trace, sources in order of strength | `scobelix/function.py` — `Function.make_params()`, `infer_params()` | `make_params()` calls `infer_params(self.orig_trace, self.abi_coder_v2)`, whose docstring lists the sources; `_is_head_word()` recognizes the offsets 4 + 32j. |
| **FR-STOR-10**: decoder checks = rejection guards without data at the head | `scobelix/function.py` — `_prologue_conditions()`, `_revert_condition()`, `BARE_REVERT` | `_prologue_conditions()` skips the `setmem`, then adds the rejection condition of each `if` one of whose branches is `[("revert", None)]` or of each `("require", cond, ("revert", None))`, continuing in the other branch, up to the first line of any other kind. |
| **FR-STOR-11**: number of head words, unread words as `uint256` | `scobelix/function.py` — `infer_params()`, `MAX_HEAD_WORDS` | Pattern `(op, ("add", -4, "calldatasize"), k)` with `op` in `("slt", "lt")`, `k % 32 == 0` and `0 <= k <= 32 * MAX_HEAD_WORDS` (1,024) → `heads = k // 32`; at the end of the computation, `kinds.setdefault(4 + 32 * j, "uint256")` for each `j < heads`. |
| **FR-STOR-12**: type validation checks | `scobelix/function.py` — `_validator()`, `_cleaned_type()`, `_uint_type()`, `_indexes_storage()` | `_validator()` strips `iszero(iszero(·))`, `bool(·)` and `mul(-1, ·)`, then recognizes `iszero(eq(P, nettoyage))` and `add(a, mul(-1, b))` through `_cleaned_type()` (P → `uint256`, `bool`, low mask → `_uint_type()`, high mask → `bytesN`, `signextend` → `intN`), `mask_shl(256 - N, N, 0, P)` → `_uint_type(N)`, and `ge(P, K)` / `le(K, P)` → `uint8` without the v2 flag; `infer_params()` discards the latter if `_indexes_storage(trace, idx)`. |
| **FR-STOR-13**: dynamic parameters through decoder bounds | `scobelix/function.py` — `_dynamic_check()`, `WORD_MAX` | `gt(P, K)` with `K` in `(WORD_MAX, 2**32)` → `array`; `gt(add(36, P, len), calldatasize)` → `bytes` if `len` is the length `cd(4 + P)`, `array` if it is 32 times that length; `infer_params()` does not let `array` replace any existing entry. |
| **FR-STOR-14**: usage hints | `scobelix/function.py` — `infer_params()` (`f()`, `narrower()`) | `find_f_list(trace, f)` collects the `mask_shl(…, cd)`, `cd`, `signextend(b, cd)` and `call.data(add(36, cd(i)), len)`; the loop applies the rules of the document (size 256 for a non-integer width, a negative `shl` or an overflow on the left; `used[idx]` for `bytesN`/`intN`; `("add", 4, ("cd", i))` or a sum carrying a single head word → `array`; non-integer offset ignored), and `narrower()` retains the narrowest width, a dynamic kind taking precedence. |
| **FR-STOR-15**: unaligned offset → warning and no parameter | `scobelix/function.py` — `infer_params()` | `if not _is_head_word(idx): logger.warning("unusual cd (not aligned)"); return {}` after ruling out `idx == 0`. |
| **FR-STOR-16**: type choice order | `scobelix/function.py` — `infer_params()`, `has_validators()`; `scobelix/decompiler.py` — `_decompile_with_loader()`; `scobelix/core/masks.py` — `mask_to_type()` | Cascade `validated` → `type(size) == str` → `coder_v2` (`uint256`) → `used[idx]` if `type_to_mask(used[idx]) <= size` → `bool` if all parents are `bool`/`if`/`iszero` → `_uint_type(size)` (`mask_to_type(size, force=True)` for sizes that are not multiples of 8); `coder_v2` is the `abi_coder_v2` argument (`any(has_validators(trace) …)` over the whole contract) or a v2 validator of the function; `kinds.setdefault()` adds the words that are only validated. Verified in the sandbox on `ParamTypes`: `bytes`, `int16`, `address`, `bool`, `array` and the pair `uint256`, `uint8`. |
| **FR-STOR-17**: names `_param1`, `_param2`… | `scobelix/function.py` — `infer_params()` | `for count, idx in enumerate(sorted(kinds), 1)` with `f"_param{count}"`. |
| **FR-STOR-18**: name completed for an unresolved selector | `scobelix/function.py` — `Function.make_names()` | Called if `"unknown" in self.name`; builds `nom(type _paramN, …)` (displayed name and colored name) and `nom(type,…)` (ABI name). Verified in the sandbox: `unknown33b6fbf1(uint256 _param1, uint8 _param2)`. |
| **FR-STOR-19**: redundant masks removed, reads replaced by `param` | `scobelix/function.py` — `Function.cleanup_masks()`; `scobelix/contract.py` — `Contract.postprocess()` | `cleanup_masks(self.trace)` removes `bool(cd)` on a `bool` parameter and `mask_shl(size, 0, 0, cd)` if `size == type_to_mask(kind)`; `postprocess()` applies `replace_names` to `func.trace`: `("cd", idx)` → `("param", nom)` for each `idx` of `inferred_params`. |

Contextual note of the source document (types undecidable by nature): confirmed — `infer_params()` only has the decoder checks and the usages; verified in the sandbox: the `bytes` parameter of `qpData` (selector `0x2a36c4c1`) is inferred as `bytes` on `ParamTypes` (solc 0.8.19) and as `array` on `ParamTypesLegacy` (solc 0.5.17, ABI coder v1).

## 4. Reconstruction of the storage structure

### 4.1 Collection and resolution of slots

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-20**: collection of all accesses, order of first appearance, single reconstruction | `scobelix/sparser.py` — `rewrite_functions()`, `find_stores()`, `_find_stores()` | `find_stores([f.trace for f in functions])` fills a dictionary (insertion order) with the `storage` reads and the `store` writes converted to `("storage", size, off, idx)`, then a single call `_sparser_resilient(storages)`. |
| **FR-STOR-21**: constants close to a keccak hash, mapping table | `scobelix/sparser.py` — `rainbow_sha3()`, `_keccak_slots()`, `KECCAK_SLOTS`, `KECCAK_SPAN`, `sha3_loc_table`, `sha3_loc_values` | `_keccak_slots()` computes and sorts keccak(slot) for `slot < KECCAK_SLOTS` (4,096); `rainbow_sha3()` ignores values below 2^64, searches with `bisect` for the hash just below and just above and returns `("loc", slot)` or `("add", k, ("loc", slot))` if `-KECCAK_SPAN < k < KECCAK_SPAN` (2^24), otherwise `sha3_loc_values.get(exp, exp)`, the full table of the 20 slots and the 40 mapping accesses (keys 0 and 1); without a keccak implementation, only the table entries are used. |
| **FR-STOR-22**: `loc`, `map`, `array` and their nestings | `scobelix/sparser.py` — `_sparser()` | `simplify_sha3()`: `("sha3", N)` → `("loc", N)`, `("sha3", idx, N)` → `("map", idx, ("loc", N))`, nested hash → `map` of `data`; `add_to_arr()`: `add` with a `loc` → `("array", idx, loc)`; `double_map()` handles nested mappings, arrays of mappings and `add(num, sha3(array…))` (array of arrays). |
| **FR-STOR-23**: added constant → field shifted by 256 × N bits | `scobelix/sparser.py` — `_sparser()` | `if m := match(idx, ("add", ":int:num", ...))` and a `loc` among the other terms: `offset += 256 * m.num`. |
| **FR-STOR-24**: constant slot also the base of an array → `length` | `scobelix/sparser.py` — `_sparser()` | `if type(idx) == int: if str(("loc", idx)) in str(storages): idx = ("length", ("loc", idx)) else: idx = ("loc", idx)`. |
| **FR-STOR-25**: `stor` form, rewriting of traces, unresolved accesses | `scobelix/sparser.py` — `_sparser()`, `repl_stor()` | Accesses are expressed as `("stor", size, offset, idx)`; `repl_stor()` replaces each read present in the association and each write with `("store",) + dest[1:] + (valeur,)`, with `dest = assoc.get(("storage", size, off, idx), ("stor", size, off, idx))` for an absent access. |

### 4.2 Types and definitions

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-26**: grouping by slot, no definition without an integer base | `scobelix/sparser.py` — `rewrite_functions()`, `get_loc()` | `loc = get_loc(d)`; `if loc is None: continue`; `if type(loc) != int: continue` after creating an empty entry, which produces no definition. |
| **FR-STOR-27**: at most one definition for a non-simple slot, element type | `scobelix/sparser.py` — `rewrite_functions()`, `get_type()` | First sorted access that is neither `loc` nor `name`: `map` → `("mapping", T)`, `array`/`length` → `("array", T)`, then `break`; `get_type()`: `"struct"` or `("struct", -siz + 1)` if non-zero offsets exist, otherwise `min(sizes)` excluding 256, or 256. Verified in the sandbox: `SimpleToken` gives `("def", "balanceOf", 0, ("mapping", 256))`. |
| **FR-STOR-28**: slot with simple accesses → one masked definition per field | `scobelix/sparser.py` — `rewrite_functions()` | `else` clause of the `for` loop: `defs.append(("def", name, loc, ("mask", l[1], l[2])))` for each distinct access. Verified in the sandbox: `StorageShapes` gives, for slot 0, `flag` (8 bits at offset 160), `small`, `stamp` and `owner` (160 bits at offset 0). |
| **FR-STOR-29**: definitions sorted by slot | `scobelix/sparser.py` — `rewrite_functions()` | `for loc in sort(stordefs.keys())`, `sort()` falling back to `key=str` if the keys are not comparable; returns the list `defs` of quadruples. |

### 4.3 Naming

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-30**: name taken from the getter | `scobelix/sparser.py` — `find_storage_names()`, `_name_composite()` | Prefix `get` removed if `len(name.split("(")[0]) > 3`, lowercase initial if `name != name.upper()`, suffix `Address` for `("storage", 160, …)` except for names containing `address`/`addr`/`account`/`owner`; for mapping/array/struct, `name.split("Address")[0]` if any character remains. Verified in the sandbox: `StorageShapes` names two 160-bit fields `owner` and `whoAddress`. |
| **FR-STOR-31**: scope of naming, length and boolean getters, reset per contract | `scobelix/sparser.py` — `replace_names_in_assoc()`, `replace_names_in_assoc_bool()`, `_name_composite()`, `used_locs`, `rewrite_functions()` | Simple slot: only the values equal to `stor_id` receive `("name", name, num)`; mapping/array/struct: `_name_composite()` renames all the values with the same `get_loc()` and adds `("array", loc)` to `used_locs`; length: `logger.warning("storage pattern not found")`; booleans: a non-integer slot goes through `storages_assoc.get(getter[1])` and `_name_composite()` if its base is not in `used_locs`, an integer slot is renamed only if `("array", loc)` is not in `used_locs` and only for the values still equal to `("stor", size, off, ("loc", loc))`; `rewrite_functions()` begins with `used_locs.clear()`. |

Two code discrepancies, with no observable effect distinct from the statement, are worth noting: the check "the slot is accessed only as a simple slot" in `replace_names_in_assoc()` traverses the original keys (`storage` forms, without `loc`) and is therefore always true; the test `("stor", size, off, loc) in used_locs` of `replace_names_in_assoc_bool()` can never succeed, since the added elements have the form `("stor", size, off, ("loc", num))`. It is the pattern equality that effectively prevents double naming.

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-32**: names `stor<N>` and `stor<HEX>` | `scobelix/sparser.py` — `rewrite_functions()`; `scobelix/contract.py` — `Contract.make_ast()` | `name = "stor" + str(loc)` (mapping/array); for fields: `"stor" + hex(loc)[2:6].upper()` if `loc >= 1000`; same rule in `loc_to_name()` of `make_ast()` (`num < 1000`, otherwise hexadecimal). |

### 4.4 Resilience

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-33**: exclusion one by one, warning | `scobelix/sparser.py` — `_sparser_resilient()`, `_find_unresolvable_storage()` | On an exception from `_sparser(remaining)`, `_find_unresolvable_storage()` tests each access in isolation; the culprit is removed and the loop starts again; on success with exclusions, `logger.warning("Storage postprocessing: %d slot(s) excluded as unresolvable, %d slot(s) still resolved normally: %r", …)`. |
| **FR-STOR-34**: global failure → `{}`, traces not renamed | `scobelix/sparser.py` — `_sparser_resilient()`; `scobelix/contract.py` — `Contract.postprocess()` | Without an isolable culprit, the exception is re-raised (preceded by a `logger.exception` if accesses had already been excluded); `postprocess()` catches it: `logger.exception("Storage postprocessing failed. This is very bad!")` and `self.stor_defs = {}`; since `repl_stor()` was not called, the traces keep their `storage` forms. |

Contextual note of the source document (excluded access keeping its raw form, read or written): confirmed — `repl_stor()` uses `assoc.get(…, ("stor", size, off, idx))` for a write and leaves unchanged a read absent from the association; confirmed by `tests/test_sparser_resilience.py`.

### 4.5 Unification across functions and display

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-35**: writes as assignments, remaining slots named | `scobelix/contract.py` — `Contract.make_ast()` | `store_to_set()` → `("set", ("stor", …), val)`; `loc_to_name()` → `("name", "stor…", num)`, or `"stor" + prettify(num)` for a symbolic slot. |
| **FR-STOR-36**: conversion or field removed if uniform across all functions | `scobelix/contract.py` — `Contract.make_asts()` | `stor_loc_to_masks` and `stor_name_to_masks` are computed over the ASTs of all functions (masks deduplicated by `dict.fromkeys`, in the order of the functions); `cleanup()` removes `type`/`field` only if all the masks of the same slot or name have the same type and the same offset, otherwise the expression remains (rendered `field_<décalage>` by `pretty_stor()`). |
| **FR-STOR-37**: same name for two slots → logged error | `scobelix/contract.py` — `Contract.make_asts()` | `logger.error("Seems like we have two locations / storages with the same name: %s %s %s", …)` then processing continues. |

## 5. Detection of known proxy slots

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-38**: four constants, raw integer immediates | `scobelix/utils/proxy_detect.py` — `KNOWN_PROXY_SLOTS`, `detect_proxy_slots()`; `scobelix/decompiler.py` — `_decompile_with_loader()` | Dictionary constant → (name, description); only the instructions with `op.startswith("push")` and `isinstance(param, int)` are examined, on `loader.parsed_lines` (code before the metadata termination). |
| **FR-STOR-39**: deduplication and content of the hint | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` | Set `seen`; each hint is `{"line": line_no, "slot": hex(param), "name": …, "description": …}`. Verified in the sandbox: `Eip1967Proxy` gives a single hint, `line` 9, `slot` `0x360894a1…382bbc`, `eip1967.proxy.implementation`. |
| **FR-STOR-40**: purely indicative | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` | Pure function on the disassembly: no network access, no modification of the traces (the docstring states this). |

## 6. Contract constants

| Requirement | File — Function/element | Explanation |
|---|---|---|
| **FR-STOR-41**: constants, all-uppercase names last | `scobelix/contract.py` — `Contract.postprocess()` | `self.consts = [f … if f.const and f.name.upper() != f.name] + [f … if f.const and f.name.upper() == f.name]`. |

---

Navigation: [../specification-fonctionnelle/reconstruction-fonctions-stockage.md](../specification-fonctionnelle/reconstruction-fonctions-stockage.md) · [../README.md](../README.md)
