# Reconstruction of functions, parameters and storage structure

This document (prefix `STOR`) specifies the post-processing applied to the structured traces produced by the decompilation pipeline: the characterization of each function (payable, read-only, constant, getter, display order), the inference of its parameters, the reconstruction of the contract's storage structure (mappings, arrays, structures, masked fields, naming and slot-by-slot resilience), the unification of accesses across functions, the detection of standardized proxy slots and the list of the contract's constants.

The production of the traces is described in [pipeline-decompilation.md](pipeline-decompilation.md) (whose section 11 defines the node vocabulary used here, and whose section 1 defines the distinction between exact trace and display trace); the resolution of selectors into function and parameter names is in [resolution-signatures.md](resolution-signatures.md); the rendering of the results of this post-processing, in the text as well as in the JSON AST, is in [sorties.md](sorties.md), and their translation into Solidity state variables in [generation-solidity.md](generation-solidity.md). The overall sequence is in [architecture.md](architecture.md). See [README.md](../README.md) for the table of contents of the `docs/` directory.

Each requirement is identified by a code FR-STOR-NN. Unless stated otherwise ("SHOULD", "MAY", "MUST NOT"), a requirement is mandatory ("MUST").

## 1. Overview

The contract is decompiled into one function per selector, plus a fallback function and, where applicable, a receive function (see [pipeline-decompilation.md](pipeline-decompilation.md), section 3). Each function is first characterized in isolation: its traits (payable, read-only, constant, getter) are read from its display trace, and its parameters are inferred from its exact trace. The storage structure, by contrast, can only be deduced from the set of accesses of all the functions and is therefore reconstructed once for the whole contract, on the display traces. This post-processing modifies only the display traces: the exact trace of each function remains the one from the pipeline.

## 2. Characterization of a function

- **FR-STOR-01**: The system MUST consider a function as non-payable when the first instruction of its display trace that follows its initial memory writes (see [pipeline-decompilation.md](pipeline-decompilation.md), FR-DEC-24) is a test of the transferred value (`callvalue` or its negation) whose branch taken for a non-zero value begins with a rejection without data or with `invalid`; it MUST then remove this test from the display trace, which keeps its initial memory writes followed by the continuation branch. In the absence of such a test, the function is non-payable if the dispatcher analysis marked it as protected by a test of the transferred value hoisted above the dispatcher (FR-DEC-20), and payable in all other cases.
- **FR-STOR-02**: The system MUST consider a function as read-only if and only if its display trace contains no storage write (`store`) or transient storage write (`tstore`), nor `selfdestruct`, `call`, `delegatecall`, `callcode`, `create`, `create2` or `log`, the detection being performed by searching for these operators in the textual representation of the trace; a `staticcall` or a precompile call does not remove this property.
- **FR-STOR-03**: The system MUST consider as constant a read-only function whose display trace, after its initial memory writes (and after the removal of the test of FR-STOR-01), reduces to a single return of a constant value: an integer, or a pure operator (arithmetic, bits, comparisons, `mask_shl`, `bytes`, `data`, `arr`, `max`, `min`, `sha3`) applied to constants, without any read of storage, call data, memory or environment. The constant is represented by this return instruction, and its displayed value is the returned value.
- **FR-STOR-04**: The system MUST consider as a getter a non-constant, read-only function with a single return, whose returned value is either a storage read, possibly masked or converted to a boolean, or a sequence of storage reads all bearing on the same slot or on consecutive slots of the same base slot (structure), or a sequence of values read from the same hashed slot (structure in a mapping).
- **FR-STOR-05**: The system MUST recognize as a string getter a read-only function whose returns, of which there is at least one, all return the copy of one and the same storage string (an array whose length is the length of this string in storage), and associate with it the read of the whole string. In the display trace, a block that merely copies the string into memory and then returns it (directly, or in both branches of a test on its length) MUST be replaced by the return of this read, the other lines (checks, writes, calls) and the branches of the conditional statements being kept.
- **FR-STOR-06**: A function that is neither constant nor getter MUST be considered a regular function.
- **FR-STOR-07**: The system MUST order the display of regular functions by placing first those that contain a `selfdestruct`, then the others by increasing length of their rendered text.

## 3. Parameter inference

