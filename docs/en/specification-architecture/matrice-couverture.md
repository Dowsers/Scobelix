# Requirements coverage matrix

This matrix lists, in a single view, the 482 functional requirements of the `docs/` directory, spread over 8 domains with one prefix each, and their implementation point in the code. It is derived mechanically from the detailed traceability documents of this directory: for each requirement, the abridged subject and the "File — Function/element" column of its traceability row, without any retouching. For the full statement, refer to the functional document; for the explanation of the mechanism (not only its location), refer to the corresponding traceability document.

## Summary

| Domain | Prefix | Requirements | Traceability document |
|---|---|---|---|
| Architecture and calling interfaces of Scobelix | `FR-ARCH` | 81 | [architecture.md](architecture.md) |
| Solidity reconstruction (solgen) and validation by compilation | `FR-SOL` | 73 | [generation-solidity.md](generation-solidity.md) |
| Integration of Scobelix into its environment | `FR-INT` | 38 | [integration.md](integration.md) |
| Decompilation pipeline: disassembly, symbolic execution, structuring and simplification | `FR-DEC` | 108 | [pipeline-decompilation.md](pipeline-decompilation.md) |
| Reconstruction of functions, parameters and storage structure | `FR-STOR` | 41 | [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md) |
| Signature resolution and regeneration of the local database | `FR-SIG` | 46 | [resolution-signatures.md](resolution-signatures.md) |
| Outputs produced by Scobelix | `FR-SOR` | 65 | [sorties.md](sorties.md) |
| Parameterization specification of the Scobelix signature databases | `FR-PARAM` | 30 | [parametrage-signatures.md](parametrage-signatures.md) |
| **Total** | | **482** | |

**482/482 requirements covered** — every identifier defined in a functional document has its row in the corresponding traceability document and below, in the same order; verified mechanically (continuous numbering from 01 to N within each prefix, none missing, none orphaned).

## Detail by domain

### Architecture and calling interfaces of Scobelix (`FR-ARCH`)