- **FR-STOR-08**: When the signature of the function is known with its parameter list (see [resolution-signatures.md](resolution-signatures.md)), the system MUST associate with the k-th parameter (k starting from 0) the call data offset 4 + 32 × k, with the type and name taken from the signature.
- **FR-STOR-09**: Otherwise, the system MUST deduce the parameters from the exact trace of the function, combining, from strongest to weakest, the following sources: the checks that the ABI decoder places at the head of the function (FR-STOR-10 to FR-STOR-13), then the use of each head word where it is read (FR-STOR-14). A head word is a call data word at offset 4 + 32 × j.
- **FR-STOR-10**: The decoder checks MUST be the conditions of the rejection-without-data guards that open the function, after its initial memory writes, taken in the order in which they are tested; the first instruction of another form stops this reading.
- **FR-STOR-11**: A check of the form "call data size − 4 less than 32 × k" (signed or unsigned comparison, 32 × k at most equal to 32 768) MUST set the number of head words to k; any head word that the function never reads then receives the type `uint256`, so that the parameters follow the ABI positions.
- **FR-STOR-12**: A type validation check of a head word P MUST give the type of this word according to the following table:

  | Rejection condition on P | Type |
  |---|---|
  | P ≠ P (unoptimized code, which also checks 256-bit types) | `uint256` |
  | P ≠ `bool(P)` | `bool` |
  | P ≠ its N low-order bits | `address` if N = 160, `uintN` if N is a multiple of 8 (other width: FR-STOR-16) |
  | P ≠ its N high-order bits (N multiple of 8) | `bytes<N/8>` |
  | P ≠ its sign extension from byte b | `int<8 × (b + 1)>` |
  | bits of P above bit N non-zero (via-IR chain, possibly negated twice) | `address` if N = 160, `uintN` otherwise |
  | P ≥ K, with 0 < K < 256 | `uint8` (enumeration), unless P is used to compute a storage slot (array index bound) |

  An inequality "P ≠ C" may also take the form of a non-zero difference between P and C. Any check of this table other than the one for enumerations signals ABI coder v2 (FR-STOR-16).
- **FR-STOR-13**: A bound check on the offset of a dynamic parameter (P > 2^64 − 1 or P > 2^32) MUST classify the word as an array (`array`); a check of its length against the call data size MUST refine it to `bytes` when the length counts bytes and leave it as `array` when it counts 32-byte words.
- **FR-STOR-14**: The system MUST also examine each read of a head word: a mask starting from bit 0 gives a width, the narrowest being retained; a mask of the N high-order bits (N multiple of 8) suggests `bytes<N/8>` and a sign extension suggests `intN`; a mask whose width is computed at run time, a right shift, a byte extraction or a left shift that only loses the bits leaving the word say nothing about the type (256 bits); a copy of the data of a dynamic parameter classifies the word as `bytes` (length counted in bytes) or as `array` (length counted in words); a read at address 4 + the value of a word, or at a constant offset beyond the value of a single head word, classifies this word as an array; a read at a computed offset is ignored.
- **FR-STOR-15**: If any of the constant offsets read, other than 0 (the selector), is not that of a head word, the system MUST log the warning `unusual cd (not aligned)` and infer no parameter for the function.
- **FR-STOR-16**: The type of each word MUST be chosen in this order: the type given by its validation check; otherwise its dynamic nature (`bytes` taking precedence over `array`); otherwise `uint256` when the function or another function of the contract contains a check signaling ABI coder v2 (the v2 decoder checks every type narrower than 256 bits); otherwise the type suggested by the use (`bytesN`, `intN`) if it fits within the observed width; otherwise `bool` if all its uses are boolean tests (boolean conversion, condition, nullity test); otherwise the type of its observed width: `address` for 160 bits, `uintN` for a multiple of 8, and for any other width the smallest type of the historical table (`bool` 1, `uint8`, `uint16`, `uint32`, `uint64`, `uint128`, `address` 160, `uint256`) that contains it. A word checked by the decoder but never read elsewhere also receives its type.
- **FR-STOR-17**: The system MUST name the inferred parameters `_param1`, `_param2`… in increasing order of their offset.
- **FR-STOR-18**: For a function identified by an unresolved selector, the system MUST complete its fallback name (see [resolution-signatures.md](resolution-signatures.md), section 4.1) with the list of inferred parameters, in the form `(<type> _param1, …)` for the displayed name and `(<type>,…)` for the ABI name.
- **FR-STOR-19**: The system MUST remove from the display trace the masks and conversions that have become redundant with the type of a parameter (boolean conversion of a `bool` parameter, mask whose size is that of the parameter's type), then, at the contract level, replace in the display trace each read of the call data at a parameter offset by a reference named `param` to this parameter.

*Contextual note: some types are not decidable from the bytecode. The optimized ABI coder v2 code does not check 256-bit types: a contract all of whose parameters are 256-bit therefore does not reveal its coder, and a mask applied at use may then narrow a type; `bytes32` and `int256` are not distinguishable from `uint256`; with ABI coder v1, a dynamic parameter of which only the length is read becomes `array`, a `bytesN` that is only read shifted becomes `uint256`, a string copied word by word becomes `array`; a guard written by the author at the head of the function and rejecting without data, `require(x < K)` with K < 256 or `require(x <= 2**64 - 1)`, is mistaken for the check of an enumeration or of an offset bound. When the selector is known, the types and names of the signature take precedence (FR-STOR-08).*

## 4. Reconstruction of the storage structure

### 4.1 Collection and resolution of slots

- **FR-STOR-20**: The system MUST collect all the storage accesses (reads, and slots of writes) of the display traces of all the decompiled functions, each only once in the order of its first appearance, and resolve them together, in a single reconstruction for the contract.
- **FR-STOR-21**: The system MUST recognize a constant, of at least 2^64, that differs by less than 2^24 from the keccak-256 hash of a slot lower than 4 096 — an element or a member k of the data of a dynamic array or of a string, k possibly being negative (−1 for a `pop`) — and replace it with this base slot (`loc`) increased by k; failing that, a constant equal to the hash of a key 0 or 1 applied to a slot from 0 to 19 MUST be replaced by the corresponding mapping access. The comparison is made on the integer values.
- **FR-STOR-22**: The system MUST interpret a hash of a constant as the base slot of a dynamic array (`loc`), the hash of a key and of a slot as a mapping access (`map`, key, slot), recursively for nested mappings, the addition of an index to a slot as an array access (`array`, index, slot), and their combinations (array in a mapping, element of an array of arrays) by nesting of these forms.
- **FR-STOR-23**: The system MUST interpret the addition of a constant N to a base slot as a structure field, by adding 256 × N bits to the offset of the access.
- **FR-STOR-24**: A constant slot that is also used elsewhere as the base of an array or of a mapping MUST be interpreted as the length of this array (`length`); any other constant slot is a simple slot (`loc`).
- **FR-STOR-25**: After reconstruction, each access MUST be expressed in the form `stor` (size, offset, slot), the slot being one of the forms `loc` (number), `map` (key, slot), `array` (index, slot), `length` (slot) or `name` (name, number), and the storage writes of the display traces being rewritten with the same form; an access that the reconstruction did not resolve (FR-STOR-33) keeps its raw form.

### 4.2 Types and definitions

- **FR-STOR-26**: The system MUST group the accesses by base slot number; an access whose base slot cannot be determined, or is not an integer, gives rise to no definition.
- **FR-STOR-27**: For a slot of which at least one access is not a simple access, the system MUST produce at most one definition, determined by the first of these accesses in the sort order: a mapping if it is a mapping access, an array if it is an array or length access, no definition otherwise; the element type is then: a structure if fields at non-zero offsets have been observed among the mapping and array accesses (a structure of N bytes when the element size can be deduced from the index), otherwise the smallest size observed among these accesses other than 256 bits, or 256 bits failing that.
- **FR-STOR-28**: For a slot all of whose accesses are simple accesses, the system MUST produce one definition per distinct field observed, of masked type (size, offset).
- **FR-STOR-29**: The system MUST produce the storage definitions sorted by slot number, each associating a name, a slot and one of the types of FR-STOR-27 and FR-STOR-28 (representation in [sorties.md](sorties.md), sections 2.1 and 3).

### 4.3 Naming

- **FR-STOR-30**: The system MUST name a state variable after the getter that reads it: the name of the function without its parameter list, stripped of the `get` prefix if it is followed by at least one character, and whose first letter is lowercased unless the name is entirely in uppercase; for an address getter (read of 160 bits), the suffix `Address` is added if the name does not already contain `address`, `addr`, `account` or `owner` (case-insensitively); for a mapping, an array or a structure, the name is truncated just before its first occurrence of `Address`, provided at least one character remains.
- **FR-STOR-31**: A getter that reads a simple slot MUST give its name to all the accesses to this slot that bear on the same field (same size and same offset); a getter that reads a mapping, an array or a structure MUST give its name to all the accesses based on the same base slot; a getter that returns the length of an array MUST NOT name any slot and MUST log the warning `storage pattern not found`. Boolean getters are processed last: one that reads a simple slot names only the accesses of this field that remained unnamed, and only if the slot has not served as the base of a named mapping or array; one that reads through a mapping or an array (`isAdmin(address)`, for example) names the base slot to which the access resolves, if it has not already been named in this way. The names assigned are valid only for the contract being decompiled.
- **FR-STOR-32**: In the absence of a getter, the system MUST name the variable `stor<N>` after its slot number; for a simple slot whose number is greater than or equal to 1 000, the name is formed of `stor` followed by the first four hexadecimal digits of the number in uppercase (for example `stor3608` for the EIP-1967 implementation slot).

### 4.4 Resilience

- **FR-STOR-33**: If the reconstruction of the set of accesses fails, the system MUST look for an access that fails on its own, exclude it, and start again, until it succeeds or until no isolable faulty access can be found; in case of success after exclusion, it MUST log the warning `Storage postprocessing: <n> slot(s) excluded as unresolvable, <m> slot(s) still resolved normally: <liste>`, the other slots remaining named and typed normally.
- **FR-STOR-34**: If the failure persists with no isolable faulty access (a defect that appears only through the interaction of several accesses, or no access left to exclude), the system MUST abandon the reconstruction, log `Storage postprocessing failed. This is very bad!`, produce no storage definition (value `{}`) and leave the traces unrenamed, without making the decompilation fail.

*Contextual note: an access excluded by FR-STOR-33 keeps its raw form in storage reads as well as in storage writes, without preventing the rewriting of the other accesses: slot-by-slot resilience therefore also holds for a written slot.*

### 4.5 Unification across functions and display

- **FR-STOR-35**: For display, the system MUST convert the storage writes into assignments and name each simple slot that has remained unnamed according to the rule of FR-STOR-32, a symbolic slot being named `stor` followed by its expression.
- **FR-STOR-36**: The system MUST remove, in the display, the type conversion or the field selection of a storage access when all the accesses observed at the same slot, in all the functions, use the same type and the same offset; otherwise, the explicit conversion or field (`field_<décalage>`) MUST be kept.
- **FR-STOR-37**: When two different slots receive the same name, the system MUST log the error `Seems like we have two locations / storages with the same name: …` and continue.

## 5. Detection of known proxy slots

- **FR-STOR-38**: The system MUST compare the raw integer immediate of each `pushN` instruction of the disassembled bytecode to the following four constants and produce a hint for each one that appears in it:

  | Constant | Name | Description |
  |---|---|---|
  | `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc` | `eip1967.proxy.implementation` | `EIP-1967 implementation slot` |
  | `0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103` | `eip1967.proxy.admin` | `EIP-1967 admin slot` |
  | `0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50` | `eip1967.proxy.beacon` | `EIP-1967 beacon slot` |
  | `0xc5f16f0fcc639fa48a6947836d9850f504798523bf8c9a3a87d5876cf622bcf7` | `PROXIABLE` | `EIP-1822 (UUPS) proxiable UUID slot` |

  The first three are the keccak-256 of the name minus 1, in accordance with EIP-1967; the last is the raw hash, in accordance with EIP-1822.
- **FR-STOR-39**: The system MUST deduplicate the hints by constant, keeping only the first occurrence in bytecode order, and carry for each hint the position of the instruction, the constant in hexadecimal, and the name and description from the table (format in [sorties.md](sorties.md), section 3).
- **FR-STOR-40**: The detection MUST remain purely indicative: it MUST NOT read the state of the chain, modify the traces, or assert that the contract behaves as a proxy; a contract may be a proxy without using these slots, and the presence of a constant does not prove its use.

## 6. Contract constants

- **FR-STOR-41**: The system MUST establish the list of the contract's constant functions by placing first those whose name is not entirely in uppercase, then those whose name is entirely in uppercase (display place and format in [sorties.md](sorties.md), section 2.1).

---

Navigation: [architecture.md](architecture.md) · [pipeline-decompilation.md](pipeline-decompilation.md) · [resolution-signatures.md](resolution-signatures.md) · [generation-solidity.md](generation-solidity.md) · [sorties.md](sorties.md) · [integration.md](integration.md) · [README.md](../README.md)