Detailed requirements in [architecture.md](architecture.md), functional statements in [../specification-fonctionnelle/architecture.md](../specification-fonctionnelle/architecture.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-ARCH-01` | importable library and command, without a server | `scobelix/decompiler.py` — `decompile_bytecode()`, `decompile_address()` ; `scobelix/__main__.py` — `main()` |
| `FR-ARCH-02` | synchronous execution, in the process and thread of the caller, compiler in a child process | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/verify/solc.py` — `binary_version()`, `_standard_json_output()` ; `scobelix/solgen/validate.py` — `validate_solidity()` |
| `FR-ARCH-03` | no network access apart from reading the code of an address and the authorized download of the compiler | `scobelix/loader.py` — `Loader.load_addr()` ; `scobelix/verify/solc.py` — `download_allowed()`, `download_solc()`, `available_releases()`, `_http_get()` ; `scobelix/utils/sigdb.py` |
| `FR-ARCH-04` | runtime bytecode, metadata block read as data, creation not distinguished | `scobelix/loader.py` — `Loader.load_binary()` ; `scobelix/utils/metadata.py` — `parse_metadata()` |
| `FR-ARCH-05` | inherited header `# Palkeoramix decompiler. ` | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-06` | result in nine parts | `scobelix/decompiler.py` — class `Decompilation` |
| `FR-ARCH-07` | decompilation of a hexadecimal bytecode, invalid input rejected | `scobelix/decompiler.py` — `decompile_bytecode()` ; `scobelix/loader.py` — `parse_hex_code()`, `InvalidBytecode`, `Loader.load_binary()` |
| `FR-ARCH-08` | decompilation of an address | `scobelix/decompiler.py` — `decompile_address()` ; `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-ARCH-09` | filter by name prefix, functions ignored apart from failures | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-ARCH-10` | Solidity generation from the decompilation, degraded mode on the AST | `scobelix/solgen/__init__.py` — `generate_solidity()` ; `scobelix/solgen/v2.py` — `generate()`, `Generator` |
| `FR-ARCH-11` | validation by an external compiler, statuses, IR pipeline | `scobelix/solgen/validate.py` — `validate_solidity()`, `ValidationResult` |
| `FR-ARCH-12` | verification capability L0 to L4 | `scobelix/verify/core.py` — `verify()` ; `scobelix/verify/__init__.py` |
| `FR-ARCH-13` | satellite tool for regenerating the signatures | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-ARCH-14` | empty bytecode or reduced to its metadata, "no code" result, state of the global budget passed on | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-15` | order of the steps | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.load_binary()`, `Loader.run()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-ARCH-16` | independent decompilation, failure isolated and logged | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-17` | storage reconstruction performed only once for the contract | `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-ARCH-18` | proxy slots detected on the raw disassembly alone | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` |
| `FR-ARCH-19` | AST and text in the same pass, AST not folded, text folded | `scobelix/function.py` — `Function.serialize()`, `Function._print()` ; `scobelix/contract.py` — `Contract.make_ast()` |
| `FR-ARCH-20` | `PANORAMIX_*` variables read only once at load time, `SCOBELIX_TIME_BUDGET` read at each invocation of the command | `scobelix/decompiler.py` — constants `FUNCTION_TIMEOUT`, `VM_RUN_TIMEOUT`, `WHILES_TIMEOUT` ; `scobelix/loader.py` — `LOADER_TIMEOUT` ; `scobelix/vm.py` — `MAX_NODE_COUNT` ; `scobelix/__main__.py` — `parse_args()`, `_time_budget_from_environment()` |
| `FR-ARCH-21` | per-function budget (720 s) covering symbolic execution, structuring and simplification, reduced by the global budget | `scobelix/decompiler.py` — `dec()` in `_decompile_with_loader()`, `_capped()` |
| `FR-ARCH-22` | symbolic execution budget (600 s); under a global budget, its share of the function budget, which ends before the function alarm | `scobelix/decompiler.py` — `dec()`, `_vm_share()`, `_capped()`, `SIMPLIFY_RESERVE` ; `scobelix/vm.py` — `VM.run()` |
| `FR-ARCH-23` | simplification stopped at the nearer of the two deadlines, function exact and marked | `scobelix/decompiler.py` — `simplification_deadline()`, `SIMPLIFY_RESERVE`, `dec()` ; `scobelix/whiles.py` — `make_whiles()` ; `scobelix/simplify.py` — `simplify_trace()`, `last_run_timed_out` |
| `FR-ARCH-24` | discovery budget (120 s), reduced by the global budget | `scobelix/loader.py` — `Loader.run()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-25` | zero value = no time limit, 75% deadline included, except under a global budget | `scobelix/vm.py` — `VM.run()` ; `scobelix/simplify.py` — `simplify_trace()` ; `scobelix/decompiler.py` — `dec()`, `simplification_deadline()`, `_capped()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-ARCH-78` | optional global time budget: option, variable read at each invocation, values rejected, very large values capped, parameter of the Python interface, whole budget per input | `scobelix/__main__.py` — `parse_args()`, `_time_budget_from_environment()`, `TIME_BUDGET_ENV`, `_seconds()`, `print_decompilation()`, `_generate_under_budget()` ; `scobelix/decompiler.py` — `decompile_bytecode()`, `decompile_address()`, `_decompile_with_loader()`, `TimeBudget.start()`, `MAX_ALARM_SECONDS` |
| `FR-ARCH-79` | reserve for the steps that follow the functions, increased by the functions stopped at their time limit; discovery and functions bounded by the remaining time; functions set aside under one second; budget exhausted | `scobelix/decompiler.py` — class `TimeBudget`, `BUDGET_RESERVE`, `BUDGET_RESERVE_MIN`, `TIME_LIMITED_RESERVE`, `MIN_FUNCTION_SECONDS`, `MIN_SLICE`, `_clock`, `_capped()`, `_vm_share()`, `simplification_deadline()`, `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-ARCH-80` | generation and validation of the command under a global budget: output reserve, generation skipped or interrupted, verification loop stopped before the alarm, validation bounded in total time or skipped, main thread | `scobelix/__main__.py` — `_generate_under_budget()`, `_validate_under_budget()`, `_generate_solidity()`, `_verification_limits()`, `_cut_by_the_budget()`, `_validate()`, `_BudgetExhausted`, `OUTPUT_RESERVE`, `SOLGEN_MIN_SECONDS`, `VERIFY_RESERVE`, `SOLGEN_SKIPPED`, `SOLGEN_INTERRUPTED`, `VALIDATION_SKIPPED` ; `scobelix/solgen/validate.py` — `validate()`, `validate_solidity()`, `DEFAULT_TIMEOUT`, `VIA_IR_NO_TIME` |
| `FR-ARCH-81` | output produced even when the budget is exhausted, written at the end; steps that the budget does not cover | `scobelix/__main__.py` — `print_decompilation()` ; `scobelix/decompiler.py` — `decompile_bytecode()`, `decompile_address()`, `_decompile_with_loader()`, `TimeBudget.start()` ; `scobelix/loader.py` — `Loader.run()` ; `scobelix/utils/signatures.py` — `make_abi()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-ARCH-26` | maximum number of nodes (500,000), pruning threshold, zero value not unlimited | `scobelix/vm.py` — `MAX_NODE_COUNT`, `VM.run()`, `VM.handle_jumps()` |
| `FR-ARCH-27` | non-integer value → error at load time of the decompilation capabilities only | `scobelix/decompiler.py`, `scobelix/loader.py`, `scobelix/vm.py` (module-level `int()` conversions) ; `scobelix/solgen/__init__.py` ; `scobelix/verify/__init__.py` |
| `FR-ARCH-28` | `WEB3_PROVIDER_URI` not interpreted by the system | `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-ARCH-29` | `SCOBELIX_ABI_ROOTS`/`SCOBELIX_SIGS_OUT` read by the tool alone | `scobelix/tools/build_local_sigs.py` — `ABI_ROOTS`, `OUT_PATH` |
| `FR-ARCH-30` | `SCOBELIX_SIGDB`, `SCOBELIX_SOLC_DIR`, `SCOBELIX_ALLOW_SOLC_DOWNLOAD` read when used | `scobelix/utils/sigdb.py` — `ENV_PATH`, `default_path()`, `_default_locations()`, `get_default()` ; `scobelix/verify/solc.py` — `DIR_ENV`, `DOWNLOAD_ENV`, `_candidate_paths()`, `_download_dir()`, `download_allowed()` |
| `FR-ARCH-31` | non-configurable constants | `scobelix/simplify.py` — `LARGE_TRACE_THRESHOLD`, `MAX_SIMPLIFY_PASSES_LARGE`, `MAX_MEM_CLEANUP_TRACE_LEN` ; `scobelix/vm.py` — `VM.run()`, `VM.handle_jumps()` ; `scobelix/decompiler.py` — `SIMPLIFY_RESERVE`, `BUDGET_RESERVE`, `BUDGET_RESERVE_MIN`, `TIME_LIMITED_RESERVE`, `MIN_FUNCTION_SECONDS`, `MAX_ALARM_SECONDS` ; `scobelix/__main__.py` — `OUTPUT_RESERVE`, `SOLGEN_MIN_SECONDS`, `VERIFY_RESERVE` ; `scobelix/solgen/validate.py` — `validate_solidity()`, `DEFAULT_TIMEOUT` ; `scobelix/solgen/contract.py` ; `scobelix/solgen/v2.py` — `DEFAULT_TARGET` ; `scobelix/solgen/tiers.py` — `SearchBudget` ; `scobelix/verify/core.py` — `Budget` ; `scobelix/verify/solc.py` — `COMPILE_CACHE_BYTES` ; `scobelix/utils/sigdb.py` — `_file_name()` |
| `FR-ARCH-32` | Python ≥ 3.9 and < 4 | `pyproject.toml` — key `python` of `[tool.poetry.dependencies]` |
| `FR-ARCH-33` | per-function budget and interruption of the generation by the global budget by means of a signal, not on Windows, main thread; global budget without a signal | `scobelix/decompiler.py` — `dec()`, class `TimeBudget` ; `scobelix/__main__.py` — `_generate_under_budget()` ; `README.md` (sections "Installation" and "Caveats") |
| `FR-ARCH-34` | Ethereum library 6.0.0-beta.8, limited uses; keccak by eth-hash | `pyproject.toml` — dependency `web3` ; `scobelix/loader.py` — `Loader.load_addr()` ; `scobelix/tools/build_local_sigs.py` — `compute_selector()` ; `scobelix/utils/sigdb.py` — `keccak256()` |
| `FR-ARCH-35` | colored logging and standard cache directory | `scobelix/__main__.py` — `main()` ; `scobelix/utils/helpers.py` — `cache_dir()` ; `scobelix/verify/solc.py` — `_download_dir()` |
| `FR-ARCH-36` | compiler not declared, optional, searched among the usual installations | `pyproject.toml` ; `scobelix/verify/solc.py` — `installed_solcs()`, `SolcNotFound` ; `scobelix/solgen/validate.py` — `validate_solidity()` ; `scobelix/solgen/storage.py` |
| `FR-ARCH-37` | installation option `verify` (pyrevm, py-evm) | `pyproject.toml` — `[tool.poetry.extras]`, dependencies `pyrevm` and `py-evm` ; `scobelix/verify/evm/__init__.py` — `available_backends()` |
| `FR-ARCH-38` | three embedded data files | `scobelix/data/abi_dump.xz`, `scobelix/data/local_sigs.json`, `scobelix/data/extra_sigs.json` ; `scobelix/utils/sigdb.py` — `DUMP_PATH`, `LOCAL_SIGS_PATH`, `EXTRA_SIGS_PATH` |
| `FR-ARCH-39` | decompilation caches never purged, database opened once, bounded caches for generation and verification | `scobelix/utils/helpers.py` — `cached()` ; `scobelix/stack.py` — `Stack.simplify_cache` ; `scobelix/core/algebra.py` — `ge_zero_cache` ; `scobelix/loader.py` — `Loader.signatures` ; `scobelix/utils/sigdb.py` — `get_default()` ; `scobelix/solgen/sigs.py` ; `scobelix/verify/solc.py` — `COMPILE_CACHE_BYTES`, `_standard_json_output()` |
| `FR-ARCH-40` | successive decompilations sharing state, including named locations | `scobelix/sparser.py` — `used_locs`, `replace_names_in_assoc()`, `replace_names_in_assoc_bool()` ; `scobelix/loader.py` — `Loader.signatures` |
| `FR-ARCH-41` | node counter reset at each symbolic execution | `scobelix/vm.py` — `VM.__init__()` |
| `FR-ARCH-42` | local fallbacks logged | `scobelix/loader.py` — `Loader.run()` ; `scobelix/folder.py` — `fold()` ; `scobelix/contract.py` — `Contract.postprocess()` ; `scobelix/utils/sigdb.py` — `_open_default()` |
| `FR-ARCH-43` | non-serializable AST → `{}` and `Failed json serialization.` | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-44` | errors propagated without recovery | `scobelix/loader.py` — `parse_hex_code()`, `Loader.load_binary()`, `Loader.load_addr()` ; `scobelix/contract.py` — `Contract.make_asts()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-45` | the per-function budget cannot be absorbed | `scobelix/decompiler.py` — class `TimeoutInterrupt` |
| `FR-ARCH-46` | `scobelix` command and module mode | `pyproject.toml` — `[tool.poetry.scripts]` ; `scobelix/__main__.py` — `main()` |
| `FR-ARCH-47` | one mandatory positional argument, code 2 otherwise | `scobelix/__main__.py` — `parse_args()` |
| `FR-ARCH-48` | nature of the argument according to its length, `--bytecode` forces bytecode | `scobelix/__main__.py` — `parse_args()`, `print_decompilation()` |
| `FR-ARCH-49` | `-` reads standard input, always a bytecode, warning for an address form | `scobelix/__main__.py` — `print_decompilation()`, `_ADDRESS_RE` |
| `FR-ARCH-50` | comma-separated list, successive processing, stop at the first error | `scobelix/__main__.py` — `main()` |
| `FR-ARCH-51` | option `-v`, numeric value or name defined in uppercase by the standard logging (including `BASIC_FORMAT`), error otherwise | `scobelix/__main__.py` — `main()`, `parse_args()` |
| `FR-ARCH-52` | `--profile` writes `scobelix.prof`, even on failure | `scobelix/__main__.py` — `main()` |
| `FR-ARCH-53` | `--profile` has no effect on a list | `scobelix/__main__.py` — `main()` |
| `FR-ARCH-54` | `--function`, empty default = all | `scobelix/__main__.py` — `parse_args()`, `print_decompilation()` |
| `FR-ARCH-55` | four format flags, strict precedence; `--bytecode` and `--time-budget` apply to all formats | `scobelix/__main__.py` — `print_decompilation()` |
| `FR-ARCH-56` | generation options only with `--solidity` | `scobelix/__main__.py` — `print_decompilation()`, `_solgen_payload()`, `_generate_under_budget()`, `_validate_under_budget()`, `_generate_solidity()`, `_validate()` |
| `FR-ARCH-57` | values of the generation options, rejection with code 2 | `scobelix/__main__.py` — `parse_args()`, `_solc_version()`, `_seconds()`, `_generate_solidity()`, `_verification_limits()` |
| `FR-ARCH-58` | `--verbose`/`--explain` by literal presence in the process arguments | `scobelix/vm.py` — `VM.apply_stack()`, `VM.handle_jumps()` ; `scobelix/prettify.py` — `explain()`, `explain_text()` ; `scobelix/decompiler.py` — `dec()` |
| `FR-ARCH-59` | `--explain` writes to standard output before the main output | `scobelix/prettify.py` — `explain()`, `explain_text()` |
| `FR-ARCH-60` | undeclared options and ambiguous abbreviations rejected, unambiguous abbreviations accepted | `scobelix/__main__.py` — `parse_args()` |
| `FR-ARCH-61` | exit codes 0, 2 and 1; asymmetry between `--combined-json` and `--solidity` alone | `scobelix/__main__.py` — `main()`, `_print_verification()`, `_solgen_payload()`, `_generate_under_budget()`, `_validate_under_budget()` |
| `FR-ARCH-62` | two public decompilation functions, global time budget as a named parameter | `scobelix/decompiler.py` — `decompile_bytecode()`, `decompile_address()` ; `scobelix/solgen/__init__.py` — `generate_solidity()` |
| `FR-ARCH-63` | nine fields with empty default values | `scobelix/decompiler.py` — classes `Decompilation`, `TimeBudget` |
| `FR-ARCH-64` | `json` serializable or `{}`, keys `proxy_hints`, `metadata`, `dispatcher` identical | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-ARCH-65` | disassembly, bytecode and functions exposed by the API only | `scobelix/__main__.py` — `print_decompilation()` |
| `FR-ARCH-66` | Solidity generation, named parameters, result, value errors | `scobelix/solgen/__init__.py` — `generate_solidity()` ; `scobelix/solgen/v2.py` — `SolgenResult`, `generate()`, `CONTRACT_NAME` |
| `FR-ARCH-67` | two validation functions, optional timeout (total of the validation), six-field result | `scobelix/solgen/validate.py` — `validate()`, `validate_solidity()`, `DEFAULT_TIMEOUT`, class `ValidationResult` ; `scobelix/verify/solc.py` — `solc_for_source()` |
| `FR-ARCH-68` | verification function, available machines and compilers | `scobelix/verify/core.py` — `verify()` ; `scobelix/verify/__init__.py` ; `scobelix/verify/evm/__init__.py` — `available_backends()` ; `scobelix/verify/solc.py` — `installed_solcs()` |
| `FR-ARCH-69` | proxy slot detection exposed | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` |
| `FR-ARCH-70` | exceptions for the errors of FR-ARCH-44 and for a rejected global budget, normal return otherwise | `scobelix/loader.py` — `InvalidBytecode` ; `scobelix/decompiler.py` — `_decompile_with_loader()`, `TimeBudget.start()` |
| `FR-ARCH-71` | main thread required, except for a zero per-function budget without a global budget | `scobelix/decompiler.py` — `dec()`, `_capped()` |
| `FR-ARCH-72` | no logging configuration by the API | `scobelix/__main__.py` — `main()` ; `scobelix/matcher.py` |
| `FR-ARCH-73` | shared state without a means of resetting, apart from the signature database | `scobelix/utils/sigdb.py` — `set_default()` |
| `FR-ARCH-74` | public interface of the signature database | `scobelix/utils/sigdb.py` — `lookup_function()`, `lookup_event()`, `lookup_error()`, `SigDB`, `SigDB.stats()`, `function_selector()`, `event_topic()`, `canonical_type()`, `canonical_signature()`, `default_path()`, `default_sources()`, `build()`, `ensure_built()`, `get_default()`, `set_default()` |
| `FR-ARCH-75` | dedicated module, without arguments, driven by two variables read at load time | `scobelix/tools/build_local_sigs.py` — `main()`, `ABI_ROOTS`, `OUT_PATH` |
| `FR-ARCH-76` | variable absent or empty → help message, normal end | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-ARCH-77` | never invoked by the pipeline, effect through the local file, source of the database | `scobelix/tools/build_local_sigs.py` ; `scobelix/utils/sigdb.py` — `default_sources()`, `data_hash()`, `default_path()` |

### Solidity reconstruction (solgen) and validation by compilation (`FR-SOL`)

Detailed requirements in [generation-solidity.md](generation-solidity.md), functional statements in [../specification-fonctionnelle/generation-solidity.md](../specification-fonctionnelle/generation-solidity.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-SOL-01` | complete input, signature database verified by hash | `scobelix/solgen/v2.py` — `_collect()`, `Generator._prepare()` ; `scobelix/solgen/sigs.py` — `function_candidates()`, `event_candidates()`, `error_candidates()`, `_from_entry()`, `_lookup()` |
| `FR-SOL-02` | JSON degraded mode | `scobelix/solgen/v2.py` — `_collect()`, `_clean_metadata()`, `_clean_dispatcher()`, `Generator._prepare()` ; `scobelix/solgen/lift.py` — `lift_function()`, `_Lifter.json_slot()`, `_Lifter.e_stor()` |
| `FR-SOL-03` | bytecode absent | `scobelix/solgen/v2.py` — `Generator._prepare()` ; `scobelix/solgen/lift.py` — `_Lifter.bytes_()` |
| `FR-SOL-04` | empty contract, entry points absent | `scobelix/solgen/v2.py` — `_collect()`, `Generator._prepare()` ; `scobelix/solgen/contract.py` — `_header()` |
| `FR-SOL-05` | parameters and rejections | `scobelix/solgen/__init__.py` — `generate_solidity()` ; `scobelix/solgen/v2.py` — `Generator.__init__()`, `CONTRACT_NAME` ; `scobelix/solgen/pipeline.py` — `IDIOM_LEVELS` |
| `FR-SOL-06` | exactness, nothing omitted | `scobelix/solgen/lift.py` — `_Lifter.unstructured()`, `_Lifter.st_undefined()`, `_Lifter.e_undefined()`, `_Lifter.st_continue()`, `_STATEMENTS`, `_EXPRESSIONS` ; `scobelix/solgen/render.py` — `_FunctionRenderer.s_Unstructured()`, `_FunctionRenderer.expr()`, `_FunctionRenderer.s_Continue()` |
| `FR-SOL-07` | failure of a rewrite | `scobelix/solgen/pipeline.py` — `run_passes()`, `prepare()`, `finish()` |
| `FR-SOL-08` | content of the result | `scobelix/solgen/v2.py` — `SolgenResult`, `SolgenResult.to_json()`, `_table()`, `_storage_layout()`, `_original()`, `record()` ; `scobelix/solgen/passes/storage.py` — `finish()` |
| `FR-SOL-09` | targeted version | `scobelix/solgen/v2.py` — `choose_target()`, `DEFAULT_TARGET`, `_assemble()`, `Generator._run()` ; `scobelix/solgen/render.py` — `RenderContext.need()`, `CANCUN` |
| `FR-SOL-10` | SPDX, `pragma`, `abicoder v1` | `scobelix/solgen/contract.py` — `assemble()` ; `scobelix/solgen/v2.py` — `_original_abi_v2()` ; `scobelix/solgen/abi.py` — `uses_abi_v1()`, `uses_abi_v2()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.x_Env()` |
| `FR-SOL-11` | header comment | `scobelix/solgen/contract.py` — `_header()`, `_VERIFIED_LEGEND` |
| `FR-SOL-12` | order of the elements | `scobelix/solgen/contract.py` — `assemble()`, `_Structs` ; `scobelix/solgen/pipeline.py` — `DECLARATION_KINDS`, `PassContext.declare()` |
| `FR-SOL-13` | named functions | `scobelix/solgen/abi.py` — `analyse_entry()`, `_choose()`, `function_name_ok()`, `_param_name()`, `head_checks()`, `head_size()`, `validator()` ; `scobelix/solgen/contract.py` — `_signature()` |
| `FR-SOL-14` | locations, structures, private wrapper | `scobelix/solgen/contract.py` — `_signature()`, `_Structs.name()`, `assemble()` ; `scobelix/solgen/abi.py` — `WRAP_SLOTS` |
| `FR-SOL-15` | mutability, value check | `scobelix/solgen/abi.py` — `set_mutability()`, `mutability()`, `strip_callvalue_check()` ; `scobelix/solgen/v2.py` — `Generator._prepare()`, `_constant_getter_mutability()` |
| `FR-SOL-16` | untyped routed functions | `scobelix/solgen/contract.py` — `assemble()` ; `scobelix/solgen/abi.py` — `EntrySpec.routed` |
| `FR-SOL-17` | typed routed functions | `scobelix/solgen/contract.py` — `_routed_signature()`, `_route_call()`, `_routed_entry()`, `_param_types()`, `_fresh()`, `assemble()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.s_Return()`, `_FunctionRenderer.s_Stop()` |
| `FR-SOL-18` | fallback and receive | `scobelix/solgen/v2.py` — `_default_revert()`, `Generator._prepare()` ; `scobelix/solgen/contract.py` — `assemble()`, `_reads_calldata()` |
| `FR-SOL-19` | NatSpec | `scobelix/solgen/contract.py` — `_natspec()`, `_DECODER_NOTES`, `_FLAG_NOTES`, `DIFFERING` |
| `FR-SOL-20` | reserved names, shadowing | `scobelix/solgen/render.py` — `reserved_name()`, `_KEYWORDS`, `_BUILTINS`, `_CONTEXTUAL`, `_GENERATED_NAMES`, `_GENERATED_RE`, `_YUL_NAMES`, `_TYPE_NAME_RE` ; `scobelix/solgen/contract.py` — `_declared_names()` |
| `FR-SOL-21` | failed functions | `scobelix/solgen/v2.py` — `_collect()`, `Generator._prepare()`, `Generator._run()`, `derive_confidence()` |
| `FR-SOL-22` | `unchecked` | `scobelix/solgen/render.py` — `_FunctionRenderer.render()`, `_FunctionRenderer._block()`, `_FunctionRenderer.guarded()`, `_FunctionRenderer.facts()`, `_FunctionRenderer._chain()`, `_FunctionRenderer._sub()` |
| `FR-SOL-23` | assembly helpers | `scobelix/solgen/render.py` — `_HELPERS`, `Helpers.use()`, `Helpers.sources()`, `_FunctionRenderer.x_Op()`, `_FunctionRenderer.x_Mask()`, `_FunctionRenderer.x_Field()`, `_FunctionRenderer.expr()` |
| `FR-SOL-24` | comparisons, booleans, choices | `scobelix/solgen/render.py` — `_FunctionRenderer.x_Op()`, `_FunctionRenderer.signed()`, `_FunctionRenderer._cmp_operand()`, `_FunctionRenderer._iszero()`, `_FunctionRenderer.w()`, `_FunctionRenderer.b()`, `_FunctionRenderer._compare_addresses()`, `_FunctionRenderer.x_Ternary()`, `_may_halt()`, `max_literal()` |
| `FR-SOL-25` | constants | `scobelix/solgen/render.py` — `literal()`, `time_literal()`, `_FunctionRenderer._add()`, `_is_timestamp()` |
| `FR-SOL-26` | environment | `scobelix/solgen/render.py` — `_FunctionRenderer.x_Env()`, `_FunctionRenderer.x_Balance()`, `_FunctionRenderer.x_ExtCodeSize()`, `_FunctionRenderer.x_ExtCodeHash()`, `_FunctionRenderer.x_BlockHash()`, `_FunctionRenderer.x_BlobHash()` |
| `FR-SOL-27` | call data | `scobelix/solgen/render.py` — `_FunctionRenderer.x_CalldataWord()`, `_FunctionRenderer.x_Param()`, `_FunctionRenderer._dynamic_param()` ; `scobelix/solgen/contract.py` — `_word_views()`, `_dynamic_views()` |
| `FR-SOL-28` | storage by location | `scobelix/solgen/render.py` — `_FunctionRenderer.x_Sload()`, `_FunctionRenderer.s_Sstore()`, `_FunctionRenderer.x_Field()`, `_FunctionRenderer.x_TLoad()`, `_FunctionRenderer.s_TStore()` |
| `FR-SOL-29` | emulated memory | `scobelix/solgen/render.py` — `_FunctionRenderer.__init__()`, `_FunctionRenderer.render()`, `_FunctionRenderer.s_Mstore()`, `_FunctionRenderer.x_MLoad()` |
| `FR-SOL-30` | byte sequences | `scobelix/solgen/render.py` — `_FunctionRenderer.bytes_()`, `_FunctionRenderer.x_Keccak()`, `_FunctionRenderer.x_BytesWord()`, `_HELPERS` ; `scobelix/solgen/contract.py` — `assemble()` |
| `FR-SOL-31` | execution endings | `scobelix/solgen/render.py` — `_FunctionRenderer.s_Return()`, `_FunctionRenderer.s_Stop()`, `_FunctionRenderer.s_Revert()`, `_FunctionRenderer.s_Invalid()`, `_FunctionRenderer.s_SelfDestruct()`, `_FunctionRenderer.s_Require()`, `_FunctionRenderer._tail()`, `string_literal()` ; `scobelix/solgen/lift.py` — `_Lifter.st_require()`, `_Lifter.require_branch()` |
| `FR-SOL-32` | logs, calls, creations | `scobelix/solgen/render.py` — `_FunctionRenderer.s_Log()`, `_FunctionRenderer.s_ExtCall()`, `_FunctionRenderer._ext_call_text()`, `_FunctionRenderer.payload()`, `_FunctionRenderer.call_ok()`, `_FunctionRenderer.call_addr()`, `_FunctionRenderer.s_Create()`, `_FunctionRenderer.s_Precompile()` ; `scobelix/solgen/lift.py` — `_Lifter.call_out()` |
| `FR-SOL-33` | control flow | `scobelix/solgen/render.py` — `_FunctionRenderer.s_If()`, `_FunctionRenderer.s_While()`, `_FunctionRenderer.s_For()`, `_FunctionRenderer.s_Continue()`, `_FunctionRenderer.s_Break()`, `_FunctionRenderer.parallel()`, `_FunctionRenderer._go_var()`, `_FunctionRenderer._after_loop()`, `_depends()` ; `scobelix/solgen/lift.py` — `_Lifter.label()`, `_Lifter.st_while()`, `_Lifter.setvars()`, `_Lifter.local_name()` |
| `FR-SOL-34` | stack depth | `scobelix/solgen/render.py` — `_FunctionRenderer.hoist_plan()`, `_FunctionRenderer._plan_operands()`, `_FunctionRenderer._emit_hoisted()`, `_FunctionRenderer._emit_memory()`, `_FunctionRenderer._hoisted()`, `_FunctionRenderer._cond_var()`, `_FunctionRenderer._loop_check()`, `_FunctionRenderer._frame()`, `_FunctionRenderer.__init__()`, `_STACK_BUDGET` ; `scobelix/solgen/stack.py` — `StackModel`, `StackModel.stmt_need()`, `StackModel.plan()`, `StackModel.plan_memory()`, `reorder_safe()`, `Index.order_safe()`, `WINDOW` |
| `FR-SOL-35` | comments and strings | `scobelix/solgen/render.py` — `comment_text()`, `string_literal()`, `_ESCAPES` |
| `FR-SOL-36` | order and switches of the rewrites | `scobelix/solgen/pipeline.py` — `PASS_ORDER`, `available_passes()`, `PassContext.enabled()`, `PassContext.off_everywhere()`, `prepare()`, `run_passes()`, `finish()` ; `scobelix/solgen/passes/__init__.py` (contract of a rewrite) ; `scobelix/solgen/v2.py` — `Generator.regenerate()`, `Generator._run()` ; `scobelix/solgen/storage.py` — `exclude()` |
| `FR-SOL-37` | `abi`, decoder prologue | `scobelix/solgen/passes/abi.py` — `run()`, `_prologue()`, `_classify()`, `_removable()`, `_select()`, `_rebuild()`, `_name_params()` ; `scobelix/solgen/abi.py` — `head_checks()`, `validator()` |
| `FR-SOL-38` | `abi`, enumerations, locations, returns | `scobelix/solgen/passes/abi.py` — `_enum_name()`, `_enum_declaration()`, `_locations()`, `_refine_returns()`, `_column_type()`, `_standard_string()`, `finish()` |
| `FR-SOL-39` | `abi`, typed routes | `scobelix/solgen/passes/abi.py` — `_route()`, `_memory_strings()`, `run()` ; `scobelix/solgen/v2.py` — `Generator._run()` |
| `FR-SOL-40` | notes on legacy decoders | `scobelix/solgen/v2.py` — `_dispatch_flags()`, `_legacy_decoder_flags()`, `_indirect_calldata()` ; `scobelix/solgen/passes/abi.py` — `_allocates_elsewhere()`, `FLAG_MEMORY_START` ; `scobelix/solgen/contract.py` — `_DECODER_NOTES` |
| `FR-SOL-41` | inference of the storage layout | `scobelix/solgen/storage.py` — `analyse()`, `infer_layout()`, `parse_slot()`, `decompose_keccak()`, `check()`, `self_check()`, `name_types()`, `state_declarations()`, `type_declarations()`, `namespace_declarations()`, `Layout` ; `scobelix/solgen/passes/storage.py` — `prepare()`, `finish()`, `assign_names()` |
| `FR-SOL-42` | `storage`, rewritten accesses | `scobelix/solgen/passes/storage.py` — `run()`, `_Rewriter`, `_Rewriter.read()`, `_Rewriter.store()`, `_Rewriter.key_fits()`, `_Rewriter.index_ok()`, `_Rewriter.whole_variables()`, `_Rewriter.split_constant()`, `cuts_a_variable()` ; `scobelix/solgen/storage.py` — `Layout.resolve()` |
| `FR-SOL-43` | `getters`, fallback to accessor | `scobelix/solgen/passes/getters.py` — `prepare()`, `run()`, `finish()`, `solc_getter()`, `getter_params()`, `constant_literal()` ; `scobelix/solgen/pipeline.py` — `PassContext.fold()` ; `scobelix/solgen/contract.py` — `assemble()` |
| `FR-SOL-44` | `reverts` | `scobelix/solgen/passes/reverts.py` — `run()`, `finish()`, `_Rewriter.block()`, `_Rewriter.require()`, `_Rewriter.named()`, `_Errors.candidates()`, `_Errors.resolve()`, `decode_arguments()`, `local_values()`, `with_locals()` ; `scobelix/solgen/sigs.py` — `error_candidates()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.s_Require()`, `_FunctionRenderer.s_Revert()` |
| `FR-SOL-45` | `arith` | `scobelix/solgen/passes/arith.py` — `run()`, `expected_guards()`, `Normaliser`, `_Arith.absorb()`, `_Arith.use()`, `_Arith.bind()`, `_Arith.divisions()`, `_Arith.bounds()`, `_Arith.keep()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.x_Typed()` |
| `FR-SOL-46` | `calls` | `scobelix/solgen/passes/calls.py` — `run()`, `finish()`, `_Rewriter.call()`, `_Rewriter.high_level()`, `_Rewriter.transfer()`, `_Rewriter.forward()`, `_Rewriter.builtin()`, `_Rewriter.low_level()`, `_Interfaces.name()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.s_HighCall()`, `_FunctionRenderer.s_Transfer()`, `_FunctionRenderer.s_Forward()`, `_FunctionRenderer.s_Builtin()`, `_FunctionRenderer.s_ExtCall()` |
| `FR-SOL-47` | `events` | `scobelix/solgen/passes/events.py` — `run()`, `finish()`, `_Events.candidates()`, `_Events.named()`, `_Events.decode()`, `_Events.anonymous()`, `_Events.declaration()`, `data_arguments()` ; `scobelix/solgen/render.py` — `_FunctionRenderer.s_Emit()`, `_FunctionRenderer.s_Log()` |
| `FR-SOL-48` | `loops` | `scobelix/solgen/passes/loops.py` — `run()`, `_Loops.loop()`, `_Loops.breaks()`, `_Loops.implied()`, `sequence()`, `_Loops.induction()`, `_Loops.header_step()`, `_Loops.tail()` ; `scobelix/solgen/scopes.py` — `sites()` ; `scobelix/solgen/render.py` — `_FunctionRenderer._in_place()` |
| `FR-SOL-49` | `naming` | `scobelix/solgen/passes/naming.py` — `prepare()`, `run()`, `finish()`, `_Namer.locals()`, `_Namer.parameters()`, `state_names()`, `singular()`, `value_name()`, `cached_names()`, `contract_names()` ; `scobelix/solgen/passes/storage.py` — `assign_names()` |
| `FR-SOL-50` | `compound` | `scobelix/solgen/passes/compound.py` — `run()`, `_Compound.stmt()`, `_Compound.assign()`, `_Compound.typed_compound()`, `_Compound.evm_compound()`, `_Compound.expr()`, `_Compound.bool_return()` |
| `FR-SOL-51` | `modifiers` | `scobelix/solgen/passes/modifiers.py` — `prepare()`, `run()`, `finish()`, `first_check()`, `lifted_check()`, `check_name()` ; `scobelix/solgen/contract.py` — `_modifiers()` |
| `FR-SOL-52` | choice of the compiler, absence | `scobelix/solgen/validate.py` — `validate_solidity()` ; `scobelix/verify/solc.py` — `solc_for_source()` |
| `FR-SOL-53` | temporary file, `--bin`, timeout per execution and total timeout | `scobelix/solgen/validate.py` — `validate_solidity()`, `DEFAULT_TIMEOUT`, `_clock` |
| `FR-SOL-54` | via-IR retry, skipped for lack of time under a total timeout | `scobelix/solgen/validate.py` — `validate_solidity()`, `VIA_IR_ONLY`, `VIA_IR_NO_TIME`, `ValidationResult` |
| `FR-SOL-55` | timeout exceeded, launch impossible | `scobelix/solgen/validate.py` — `validate_solidity()` |
| `FR-SOL-56` | lines, statuses, version | `scobelix/solgen/validate.py` — `validate_solidity()`, `ValidationResult` |
| `FR-SOL-57` | validation of a result | `scobelix/solgen/validate.py` — `validate()` |
| `FR-SOL-58` | `valid` attests compilation only | `scobelix/solgen/validate.py` — `validate_solidity()` (docstring) |
| `FR-SOL-59` | per-function levels | `scobelix/solgen/v2.py` — `Generator._run()`, `Generator.full_passes()` ; `scobelix/solgen/contract.py` — `_render()` ; `scobelix/solgen/render.py` — `exact_machinery()`, `_MACHINERY_RE` |
| `FR-SOL-60` | static guards, flags | `scobelix/solgen/v2.py` — `RISK_FLAGS`, `risk_flags()`, `Generator._prepare()`, `Generator.regenerate()`, `_GUARD_ROUNDS`, `Generator._run()`, `_dispatch_flags()` ; `scobelix/solgen/lift.py` (docstring: lifting flags) ; `scobelix/solgen/abi.py` — `analyse_entry()` |
| `FR-SOL-61` | time limit of the decompiler | `scobelix/solgen/v2.py` — `_FnInput`, `_collect()`, `Generator._prepare()`, `Generator._run()` ; `scobelix/solgen/contract.py` — `FLAG_TIME_LIMITED`, `_FLAG_NOTES`, `_render()` |
| `FR-SOL-62` | verdict and confidence | `scobelix/solgen/v2.py` — `derive_confidence()`, `_table()`, `record()` ; `scobelix/solgen/contract.py` — `DIFFERING`, `Unit` |
| `FR-SOL-63` | warnings | `scobelix/solgen/v2.py` — `Generator._prepare()`, `Generator._run()`, `_shown()` |
| `FR-SOL-64` | determinism | `scobelix/solgen/contract.py` — `assemble()` ; `scobelix/solgen/v2.py` — `_table()` ; `scobelix/solgen/tiers.py` (docstring) |
| `FR-SOL-65` | rule of the result | `scobelix/solgen/tiers.py` — `search()`, `_Loop.run()`, `_Loop._finish()`, `OK_VERDICTS` ; `scobelix/solgen/v2.py` — `generate()`, `Generator.search()`, `record()` |
| `FR-SOL-66` | verification impossible | `scobelix/solgen/tiers.py` — `search()`, `_unverified()`, `_exact_warning()`, `ALL_OFF`, `_Loop._finish()`, `_Loop._carried()` ; `scobelix/solgen/v2.py` — `_check()` |
| `FR-SOL-67` | L0 repair | `scobelix/solgen/tiers.py` — `_Loop._repair_l0()`, `_Loop.L0_ATTEMPTS`, `locate_errors()`, `_minimise()`, `_ddmin()`, `_Loop._l0_round()`, `_Loop._compile()`, `_Loop._warnings()` ; `scobelix/solgen/contract.py` — `entry_spans()`, `router_spans()` ; `scobelix/solgen/v2.py` — `_level_warnings()` |
| `FR-SOL-68` | L2 repair | `scobelix/solgen/tiers.py` — `_Loop._settle()`, `_Loop.L2_ATTEMPTS`, `layout_rows()`, `_Loop._l2_level()`, `_Loop._warnings()` ; `scobelix/solgen/storage.py` — `exclude()` |
| `FR-SOL-69` | L3 search | `scobelix/solgen/tiers.py` — `_Loop.run()`, `_Loop._search()`, `_Loop._l3_round()`, `_Loop._candidate()`, `_Loop._execute()`, `_Loop._fingerprints()`, `_Loop._state()`, `_Loop._drop()`, `_sequence_only()`, `_Loop._warnings()` |
| `FR-SOL-70` | L4 | `scobelix/solgen/tiers.py` — `_Loop._l4_level()`, `SearchBudget` |
| `FR-SOL-71` | budget | `scobelix/solgen/tiers.py` — `SearchBudget`, `SearchBudget.of()`, `_verify_budget()`, `_Loop._remaining()`, `_Loop._out_of()`, `_Loop._run_limit()`, `_Loop._why_not()`, `_Loop._demote()`, `_Loop._carried()`, `_Loop._compile()` |
| `FR-SOL-72` | verified text | `scobelix/solgen/v2.py` — `summary_lines()`, `record()`, `short_counterexample()`, `_cut()` ; `scobelix/solgen/tiers.py` — `_Loop._lines()` ; `scobelix/solgen/contract.py` — `_header()`, `_VERIFIED_LEGEND`, `_natspec()` |
| `FR-SOL-73` | verification report | `scobelix/solgen/tiers.py` — `Verification`, `Verification.passed`, `Verification.to_json()`, `_Loop._summary()`, `_Loop._finish()` ; `scobelix/solgen/v2.py` — `_verify()`, `_level_warnings()`, `SolgenResult.verification_json()` |

### Integration of Scobelix into its environment (`FR-INT`)

Detailed requirements in [integration.md](integration.md), functional statements in [../specification-fonctionnelle/integration.md](../specification-fonctionnelle/integration.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-INT-01` | code reading triggered only by the decompilation of an address | `scobelix/loader.py` — `Loader.load_addr()` ; `scobelix/__main__.py` — `print_decompilation()` |
| `FR-INT-02` | alphanumeric address, lowercase, checksum, before any access | `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-INT-03` | code at the latest block, decompiled like a bytecode, account without code → "no code" | `scobelix/loader.py` — `Loader.load_addr()`, `Loader.load_binary()` |
| `FR-INT-04` | choice of the node by the library | `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-INT-05` | neither retry nor own timeout | `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-INT-06` | JSON-RPC access point answering the code read | `scobelix/loader.py` — `Loader.load_addr()` |
| `FR-INT-07` | published version identified by `--version`, `--standard-json`, `--bin`, `--via-ir`, exit code, diagnostics, pragma | `scobelix/verify/solc.py` — `binary_version()`, `parse_version_output()`, `_standard_json_output()` ; `scobelix/solgen/validate.py` — `validate_solidity()` ; `scobelix/solgen/contract.py` — `assemble()` |
| `FR-INT-08` | search order, identification by `--version`, scripts discarded | `scobelix/verify/solc.py` — `_candidate_paths()`, `installed_solcs()`, `binary_version()`, `SEARCH_PATTERNS` |
| `FR-INT-09` | choice of the version, explicit failure | `scobelix/verify/solc.py` — `find_solc()`, `solc_for_source()`, `select_version()`, `versions_matching()` ; `scobelix/verify/core.py` — `verify()` ; `scobelix/solgen/validate.py` — `validate_solidity()` |
| `FR-INT-10` | official download, list, SHA-256, version, atomic rename, `User-Agent` | `scobelix/verify/solc.py` — `download_allowed()`, `download_solc()`, `_release_list()`, `_platform_dir()`, `_http_get()`, `_download_dir()`, `BINARIES_URL`, `USER_AGENT` |
| `FR-INT-11` | pyrevm and py-evm optional, roles, availability, Cancun | `scobelix/verify/evm/__init__.py` — `available_backends()`, `make_world()`, `BACKENDS` ; `scobelix/verify/core.py` — `_backends()` |
| `FR-INT-12` | without a machine or without a compiler, code produced, exact form, code 0 | `scobelix/verify/core.py` — `verify()` ; `scobelix/solgen/tiers.py` — `search()`, `_exact_warning()` ; `scobelix/__main__.py` — `_print_verification()` |
| `FR-INT-13` | database in the user cache, fingerprinted name, single construction under lock, read-only | `scobelix/utils/helpers.py` — `cache_dir()` ; `scobelix/utils/sigdb.py` — `default_path()`, `_file_name()`, `data_hash()`, `ensure_built()`, `_exclusive_lock()`, `build()`, `_connect_ro()` |
| `FR-INT-14` | `SCOBELIX_SIGDB`, foreign file never replaced, private fallback, volume | `scobelix/utils/sigdb.py` — `ENV_PATH`, `_default_locations()`, `_check_replaceable()`, `_private_temp_dir()`, `_open_default()` |
| `FR-INT-15` | data read from the package, written by the tool only | `scobelix/utils/sigdb.py` — `DATA_DIR`, `DUMP_PATH`, `LOCAL_SIGS_PATH`, `EXTRA_SIGS_PATH` ; `scobelix/tools/build_local_sigs.py` — `OUT_PATH` |
| `FR-INT-16` | only `scobelix.prof` written to the current directory | `scobelix/__main__.py` — `main()` |
| `FR-INT-17` | temporary directory specific to each validation, deleted | `scobelix/solgen/validate.py` — `validate_solidity()` |
| `FR-INT-18` | writes outside the current directory limited | `scobelix/utils/sigdb.py` — `build()`, `ensure_built()` ; `scobelix/verify/solc.py` — `download_solc()`, `_standard_json_output()` ; `scobelix/solgen/validate.py` — `validate_solidity()` |
| `FR-INT-19` | package built by poetry-core ≥ 1.2.0, single version `X.Y.Z` | `pyproject.toml` — `[build-system]`, key `version` |
| `FR-INT-20` | console script, interpreter constraint, dependencies, `verify` option | `pyproject.toml` — `[tool.poetry.scripts]`, `[tool.poetry.dependencies]`, `[tool.poetry.extras]`, `[tool.poetry.group.dev.dependencies]` |
| `FR-INT-21` | three data files included in the package | `pyproject.toml` — key `packages` |
| `FR-INT-22` | test directory, plugin disabled, `slow` marker excluded by default | `pyproject.toml` — `[tool.pytest.ini_options]` |
| `FR-INT-23` | setuptools < 81 required by the Ethereum library alone, not declared | `.github/workflows/ci.yml` — step `Install dependencies` ; `pyproject.toml` ; `scobelix/loader.py` — `Loader.load_addr()` ; `scobelix/tools/build_local_sigs.py` |
| `FR-INT-24` | triggered on push and on merge request to the working branch or `master`, except when the head commit is marked `[skip ci]` | `.github/workflows/ci.yml` — key `on` ; `.github/workflows/bump-version.yml` — step `Commit and push changes` |
| `FR-INT-25` | Ubuntu, Python 3.9 / 3.10 / 3.11, without global stop | `.github/workflows/ci.yml` — job `test` |
| `FR-INT-26` | steps in order | `.github/workflows/ci.yml` — steps `Install dependencies`, `Install the solc releases the tests compile with`, `Build the signature database`, `Run tests`, `Run slow tests`, `Lint (report only - not a merge gate yet)` |
| `FR-INT-27` | informational style checker | `.github/workflows/ci.yml` — step `Lint (report only - not a merge gate yet)` |
| `FR-INT-28` | versioning on push to the working branch, not re-triggered thanks to `[skip ci]` | `.github/workflows/bump-version.yml` — key `on`, step `Commit and push changes` |
| `FR-INT-29` | version = max(manifest, latest tag) + patch, single line rewritten | `.github/workflows/bump-version.yml` — step `Bump version in pyproject.toml` |
| `FR-INT-30` | commit if changed, author declared as a robot, push of the branch, tag | `.github/workflows/bump-version.yml` — steps `Commit and push changes`, `Tag the new version` |
| `FR-INT-31` | dedicated token, full history | `.github/workflows/bump-version.yml` — step `Checkout repo` |
| `FR-INT-32` | pytest suite and coverage | `tests/` (engine `test_*.py` modules, including `test_golden_fixtures.py`, `test_dispatcher.py`, `test_metadata.py`, `test_memory_seed.py`, `test_vm_semantics.py`, `test_trace_nodes.py`, `test_simplify.py`, `test_simplify_fuzz.py`, `test_simplify_time_limit.py`, `test_time_budget.py`, `test_hash_seed.py`, `test_storage_defs.py`, `test_param_inference.py`, `test_function_traits.py`, `test_proxy_detect.py`, `test_sigdb.py`, `test_loader_input.py`, `test_main_input.py`, `test_main_combined_json.py`, `test_solgen_validate.py`, `test_fixtures_build.py`) ; `tests/solgen/` ; `tests/verify/` |
| `FR-INT-33` | compilation tests skipped without the exact version, failure on compiler rejection, execution tests skipped without a machine | `tests/solgen/conftest.py` — `installed()`, `solc_or_skip()`, `compile_or_fail()`, `backend_or_skip()` ; `tests/verify/verify_helpers.py` — `solc_path()`, `requires_solc`, `requires_backend` ; `tests/test_solgen_validate.py` |
| `FR-INT-34` | reference bytecodes, registry, byte-exact rebuild | `tests/fixtures/build_fixtures.py` — `compile_fixture()`, `main()` ; `tests/fixtures/fixtures.json` ; `tests/fixtures/bytecode/`, `tests/fixtures/sources/` ; `tests/test_fixtures_build.py` — `test_every_bytecode_fixture_is_registered()`, `test_fixture_rebuilds_byte_identical()` |
| `FR-INT-35` | `slow` marker, excluded by default, `-m slow` | `pyproject.toml` — `[tool.pytest.ini_options]` ; `tests/solgen/conftest.py` — `BUILD_VARIANTS`, `LONG_DIFFERENTIAL`, `fixture_params()`, `differential_fixtures()` |
| `FR-INT-36` | strict expected failure for a documented limitation | `tests/solgen/test_storage_fixtures.py` — `_L2_AMBIGUOUS`, `test_l2_touched_variables_at_their_positions()` |
| `FR-INT-37` | executable examples of pattern filtering outside the suite | `scobelix/matcher.py` |
| `FR-INT-38` | inherited Jenkins pipeline and shell script, outside the contract | `Jenkinsfile` (steps `Fetch bytecode & decompile`, `Verify Vyper file`, `post` block) ; `decompile_link.sh` |

### Decompilation pipeline: disassembly, symbolic execution, structuring and simplification (`FR-DEC`)

Detailed requirements in [pipeline-decompilation.md](pipeline-decompilation.md), functional statements in [../specification-fonctionnelle/pipeline-decompilation.md](../specification-fonctionnelle/pipeline-decompilation.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-DEC-01` | exact trace and display trace | `scobelix/simplify.py` — `simplify_trace()`, `_simplify_trace()` ; `scobelix/whiles.py` — `make_whiles()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/function.py` — `Function.__init__()` |
| `FR-DEC-02` | independence from `PYTHONHASHSEED` | `scobelix/core/variants.py` — `extract_variables()`, `possibilities()`, `replace_dict()` ; `scobelix/sparser.py` — `find_stores()` ; `scobelix/contract.py` — `Contract.make_asts()` ; `scobelix/core/algebra.py` — `_max_op()` |
| `FR-DEC-03` | hexadecimal string or bytes, `0x`/`0X` prefix, whitespace ignored, empty code | `scobelix/loader.py` — `parse_hex_code()`, `Loader.load_binary()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-DEC-04` | rejection of an invalid input with the reason | `scobelix/loader.py` — `InvalidBytecode`, `parse_hex_code()` |
| `FR-DEC-05` | metadata trailer excluded from the disassembly, complete bytecode kept | `scobelix/utils/metadata.py` — `parse_metadata()`, `_cbor_decode()` ; `scobelix/loader.py` — `Loader.load_binary()`, `Loader.bytecode` ; `scobelix/decompiler.py` — `Decompilation` |
| `FR-DEC-06` | known opcode or `UNKNOWN` | `scobelix/loader.py` — `Loader.load_binary()` ; `scobelix/utils/opcode_dict.py` — `opcode_dict` |
| `FR-DEC-07` | opcode set up to Cancun | `scobelix/utils/opcode_dict.py` — `opcode_dict` |
| `FR-DEC-08` | immediate read from the complete bytecode, padded with zeros | `scobelix/loader.py` — `Loader.load_binary()` |
| `FR-DEC-09` | positions, `jumpdest`, `jumpdest` of the trailer | `scobelix/loader.py` — `Loader.load_binary()`, `Loader.trailer_jump_dests` |
| `FR-DEC-10` | integer immediates in the trace | `scobelix/loader.py` — `Loader.load_binary()` ; `scobelix/prettify.py` — `pretty_num()` |
| `FR-DEC-11` | disassembly format, code before the trailer | `scobelix/loader.py` — `Loader.disasm()` |
| `FR-DEC-12` | light pass and entry points | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.run()`, `LOADER_TIMEOUT` ; `scobelix/vm.py` — `VM.handle_jumps()` |
| `FR-DEC-13` | forms of the selector and of the tests | `scobelix/dispatcher.py` — `is_selector_expr()`, `selector_test()` ; `scobelix/vm.py` — `VM.handle_jumps()` |
| `FR-DEC-14` | binary search comparisons | `scobelix/dispatcher.py` — `is_selector_range_test()`, `_Walker.walk()` |
| `FR-DEC-15` | boundary of the dispatcher, irregular exit | `scobelix/dispatcher.py` — `_Walker.walk()`, `callvalue_test()`, `is_plain_revert()`, `Dispatcher.regular` |
| `FR-DEC-16` | classification of the exits | `scobelix/dispatcher.py` — `_Walker.exit()`, `_Walker.cds_branch()`, `calldatasize_test()`, `_intersect()` |
| `FR-DEC-17` | choice of the fallback and receive functions | `scobelix/dispatcher.py` — `analyse()`, `canonical()`, `Exit.code` |
| `FR-DEC-18` | inconsistent exits → whole code | `scobelix/dispatcher.py` — `analyse()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-DEC-19` | duplicated selectors | `scobelix/dispatcher.py` — `analyse()` |
| `FR-DEC-20` | marking by the lifted value test | `scobelix/dispatcher.py` — `_Walker.walk()`, `analyse()` (`guarded()`), `Dispatcher.callvalue_guarded_keys()` ; `scobelix/loader.py` — `Loader.callvalue_guarded_functions()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-DEC-21` | no dispatch → single fallback function | `scobelix/dispatcher.py` — `analyse()`, `routes_selectors()`, `no_dispatch_summary()`, `is_plain_revert()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-DEC-22` | discovery exception → `Loader issue.` | `scobelix/loader.py` — `Loader.run()` |
| `FR-DEC-23` | keys and starting point | `scobelix/loader.py` — `Loader.add_func()` ; `scobelix/dispatcher.py` — `Entry.key`, `FALLBACK`, `RECEIVE` ; `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/vm.py` — `VM.run()` |
| `FR-DEC-24` | memory at the starting point | `scobelix/dispatcher.py` — `_Walker.walk()`, `memory_seed()` ; `scobelix/loader.py` — `Loader.add_func()`, `Loader.memory_seed()` ; `scobelix/vm.py` — `VM.run()` |
| `FR-DEC-25` | dispatcher summary and naming | `scobelix/dispatcher.py` — `Dispatcher.to_dict()`, `no_dispatch_summary()` ; `scobelix/loader.py` — `Loader.run()` ; `scobelix/utils/signatures.py` — `make_abi()`, `get_func_name()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-DEC-26` | breadth-first exploration, identity position/height/destinations | `scobelix/vm.py` — `Node.__init__()`, `VM.expand_trace()` |
| `FR-DEC-27` | jump destinations in the stack | `scobelix/stack.py` — `Stack.jump_dests()` |
| `FR-DEC-28` | 20 × 200 iterations | `scobelix/vm.py` — `VM.run()` |
| `FR-DEC-29` | stop on time or node budget, at the end of an iteration | `scobelix/vm.py` — `should_quit()` in `VM.run()`, `MAX_NODE_COUNT` |
| `FR-DEC-30` | warning and `decompilation didn't finish` nodes | `scobelix/vm.py` — `VM.run()`, `Node.make_trace()` |
| `FR-DEC-31` | progress at most every 2 s | `scobelix/vm.py` — `VM.run()` |
| `FR-DEC-32` | concrete evaluation of a conditional jump | `scobelix/vm.py` — `VM.handle_jumps()` ; `scobelix/core/arithmetic.py` — `eval_bool()` |
| `FR-DEC-33` | undecidable condition → `if` | `scobelix/vm.py` — `VM.handle_jumps()` |
| `FR-DEC-34` | pruning → `undefined` `branch pruned` | `scobelix/vm.py` — `VM.handle_jumps()`, `VM.__init__()` |
| `FR-DEC-35` | computed jumps, outside the code or to a non-`jumpdest` | `scobelix/vm.py` — `VM._run()` |
| `FR-DEC-36` | path leaving the disassembled code | `scobelix/vm.py` — `VM._run()`, `VM._past_code()` ; `scobelix/loader.py` — `Loader.runs_into_trailer()` |
| `FR-DEC-37` | empty stack → `undefined` `stack underflow` | `scobelix/stack.py` — `StackUnderflow`, `Stack.pop()`, `Stack.dup()`, `Stack.swap()` ; `scobelix/vm.py` — `VM._run()` |
| `FR-DEC-38` | unmodeled instruction → `undefined` | `scobelix/vm.py` — `VM.apply_stack()`, `VM._run()` ; `scobelix/utils/opcode_dict.py` — `stack_diffs` |
| `FR-DEC-39` | loop = identity already present in an ancestor, non-empty stack of the same height | `scobelix/vm.py` — `VM.replace_loops()` |
| `FR-DEC-40` | identifiers of the loop variables | `scobelix/stack.py` — `fold_stacks()` ; `scobelix/vm.py` — `loop_var_depth()` |
| `FR-DEC-41` | `label` and `goto` nodes | `scobelix/vm.py` — `VM.continue_loops()`, `Node.set_label()`, `Node.make_trace()` |
| `FR-DEC-42` | widening of the loop variables | `scobelix/vm.py` — `VM.continue_loops()` |
| `FR-DEC-43` | reduction modulo 2^256, concrete evaluation, division by zero | `scobelix/stack.py` — `Stack.simplify()` ; `scobelix/core/arithmetic.py` — `eval()`, `addmod()`, `mulmod()` |
| `FR-DEC-44` | symbolic normalization | `scobelix/core/algebra.py` — `add_op()`, `mul_op()`, `sub_op()`, `_word()` ; `scobelix/stack.py` — `Stack._simplify()` |
| `FR-DEC-45` | `addmod` and `mulmod` nodes | `scobelix/vm.py` — `VM.apply_stack()` ; `scobelix/core/arithmetic.py` — `addmod()`, `mulmod()` |
| `FR-DEC-46` | shifts and `byte` | `scobelix/vm.py` — `VM.apply_stack()` ; `scobelix/core/arithmetic.py` — `shl()`, `shr()`, `sar()`, `byte_op()` |
| `FR-DEC-47` | `not`, `iszero`, comparisons | `scobelix/vm.py` — `VM.apply_stack()` ; `scobelix/stack.py` — `Stack.cleanup()` |
| `FR-DEC-48` | `mstore`, `mload`, `mcopy` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-49` | `mstore8` on one byte | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-50` | `calldataload`, `calldatacopy`, `returndatacopy`, `extcodecopy` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-51` | `codecopy` | `scobelix/vm.py` — `VM.apply_stack()`, `MAX_CONCRETE_CODECOPY` |
| `FR-DEC-52` | integer conversion limit raised | `scobelix/vm.py` — module level ; `scobelix/utils/helpers.py` — `allow_int_digits()` |
| `FR-DEC-53` | concrete `codesize` and `pc` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-54` | `sha3` → variable `_<N>` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-55` | `log0`–`log4` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-56` | `sload`, `sstore`, `tload`, `tstore` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-57` | snapshots of the state reads | `scobelix/vm.py` — `VM.snapshot()`, `VM.apply_stack()`, `VM.handle_call()` ; `scobelix/simplify.py` — `cleanup_vars()`, `replace_var()` |
| `FR-DEC-58` | states changed by a line | `scobelix/core/effects.py` — `_LINE_EFFECTS`, `changes()`, `trace_changes()`, `kinds()`, `_HEADS`, `RESULT_ATOMS`, `clobbers()` |
| `FR-DEC-59` | disjoint storage writes and reads | `scobelix/core/effects.py` — `clobbers()`, `_store_fields()`, `storage_slots()`, `_disjoint_fields()`, `disjoint_slots()`, `_hash_based()` |
| `FR-DEC-60` | environment atoms, balances, code, `blockhash`, `msize` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-61` | `call` and `staticcall` | `scobelix/vm.py` — `VM.handle_call()`, `call_payload()` |
| `FR-DEC-62` | return area min(L, `returndatasize`), whole copy under control | `scobelix/call_output.py` — `output_write()`, `resolve_call_outputs()`, `_sink()`, `_size_at_least()` ; `scobelix/vm.py` — `VM.handle_call()`, `VM.apply_stack()` ; `scobelix/simplify.py` — `_simplify_trace()` |
| `FR-DEC-63` | `delegatecall` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-64` | `callcode` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-65` | `create` and `create2` | `scobelix/vm.py` — `VM.apply_stack()` |
| `FR-DEC-66` | precompiles | `scobelix/vm.py` — `VM.handle_call()` ; `scobelix/utils/helpers.py` — `precompiled`, `precompiled_var_names` ; `scobelix/core/algebra.py` — `safe_le_op()` |
| `FR-DEC-67` | terminal instructions | `scobelix/vm.py` — `VM.handle_jumps()` |
| `FR-DEC-68` | `--verbose` and `--explain` diagnostic lines | `scobelix/vm.py` — `VM.apply_stack()`, `VM.handle_jumps()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` (`dec()`) |
| `FR-DEC-69` | `label` → `while` conversion | `scobelix/whiles.py` — `make()`, `to_while()`, `replace_vars()` |
| `FR-DEC-70` | rejection guard → `require` carrying the line | `scobelix/whiles.py` — `to_while()`, `is_revert()` |
| `FR-DEC-71` | `goto` → `continue` | `scobelix/whiles.py` — `make()` |
| `FR-DEC-72` | non-convertible label kept | `scobelix/whiles.py` — `make()`, `to_while()` |
| `FR-DEC-73` | removal of residual `jumpdest` | `scobelix/whiles.py` — `make_whiles()` |
| `FR-DEC-74` | structuring without its own bound | `scobelix/whiles.py` — `make_whiles()` ; `scobelix/decompiler.py` — `FUNCTION_TIMEOUT`, `dec()` |
| `FR-DEC-75` | fixed point, 40 passes or 20 beyond 2,000 lines | `scobelix/simplify.py` — `_simplify_trace()`, `LARGE_TRACE_THRESHOLD`, `MAX_SIMPLIFY_PASSES_LARGE` |
| `FR-DEC-76` | time limit of the simplification | `scobelix/simplify.py` — `simplify_trace()`, `_out_of_time()`, `_deadline`, `cleanup_mems()`, `replace_mem()`, `cleanup_vars()` ; `scobelix/decompiler.py` — `simplification_deadline()`, `SIMPLIFY_RESERVE`, `WHILES_TIMEOUT` |
| `FR-DEC-77` | function marked `time_limited` | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/function.py` — `Function.time_limited`, `Function.serialize()` |
| `FR-DEC-78` | progress every 5 passes | `scobelix/simplify.py` — `_simplify_trace()` |
| `FR-DEC-79` | order of the passes | `scobelix/simplify.py` — `_simplify_trace()` ; `scobelix/postprocess.py` — `cleanup_mul_1()` |
| `FR-DEC-80` | expression simplification cached | `scobelix/simplify.py` — `simplify_exp()`, `_simplify_exp()` ; `scobelix/utils/helpers.py` — `cached()` |
| `FR-DEC-81` | elimination of the variables | `scobelix/simplify.py` — `cleanup_vars()`, `replace_var()`, `_kept_in_memory()`, `_rebinds()`, `affects()` |
| `FR-DEC-82` | memory cleanup, skipped beyond 2,000 lines | `scobelix/simplify.py` — `cleanup_mems()`, `replace_mem()`, `trace_uses_mem()`, `MAX_MEM_CLEANUP_TRACE_LEN` |
| `FR-DEC-83` | splitting of the writes into fields, order of the writes | `scobelix/core/memloc.py` — `split_setmem()`, `split_store()`, `split_or()`, `order_field_stores()`, `slot_reads()`, `may_alias()` |
| `FR-DEC-84` | snapshots reduced to the fields used | `scobelix/simplify.py` — `narrow_snapshots()`, `_fields_used()` |
| `FR-DEC-85` | cleanup of the conditions | `scobelix/simplify.py` — `cleanup_conds()` |
| `FR-DEC-86` | replacement of `msize` | `scobelix/simplify.py` — `cleanup_msize()` |
| `FR-DEC-87` | memory write loops, exact closed forms, storage index | `scobelix/simplify.py` — `loop_to_setmem()`, `_loop_to_setmem()`, `loop_to_setmem_from_storage()`, `parse_counters()`, `_linear_step()`, `_loop_invariant()`, `propagate_storage_in_loops()`, `propagate_storage_in_loop()` |
| `FR-DEC-88` | final post-processing, exact trace and display trace | `scobelix/simplify.py` — `_simplify_trace()`, `_final_cleanup()`, `_shown_field()` ; `scobelix/core/algebra.py` — `max_to_add()` ; `scobelix/rewriter.py` — `postprocess_exp()`, `postprocess_trace()`, `rewrite_string_stores()` |
| `FR-DEC-89` | readable renaming and `_msize` | `scobelix/simplify.py` — `readability()`, `replace_while_var()` ; `scobelix/prettify.py` — `prettify()` |
| `FR-DEC-90` | rejection brought back into the true branch | `scobelix/simplify.py` — `readability()` |
| `FR-DEC-91` | heuristics without reporting, display trace only | `scobelix/simplify.py` — `_simplify_trace()` ; `scobelix/rewriter.py` (module docstring) |
| `FR-DEC-92` | `if` on length modulo 32 → true branch | `scobelix/rewriter.py` — `postprocess_trace()` |
| `FR-DEC-93` | strings in storage, short cases masked | `scobelix/rewriter.py` — `postprocess_trace()` |
| `FR-DEC-94` | length write + two loops → array in storage | `scobelix/rewriter.py` — `rewrite_string_stores()` |
| `FR-DEC-95` | sign of a sum by variants | `scobelix/core/algebra.py` — `add_ge_zero()`, `ge_zero()` ; `scobelix/core/variants.py` — `variants()`, `candidate_values()`, `possibilities()`, `replace_dict()` |
| `FR-DEC-96` | unfolding into paths then merging | `scobelix/folder.py` — `fold()`, `as_paths()`, `meta_fold_paths()`, `fold_aux()` |
| `FR-DEC-97` | terminal instructions | `scobelix/folder.py` — `TERMINATING` |
| `FR-DEC-98` | folding reserved for the text view | `scobelix/contract.py` — `Contract.make_ast()` ; `scobelix/function.py` — `Function.serialize()`, `Function.orig_trace` |
| `FR-DEC-99` | folding failure → `folder failed in a function.` | `scobelix/folder.py` — `fold()` |
| `FR-DEC-100` | instruction forms and `undefined` messages | `scobelix/vm.py` — `VM.apply_stack()`, `VM.handle_jumps()`, `VM.handle_call()`, `VM._run()`, `VM._past_code()`, `Node.make_trace()` ; `scobelix/whiles.py` — `make()`, `to_while()` ; `scobelix/simplify.py` — `narrow_snapshots()`, `readability()` |
| `FR-DEC-101` | expression forms | `scobelix/vm.py` — `VM.apply_stack()`, `mem_load()` ; `scobelix/call_output.py` — `output_write()` ; `scobelix/sparser.py` — `repl_stor()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-DEC-102` | exact width of the byte sequences | `scobelix/core/memloc.py` — `self_width()`, `part_width()`, `with_width()`, `slice_exp()` ; `scobelix/simplify.py` — `simplify_blob()`, `simplify_part()`, `_merge_parts()`, `_is_zero_blob()` |
| `FR-DEC-103` | semantics of `mask_shl` | `scobelix/core/algebra.py` — `mask_op()`, `apply_mask()` ; `OPCODES.md` |
| `FR-DEC-104` | `range` span (start, length) in bytes | `scobelix/vm.py` — `mem_load()` ; `scobelix/call_output.py` — `output_write()` |
| `FR-DEC-105` | result atoms and variables | `scobelix/vm.py` — `VM.handle_call()`, `VM.apply_stack()` ; `scobelix/core/effects.py` — `RESULT_ATOMS`, `_RESULT_VARS` |
| `FR-DEC-106` | meaning of a time-dependent value | `scobelix/core/effects.py` (module docstring) ; `scobelix/vm.py` — `VM.snapshot()` ; `scobelix/simplify.py` — `cleanup_vars()`, `trace_affects()` |
| `FR-DEC-107` | integer convention | `scobelix/stack.py` — `Stack.simplify()` ; `scobelix/simplify.py` — `_simplify_exp()` ; `scobelix/core/arithmetic.py` — `to_real_int()` ; `scobelix/core/algebra.py` — `_word()` |
| `FR-DEC-108` | serialization into lists, residual nodes as text | `scobelix/function.py` — `Function.serialize()` ; `scobelix/vm.py` — `Node.__str__()` |

### Reconstruction of functions, parameters and storage structure (`FR-STOR`)

Detailed requirements in [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md), functional statements in [../specification-fonctionnelle/reconstruction-fonctions-stockage.md](../specification-fonctionnelle/reconstruction-fonctions-stockage.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-STOR-01` | non-payable by a `callvalue` test at the head, or by the lifted test of the dispatcher | `scobelix/function.py` — `Function.analyse()`, `_memory_seed_length()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-STOR-02` | read-only by textual search | `scobelix/function.py` — `Function.analyse()`, `STATE_CHANGING_OPS` |
| `FR-STOR-03` | constant | `scobelix/function.py` — `Function.analyse()`, `is_constant()`, `PURE_OPS` |
| `FR-STOR-04` | getter | `scobelix/function.py` — `Function.analyse()` |
| `FR-STOR-05` | string getter, copy folded in the display trace | `scobelix/function.py` — `Function.find_string_getter()`, `fold_string_copies()`, `STRING_COPY_RETURN` |
| `FR-STOR-06` | regular function | `scobelix/function.py` — `Function.__init__()` |
| `FR-STOR-07` | display order | `scobelix/function.py` — `Function.priority()`, `Function.ast_length()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-STOR-08` | known signature → offsets 4 + 32k | `scobelix/function.py` — `Function.make_params()` |
| `FR-STOR-09` | inference on the exact trace, sources in order of strength | `scobelix/function.py` — `Function.make_params()`, `infer_params()` |
| `FR-STOR-10` | decoder checks = rejection guards without head data | `scobelix/function.py` — `_prologue_conditions()`, `_revert_condition()`, `BARE_REVERT` |
| `FR-STOR-11` | number of head words, unread words as `uint256` | `scobelix/function.py` — `infer_params()`, `MAX_HEAD_WORDS` |
| `FR-STOR-12` | type validation checks | `scobelix/function.py` — `_validator()`, `_cleaned_type()`, `_uint_type()`, `_indexes_storage()` |
| `FR-STOR-13` | dynamic parameters by the decoder bounds | `scobelix/function.py` — `_dynamic_check()`, `WORD_MAX` |
| `FR-STOR-14` | hints from usage | `scobelix/function.py` — `infer_params()` (`f()`, `narrower()`) |
| `FR-STOR-15` | unaligned offset → warning and no parameter | `scobelix/function.py` — `infer_params()` |
| `FR-STOR-16` | order of choice of the type | `scobelix/function.py` — `infer_params()`, `has_validators()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/core/masks.py` — `mask_to_type()` |
| `FR-STOR-17` | names `_param1`, `_param2`… | `scobelix/function.py` — `infer_params()` |
| `FR-STOR-18` | name completed for an unresolved selector | `scobelix/function.py` — `Function.make_names()` |
| `FR-STOR-19` | redundant masks removed, reads replaced by `param` | `scobelix/function.py` — `Function.cleanup_masks()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-STOR-20` | collection of all accesses, order of first appearance, single reconstruction | `scobelix/sparser.py` — `rewrite_functions()`, `find_stores()`, `_find_stores()` |
| `FR-STOR-21` | constants close to a keccak hash, table of the mappings | `scobelix/sparser.py` — `rainbow_sha3()`, `_keccak_slots()`, `KECCAK_SLOTS`, `KECCAK_SPAN`, `sha3_loc_table`, `sha3_loc_values` |
| `FR-STOR-22` | `loc`, `map`, `array` and their nestings | `scobelix/sparser.py` — `_sparser()` |
| `FR-STOR-23` | added constant → field shifted by 256 × N bits | `scobelix/sparser.py` — `_sparser()` |
| `FR-STOR-24` | constant location also the base of an array → `length` | `scobelix/sparser.py` — `_sparser()` |
| `FR-STOR-25` | `stor` form, rewriting of the traces, unresolved accesses | `scobelix/sparser.py` — `_sparser()`, `repl_stor()` |
| `FR-STOR-26` | grouping by location, no definition without a whole base | `scobelix/sparser.py` — `rewrite_functions()`, `get_loc()` |
| `FR-STOR-27` | at most one definition for a non-simple location, element type | `scobelix/sparser.py` — `rewrite_functions()`, `get_type()` |
| `FR-STOR-28` | location with simple accesses → one masked definition per field | `scobelix/sparser.py` — `rewrite_functions()` |
| `FR-STOR-29` | definitions sorted by location | `scobelix/sparser.py` — `rewrite_functions()` |
| `FR-STOR-30` | name taken from the getter | `scobelix/sparser.py` — `find_storage_names()`, `_name_composite()` |
| `FR-STOR-31` | scope of the naming, length and boolean getters, reset per contract | `scobelix/sparser.py` — `replace_names_in_assoc()`, `replace_names_in_assoc_bool()`, `_name_composite()`, `used_locs`, `rewrite_functions()` |
| `FR-STOR-32` | names `stor<N>` and `stor<HEX>` | `scobelix/sparser.py` — `rewrite_functions()` ; `scobelix/contract.py` — `Contract.make_ast()` |
| `FR-STOR-33` | exclusion one by one, warning | `scobelix/sparser.py` — `_sparser_resilient()`, `_find_unresolvable_storage()` |
| `FR-STOR-34` | global failure → `{}`, traces not renamed | `scobelix/sparser.py` — `_sparser_resilient()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-STOR-35` | writes as assignments, remaining locations named | `scobelix/contract.py` — `Contract.make_ast()` |
| `FR-STOR-36` | conversion or field removed if uniform across all the functions | `scobelix/contract.py` — `Contract.make_asts()` |
| `FR-STOR-37` | same name for two locations → logged error | `scobelix/contract.py` — `Contract.make_asts()` |
| `FR-STOR-38` | four constants, raw integer immediates | `scobelix/utils/proxy_detect.py` — `KNOWN_PROXY_SLOTS`, `detect_proxy_slots()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-STOR-39` | deduplication and content of the hint | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` |
| `FR-STOR-40` | purely indicative | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` |
| `FR-STOR-41` | constants, fully uppercase names last | `scobelix/contract.py` — `Contract.postprocess()` |

### Signature resolution and regeneration of the local database (`FR-SIG`)

Detailed requirements in [resolution-signatures.md](resolution-signatures.md), functional statements in [../specification-fonctionnelle/resolution-signatures.md](../specification-fonctionnelle/resolution-signatures.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-SIG-01` | four local sources by decreasing trust, absent source reported | `scobelix/utils/sigdb.py` — `default_sources()`, `_SOURCE_PRIORITY`, `_fill()` ; `scobelix/utils/supplement.py` — `LOCAL_SIGS` |
| `FR-SIG-02` | keccak verification of each entry | `scobelix/utils/sigdb.py` — `_make_entry()`, `keccak256()`, `_read_curated()`, `_read_dump()`, `_read_selector_table()` |
| `FR-SIG-03` | rejections counted by source and by reason | `scobelix/utils/sigdb.py` — `_make_entry()`, `_parse_params()`, `_key_int()`, `_fill()`, `build()` |
| `FR-SIG-04` | namespaces, untyped signatures, full topic0, libraries | `scobelix/utils/sigdb.py` — `_make_entry()`, `_read_dump()`, `_row()`, `_SCHEMA_SQL` |
| `FR-SIG-05` | candidates, merging and ranking | `scobelix/utils/sigdb.py` — `_merge()`, `_fill()` |
| `FR-SIG-06` | parameter names and generic names | `scobelix/utils/sigdb.py` — `_representative()`, `_NAMES_PRIORITY`, `_is_generic()`, `_GENERIC_NAME`, `_row()` |
| `FR-SIG-07` | return types and mutability | `scobelix/utils/sigdb.py` — `_mutability()`, `_make_entry()`, `_representative()` |
| `FR-SIG-08` | internal table part of the system | `scobelix/utils/supplement.py` — `LOCAL_SIGS` |
| `FR-SIG-09` | file `sigdb-<schéma>-<empreinte>.sqlite`, built at the first lookup | `scobelix/utils/sigdb.py` — `SCHEMA_VERSION`, `data_hash()`, `_file_name()`, `default_path()`, `_default_locations()`, `get_default()` ; `scobelix/utils/helpers.py` — `cache_dir()` |
| `FR-SIG-10` | INFO logging of the construction | `scobelix/utils/sigdb.py` — `_open_default()`, `build()` |
| `FR-SIG-11` | atomic construction under lock, stale temporary files | `scobelix/utils/sigdb.py` — `build()`, `ensure_built()`, `_exclusive_lock()`, `_remove_stale_temporaries()` |
| `FR-SIG-12` | complete database, metadata | `scobelix/utils/sigdb.py` — `_is_complete()`, `build()`, `SigDB.stats()` |
| `FR-SIG-13` | immutable read-only, connection per process, memory of the lookups | `scobelix/utils/sigdb.py` — `_connect_ro()`, `SigDB._query()`, `SigDB._cached()` |
| `FR-SIG-14` | `SCOBELIX_SIGDB` | `scobelix/utils/sigdb.py` — `ENV_PATH`, `default_path()`, `_default_locations()`, `ensure_built()` |
| `FR-SIG-15` | refusal to replace what is not a signature database | `scobelix/utils/sigdb.py` — `ensure_built()`, `_check_replaceable()`, `_has_meta_table()`, `_SQLITE_HEADER` |
| `FR-SIG-16` | fallback to a private temporary directory | `scobelix/utils/sigdb.py` — `_default_locations()`, `_private_temp_dir()` |
| `FR-SIG-17` | environment error, next location | `scobelix/utils/sigdb.py` — `_open_default()` |
| `FR-SIG-18` | data error, no other location | `scobelix/utils/sigdb.py` — `_open_default()`, `build()` |
| `FR-SIG-19` | database unavailable, no candidate, decompilation without names | `scobelix/utils/sigdb.py` — `get_default()`, `lookup_function()`, `lookup_event()`, `lookup_error()` ; `scobelix/utils/supplement.py` — `fetch_sig()` |
| `FR-SIG-20` | forms and width of the keys | `scobelix/utils/sigdb.py` — `_key_int()` ; `scobelix/utils/supplement.py` — `fetch_sig()` ; `scobelix/utils/signatures.py` — `find_sig_name()` |
| `FR-SIG-21` | partitioned function lookup | `scobelix/utils/sigdb.py` — `SigDB.lookup_function()` |
| `FR-SIG-22` | error lookup and signatures of other kinds | `scobelix/utils/sigdb.py` — `SigDB.lookup_error()`, `SigDB._event_prefix_rows()` |
| `FR-SIG-23` | event lookup by full topic0 | `scobelix/utils/sigdb.py` — `SigDB.lookup_event()` |
| `FR-SIG-24` | filter by types | `scobelix/utils/sigdb.py` — `SigDB._filter_types()`, `_canonical_type_string()`, `signature_types()` |
| `FR-SIG-25` | content of the candidates, independent copies | `scobelix/utils/sigdb.py` — `SigDB._candidate()`, `_decode_inputs()`, `_hex()` |
| `FR-SIG-26` | resolved selector → displayed name and ABI name | `scobelix/loader.py` — `Loader.add_func()`, `Loader.run()` ; `scobelix/utils/signatures.py` — `make_abi()`, `fix_input_names()`, `get_func_name()`, `get_abi_name()` ; `scobelix/utils/supplement.py` — `fetch_sig()` |
| `FR-SIG-27` | selector without a candidate → `unknown<sélecteur>` | `scobelix/utils/signatures.py` — `make_abi()` ; `scobelix/function.py` — `Function.make_names()` |
| `FR-SIG-28` | `_fallback` and `_receive` followed by `(?)` | `scobelix/dispatcher.py` — `FALLBACK`, `RECEIVE` ; `scobelix/loader.py` — `Loader.run()` ; `scobelix/utils/signatures.py` — `make_abi()`, `get_func_name()` |
| `FR-SIG-29` | lookup limited to selector positions, name format | `scobelix/prettify.py` — `try_fname()`, `pretty_num()` ; `scobelix/utils/signatures.py` — `find_sig_name()` |
| `FR-SIG-30` | comparisons with the call data selector | `scobelix/prettify.py` — `pretty_selector_operand()`, `is_selector_exp()`, `prettify()` ; `scobelix/dispatcher.py` — `is_selector_expr()` |
| `FR-SIG-31` | word heads and return data on 4 bytes | `scobelix/prettify.py` — `pretty_selector_operand()`, `is_word_head_exp()` |
| `FR-SIG-32` | selector of an external call | `scobelix/prettify.py` — `pretty_line()`, `split_payload()`, `pretty_fname()`, `try_fname()` |
| `FR-SIG-33` | rejection data | `scobelix/prettify.py` — `pretty_line()`, `payload_selector()`, `pretty_memory()`, `try_fname()` ; `scobelix/utils/signatures.py` — `find_sig_name()` |
| `FR-SIG-34` | memory writes and block heads | `scobelix/prettify.py` — `prettify()`, `selector_value()`, `pretty_memory()`, `payload_selector()` |
| `FR-SIG-35` | topic0 of a log | `scobelix/prettify.py` — `pretty_line()`, `pretty_fname()` ; `scobelix/utils/signatures.py` — `find_sig_name()` |
| `FR-SIG-36` | no directory to walk → message, no write | `scobelix/tools/build_local_sigs.py` — `ABI_ROOTS`, `main()` |
| `FR-SIG-37` | recursive walk of the directories of `SCOBELIX_ABI_ROOTS` | `scobelix/tools/build_local_sigs.py` — `ABI_ROOTS`, `main()` |
| `FR-SIG-38` | nonexistent directory → warning on standard output | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-SIG-39` | deduplication by resolved path, lexicographic order | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-SIG-40` | extraction of the signatures, silence on non-conformities | `scobelix/tools/build_local_sigs.py` — `load_abi()`, `abi_functions()`, `walk_misc_signatures()`, `signature()` |
| `FR-SIG-41` | first occurrence of a signature, `param<k>` names otherwise | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-SIG-42` | selector computed locally | `scobelix/tools/build_local_sigs.py` — `compute_selector()` |
| `FR-SIG-43` | first signature per selector, collisions counted | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-SIG-44` | complete write to `SCOBELIX_SIGS_OUT`, directories created | `scobelix/tools/build_local_sigs.py` — `OUT_PATH`, `main()` |
| `FR-SIG-45` | summary message | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-SIG-46` | regenerated file taken into account by the next database | `scobelix/utils/sigdb.py` — `LOCAL_SIGS_PATH`, `default_sources()`, `data_hash()` ; `scobelix/tools/build_local_sigs.py` — `OUT_PATH` |

### Outputs produced by Scobelix (`FR-SOR`)

Detailed requirements in [sorties.md](sorties.md), functional statements in [../specification-fonctionnelle/sorties.md](../specification-fonctionnelle/sorties.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-SOR-01` | one main output per input on standard output, error output for log, verification, validation and invalid input | `scobelix/__main__.py` — `print_decompilation()`, `_print_verification()`, `main()` |
| `FR-SOR-02` | text / AST / payload consistency | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-03` | first line `# Palkeoramix decompiler. ` | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-04` | proxy slots block | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-05` | failed functions block | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-06` | empty line, constants, storage, getters, regular functions | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/function.py` — `Function._print()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-SOR-07` | storage block and type syntax | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/prettify.py` — `pretty_type()` |
| `FR-SOR-08` | `Regular functions` separator | `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-09` | comment of a function whose simplification was stopped | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/function.py` — `Function.time_limited` |
| `FR-SOR-10` | empty bytecode or reduced to its metadata → `# No code found for this contract.` | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.load_binary()` |
| `FR-SOR-11` | `def <nom>[ payable]: <commentaire>` | `scobelix/function.py` — `Function._print()` |
| `FR-SOR-12` | indentation 2 then +4, empty body `  stop`, final `stop` hidden | `scobelix/prettify.py` — `pprint_logic()` ; `scobelix/function.py` — `Function._print()` |
| `FR-SOR-13` | body rendered from the folded view | `scobelix/function.py` — `Function._print()` ; `scobelix/contract.py` — `Contract.make_ast()` |
| `FR-SOR-14` | `require`, and `if` for a failure that is not a bare rejection | `scobelix/prettify.py` — `pprint_logic()` |
| `FR-SOR-15` | `if`/`else`, `while`, `continue`, parallel assignment | `scobelix/prettify.py` — `pprint_logic()`, `pretty_line()` |
| `FR-SOR-16` | assignments, memory writes, transient storage | `scobelix/prettify.py` — `prettify()`, `pretty_line()` |
| `FR-SOR-17` | storage writes and abbreviated forms | `scobelix/prettify.py` — `pretty_line()` ; `scobelix/contract.py` — `Contract.make_ast()` |
| `FR-SOR-18` | `return` / `revert with`, bare `return` and `revert`, unresolved memory, named error | `scobelix/prettify.py` — `pretty_line()`, `pretty_memory()`, `try_fname()`, `payload_selector()` |
| `FR-SOR-19` | `Panic(<code>)` and labels | `scobelix/prettify.py` — `PANIC_SELECTOR`, `PANIC_CODES`, `pretty_line()` |
| `FR-SOR-20` | splitting of long returns | `scobelix/prettify.py` — `pretty_line()` |
| `FR-SOR-21` | interrupted decompilation | `scobelix/prettify.py` — `pretty_line()` |
| `FR-SOR-22` | event logs | `scobelix/prettify.py` — `pretty_line()`, `pretty_fname()` |
| `FR-SOR-23` | external calls | `scobelix/prettify.py` — `pretty_line()`, `pretty_gas()`, `split_payload()` |
| `FR-SOR-24` | `selfdestruct`, precompile, creations | `scobelix/prettify.py` — `pretty_line()` |
| `FR-SOR-25` | `--verbose` lines and residual label | `scobelix/prettify.py` — `pretty_line()` |
| `FR-SOR-26` | environment values | `scobelix/prettify.py` — `prettify()` |
| `FR-SOR-27` | infix operators, primes for signed, `2^256 - n`, call forms | `scobelix/prettify.py` — `prettify()` |
| `FR-SOR-28` | masks and type conversions, `Mask(…)`, `ceil32`/`floor32`, `int<N>` | `scobelix/prettify.py` — `prettify()` ; `scobelix/core/masks.py` — `mask_to_type()` |
| `FR-SOR-29` | data accesses | `scobelix/prettify.py` — `prettify()` ; `scobelix/utils/signatures.py` — `get_param_name()` |
| `FR-SOR-30` | storage accesses | `scobelix/prettify.py` — `pretty_stor()` |
| `FR-SOR-31` | readable names, residual `True`/`False` | `scobelix/prettify.py` — `prettify()` ; `scobelix/postprocess.py` — `cleanup_mul_1()` |
| `FR-SOR-32` | formatting of the integers by ordered rules | `scobelix/prettify.py` — `prettify()`, `pretty_num()` ; `scobelix/utils/helpers.py` — `pretty_bignum()` |
| `FR-SOR-33` | selector positions named or `0x%08x`, byte parts of visible width | `scobelix/prettify.py` — `pretty_selector_operand()`, `try_fname()`, `is_selector_exp()`, `is_word_head_exp()`, `prettify()` |
| `FR-SOR-34` | ANSI sequences always present | `scobelix/utils/helpers.py` — class `C`, `color()`, `clean_color()` ; `scobelix/prettify.py` — `prettify()`, `pretty_line()` |
| `FR-SOR-35` | six keys in order | `scobelix/contract.py` — `Contract.json()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` |
| `FR-SOR-36` | `problems` identifier → name | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.run()` |
| `FR-SOR-37` | `stor_defs` list of quadruples, `{}` on failure | `scobelix/sparser.py` — `rewrite_functions()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-SOR-38` | function object, keys and order, optional `time_limited` | `scobelix/function.py` — `Function.serialize()` |
| `FR-SOR-39` | `trace` of the display view, not folded, lists and texts | `scobelix/function.py` — `Function.__init__()`, `Function.serialize()` ; `scobelix/whiles.py` — `make_whiles()` ; `scobelix/simplify.py` — `simplify_trace()` ; `scobelix/contract.py` — `Contract.postprocess()` |
| `FR-SOR-40` | `params` with decimal keys | `scobelix/function.py` — `Function.serialize()` |
| `FR-SOR-41` | `proxy_hints` | `scobelix/utils/proxy_detect.py` — `detect_proxy_slots()` |
| `FR-SOR-42` | `metadata` | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/utils/metadata.py` — `parse_metadata()`, `Metadata.to_dict()` |
| `FR-SOR-43` | `dispatcher` | `scobelix/loader.py` — `Loader.run()` ; `scobelix/dispatcher.py` — `Dispatcher.to_dict()`, `no_dispatch_summary()` |
| `FR-SOR-44` | AST `{}` for an empty bytecode or a serialization failure | `scobelix/decompiler.py` — class `Decompilation`, `_decompile_with_loader()` |
| `FR-SOR-45` | `--json` indented by two spaces | `scobelix/__main__.py` — `print_decompilation()` |
| `FR-SOR-46` | single-line object, default separators, final line break | `scobelix/__main__.py` — `print_decompilation()` ; `tests/test_main_combined_json.py` |
| `FR-SOR-47` | `text` and `json` always present, in that order | `scobelix/__main__.py` — `print_decompilation()` |
| `FR-SOR-48` | Solidity keys, verification and validation, constant key set, `solgen_error` and `time_budget` last | `scobelix/__main__.py` — `print_decompilation()`, `_solgen_payload()` |
| `FR-SOR-49` | `solgen_functions` | `scobelix/solgen/v2.py` — `SolgenResult.functions_json()` |
| `FR-SOR-50` | `solgen_verification`, fallback object | `scobelix/__main__.py` — `_verification_json()`, `_verification_warnings()` ; `scobelix/solgen/v2.py` — `SolgenResult.verification_json()` ; `scobelix/solgen/tiers.py` — `Verification.to_json()` |
| `FR-SOR-51` | generic integration contract | `tests/test_main_combined_json.py` ; `scobelix/__main__.py` — `parse_args()` |
| `FR-SOR-64` | failure of the generation or validation in `--combined-json`: empty keys, `solgen_error`, trace logged | `scobelix/__main__.py` — `_solgen_payload()`, `_failure()`, `_no_verification()`, `_BudgetExhausted`, `SOLGEN_SKIPPED`, `SOLGEN_INTERRUPTED` |
| `FR-SOR-65` | `time_budget` key last under a global budget, bytecode without code included; what marks it exhausted | `scobelix/__main__.py` — `print_decompilation()`, `_time_budget_json()`, `_generate_under_budget()`, `_validate_under_budget()` ; `scobelix/decompiler.py` — class `TimeBudget`, `_decompile_with_loader()` |
| `FR-SOR-52` | generated code printed, extra line break; nothing on generation failure | `scobelix/__main__.py` — `print_decompilation()`, `_generate_under_budget()` |
| `FR-SOR-53` | verification summary on the error output | `scobelix/__main__.py` — `_print_verification()`, `_verification_warnings()` ; `scobelix/solgen/tiers.py` — `Verification` |
| `FR-SOR-54` | status, IR or budget line, and errors on the error output | `scobelix/__main__.py` — `print_decompilation()`, `_validate_under_budget()`, `VALIDATION_SKIPPED` ; `scobelix/solgen/validate.py` — `validate_solidity()`, `VIA_IR_ONLY` |
| `FR-SOR-55` | report keys, levels and statuses, `passed` | `scobelix/verify/report.py` — `VerificationReport.to_json()`, `VerificationReport.passed`, `LevelResult.to_dict()` ; `scobelix/verify/core.py` — `verify()` ; `scobelix/solgen/tiers.py` — `Verification.passed` |
| `FR-SOR-56` | per-function entries and verdicts | `scobelix/verify/report.py` — `FunctionReport.to_dict()`, `Verdict`, `derive_verdict()` |
| `FR-SOR-57` | environment and gas `INCONCLUSIVE`, L3 status | `scobelix/verify/report.py` — `derive_verdict()` ; `scobelix/verify/core.py` — `_level3()` ; `scobelix/verify/equiv.py` — `Differ._record()` |
| `FR-SOR-58` | counterexample | `scobelix/verify/report.py` — `counterexample_to_dict()`, `_call_to_dict()`, `_pre_to_dict()`, `_result_to_dict()` |
| `FR-SOR-59` | log format | `scobelix/__main__.py` — `main()` |
| `FR-SOR-60` | minimal INFO messages | `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/loader.py` — `Loader.load_addr()` ; `scobelix/utils/sigdb.py` — `_open_default()`, `build()` |
| `FR-SOR-61` | warnings (including those of the global budget) and function failure error | `scobelix/vm.py` — `VM.run()` ; `scobelix/simplify.py` — `simplify_trace()` ; `scobelix/sparser.py` — `_sparser_resilient()` ; `scobelix/utils/sigdb.py` — `_open_default()` ; `scobelix/decompiler.py` — `_decompile_with_loader()` ; `scobelix/__main__.py` — `_solgen_payload()`, `_generate_under_budget()` |
| `FR-SOR-62` | invalid input message | `scobelix/__main__.py` — `main()` ; `scobelix/loader.py` — `parse_hex_code()`, `InvalidBytecode` |
| `FR-SOR-63` | profile in pstats format | `scobelix/__main__.py` — `main()` |

### Parameterization specification of the Scobelix signature databases (`FR-PARAM`)

Detailed requirements in [parametrage-signatures.md](parametrage-signatures.md), functional statements in [../specification-parametrage/parametrage-signatures.md](../specification-parametrage/parametrage-signatures.md).

| Requirement | Subject | File — Function/element |
|---|---|---|
| `FR-PARAM-01` | selector, topic0 and form of the keys | `scobelix/utils/sigdb.py` — `function_selector()`, `event_topic()`, `_key_int()` ; `scobelix/tools/build_local_sigs.py` — `compute_selector()` |
| `FR-PARAM-02` | canonical signature, accepted types and aliases | `scobelix/utils/sigdb.py` — `_IDENTIFIER`, `_canonical_elementary()`, `_ELEMENTARY_ALIASES`, `_type_info()`, `_split_types()`, `_parse_params()`, `canonical_signature()` |
| `FR-PARAM-03` | schema of an entry | `scobelix/utils/sigdb.py` — `_make_entry()`, `_parse_params()` |
| `FR-PARAM-04` | JSON object from selectors to function entries | `scobelix/utils/sigdb.py` — `_read_selector_json()`, `_read_selector_table()`, `_make_entry()` |
| `FR-PARAM-05` | empty or synthetic names | `scobelix/utils/sigdb.py` — `_is_generic()`, `_representative()`, `_NAMES_PRIORITY` ; `scobelix/utils/signatures.py` — `fix_input_names()` ; `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-PARAM-06` | form produced by the tool, tolerant reading | `scobelix/tools/build_local_sigs.py` — `main()` ; `scobelix/utils/sigdb.py` — `_read_selector_json()` |
| `FR-PARAM-07` | JSON document valid as a whole, optional file | `scobelix/utils/sigdb.py` — `_fill()`, `_read_selector_json()`, `_open_default()` |
| `FR-PARAM-08` | key equal to the selector of the canonical signature | `scobelix/utils/sigdb.py` — `_make_entry()` |
| `FR-PARAM-09` | JSON object with an `abi` key | `scobelix/utils/sigdb.py` — `_read_curated()`, `data_hash()`, `_fill()` |
| `FR-PARAM-10` | nature of each entry | `scobelix/utils/sigdb.py` — `_read_curated()`, `_fill()` |
| `FR-PARAM-11` | return types, mutability, event flags | `scobelix/utils/sigdb.py` — `_mutability()`, `_make_entry()`, `_parse_params()` |
| `FR-PARAM-12` | ABI types required for an event or an error | `scobelix/utils/sigdb.py` — `_make_entry()` |
| `FR-PARAM-13` | xz archive of JSON Lines in UTF-8 | `scobelix/utils/sigdb.py` — `_read_dump()` |
| `FR-PARAM-14` | keys `selector` and `abi`, nature, events under the topic0 prefix | `scobelix/utils/sigdb.py` — `_read_dump()`, `_make_entry()` |
| `FR-PARAM-15` | optional `inputs`, fields used | `scobelix/utils/sigdb.py` — `_make_entry()` |
| `FR-PARAM-16` | invalid line ignored and counted | `scobelix/utils/sigdb.py` — `_fill()` |
| `FR-PARAM-17` | surrogates, invalid names, wrong hashes ignored | `scobelix/utils/sigdb.py` — `_read_dump()`, `_make_entry()` |
| `FR-PARAM-18` | uniqueness of the valid keys per namespace | `scobelix/utils/sigdb.py` — `_fill()`, `_row()`, `_SCHEMA_SQL` |
| `FR-PARAM-19` | complete and readable archive | `scobelix/utils/sigdb.py` — `_read_dump()`, `_fill()` |
| `FR-PARAM-20` | name `abi*.json`, at any depth | `scobelix/tools/build_local_sigs.py` — `main()` |
| `FR-PARAM-21` | JSON read as UTF-8, invalid bytes ignored, invalid file ignored | `scobelix/tools/build_local_sigs.py` — `load_abi()` |
| `FR-PARAM-22` | four forms of content | `scobelix/tools/build_local_sigs.py` — `load_abi()`, `main()` |
| `FR-PARAM-23` | named `function` entries, `inputs` optional, `type` and `components` | `scobelix/tools/build_local_sigs.py` — `abi_functions()`, `format_type()` |
| `FR-PARAM-24` | types accepted by the tool, array suffixes, flattened tuples | `scobelix/tools/build_local_sigs.py` — `is_supported_type()`, `format_type()` |
| `FR-PARAM-25` | an unaccepted type → function ignored | `scobelix/tools/build_local_sigs.py` — `abi_functions()` |
| `FR-PARAM-26` | recommended canonical types, rejection at construction | `scobelix/tools/build_local_sigs.py` — `is_supported_type()`, `signature()`, `compute_selector()` ; `scobelix/utils/sigdb.py` — `_make_entry()` |
| `FR-PARAM-27` | signatures recognized in the strings of form (d) | `scobelix/tools/build_local_sigs.py` — `parse_signature_string()`, `walk_misc_signatures()`, `main()` |
| `FR-PARAM-28` | supplied database built, schema and completion mark | `scobelix/utils/sigdb.py` — `ensure_built()`, `_is_complete()`, `_check_replaceable()`, `SigDB` |
| `FR-PARAM-29` | no other file at this location | `scobelix/utils/sigdb.py` — `_check_replaceable()`, `_has_meta_table()`, `_open_default()` |
| `FR-PARAM-30` | same schema as the local file, part of the system | `scobelix/utils/supplement.py` — `LOCAL_SIGS` ; `scobelix/utils/sigdb.py` — `default_sources()`, `_read_selector_table()` |

Navigation: [README.md](README.md) · [../README.md](../README.md)
