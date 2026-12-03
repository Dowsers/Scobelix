# Decompilation pipeline: disassembly, symbolic execution, structuring and simplification

This document (prefix `DEC`) specifies the pipeline stages that turn EVM runtime bytecode into a structured symbolic trace per function: input validation and reading of the compiler metadata, disassembly, analysis of the dispatcher that splits the contract into functions, symbolic execution (path exploration, loops, opcode semantics, dated state reads, budgets and pruning), then the structuring of loops and guards, the simplification loop, the heuristics reserved for display, and the path folding intended for the text view. It ends with the catalog of the intermediate representation, which is also the vocabulary of the exposed JSON AST and of the exact trace read by the Solidity generation.

How these stages fit together with the rest of the system, their configurable budgets and the isolation of failures per function are in [architecture.md](architecture.md); the characterization of functions, the inference of parameters and the reconstruction of storage, which consume the trace produced here, are in [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md); the naming of functions by their selectors is in [resolution-signatures.md](resolution-signatures.md); the rendering of the trace as text and JSON, as well as the format of the metadata and of the dispatcher summary, are in [sorties.md](sorties.md), and its translation into Solidity in [generation-solidity.md](generation-solidity.md). See [README.md](../README.md) for the table of contents of the `docs/` directory.

Each requirement is identified by a code FR-DEC-NN. Unless stated otherwise ("SHOULD", "MAY", "MUST NOT"), a requirement is mandatory ("MUST").

## 1. Overview

The pipeline does not aim to be an emulation of the EVM: it interprets the bytecode while keeping every unknown value symbolic (call data, storage, call results), explores paths breadth-first until exhaustion or until a budget is reached, then rewrites the resulting trace to make it readable. The rewrites of the exact trace preserve values; the heuristics that do not preserve them are reserved for the display trace (section 9). A path that the system cannot model stops on an explicit `undefined` node rather than continuing with a wrong state.

```mermaid
flowchart LR
    HEX["Bytecode<br/>(hexadecimal or bytes)"] --> D["§2 Validation, metadata,<br/>disassembly"]
    D --> F["§3 Dispatcher analysis<br/>(selectors, _fallback, _receive)"]
    F --> X["§4-6 Symbolic execution<br/>per function"]
    X --> RAW["Raw trace<br/>(label / goto / if)"]
    RAW --> S["§7 Structuring<br/>(while / continue / require)"]
    S --> P["§8 Fixed-point<br/>simplification"]
    P --> EX["Exact trace<br/>(Python interface, Solidity generation)"]
    P --> AF["§9.1 Heuristics<br/>→ display trace"]
    AF --> T["JSON AST trace key<br/>(§11)"]
    AF --> FO["§10 Folding<br/>(text view)"]
```

- **FR-DEC-01**: The system MUST produce, for each function, two forms of its structured and simplified trace, both coming from the same symbolic execution: the exact trace, all of whose rewrites preserve the EVM semantics of the bytecode (apart only from the common approximations of section 9.2), and the display trace, which differs from it by the heuristics of section 9.1 and by the presentation of shifted storage fields; the display trace feeds the text view and the `trace` key of the JSON AST, the exact trace is exposed by the Python interface (see [architecture.md](architecture.md), section 8) and it is the one read by the Solidity generation.
- **FR-DEC-02**: For a given bytecode and a given configuration, and apart from the effect of time budgets, the result (text, JSON AST, traces) MUST NOT depend on the interpreter's hash randomization (`PYTHONHASHSEED`): any enumeration of variables, storage accesses or masks follows the order of first appearance.

## 2. Input, metadata and disassembly

- **FR-DEC-03**: The system MUST accept a bytecode given either as a sequence of bytes or as a hexadecimal string of two digits per byte (digits in lowercase or uppercase), with or without a `0x` or `0X` prefix, any whitespace surrounding the string being ignored; an empty string is an empty code, for which no function is decompiled (text produced in [sorties.md](sorties.md), section 2.1).
- **FR-DEC-04**: Any other input MUST be rejected with an invalid-bytecode error, propagated to the caller, whose message gives the reason: non-hexadecimal character with its position (`not hexadecimal: 'z' at position 4`, internal whitespace included), odd number of digits (`odd number of hex digits (3): the last byte is incomplete`), or input that is neither a string nor a sequence of bytes (`expected a hex string, got int`). The behavior of the command line when facing this error is specified in [architecture.md](architecture.md), section 7.
- **FR-DEC-05**: The system MUST recognize the compiler metadata trailer placed at the end of the bytecode — a CBOR object followed by its length on two bytes (solc from 0.4.7, Vyper; for Vyper 0.3.10 and later, the length also counts its two bytes), or the form without length of Vyper 0.3.4 — and MUST disassemble and execute only the code that precedes it. The complete bytecode, trailer included, remains the code read by `codecopy`, `codesize` and the immediates of `push`, and it is exposed, with the decoded metadata (compiler, version or version range, fingerprint), according to [sorties.md](sorties.md).
- **FR-DEC-06**: The system MUST associate each byte interpreted as an instruction either with the mnemonic of a known opcode or, if it matches no known opcode, with an `UNKNOWN` instruction that keeps the byte value as its parameter.
- **FR-DEC-07**: The system MUST recognize at least the following set of opcodes, which covers the EVM up to and including the "Cancun" upgrade:

  | Family | Recognized opcodes |
  |---|---|
  | Halt and arithmetic | `stop`, `add`, `mul`, `sub`, `div`, `sdiv`, `mod`, `smod`, `addmod`, `mulmod`, `exp`, `signextend` |
  | Comparison and bits | `lt`, `gt`, `slt`, `sgt`, `eq`, `iszero`, `and`, `or`, `xor`, `not`, `byte`, `shl`, `shr`, `sar` |
  | Hashing | `sha3` |
  | Environment | `address`, `balance`, `origin`, `caller`, `callvalue`, `calldataload`, `calldatasize`, `calldatacopy`, `codesize`, `codecopy`, `gasprice`, `extcodesize`, `extcodecopy`, `returndatasize`, `returndatacopy`, `extcodehash` |
  | Block | `blockhash`, `coinbase`, `timestamp`, `number`, `prevrandao`, `gaslimit`, `chainid`, `selfbalance`, `basefee`, `blobhash`, `blobbasefee` |
  | Stack, memory, storage, flow | `pop`, `mload`, `mstore`, `mstore8`, `sload`, `sstore`, `jump`, `jumpi`, `pc`, `msize`, `gas`, `jumpdest`, `tload`, `tstore`, `mcopy` |
  | Push, duplicate, swap | `push0` to `push32`, `dup1` to `dup16`, `swap1` to `swap16` |
  | Logs | `log0` to `log4` |
  | System | `create`, `call`, `callcode`, `return`, `delegatecall`, `create2`, `staticcall`, `revert`, `invalid`, `selfdestruct` |

- **FR-DEC-08**: For a `pushN` instruction, the system MUST reconstruct the immediate from the N following bytes, read big-endian in the complete bytecode (metadata trailer included) and padded with zeros beyond its end, as the EVM does, then place the next instruction after those bytes; `push0` MUST carry the immediate 0 (example: the code `61ff` gives `push2` with immediate `0xff00`).
- **FR-DEC-09**: The system MUST locate each instruction by its position in bytes from the start of the code and record the positions of the `jumpdest` instructions as valid jump destinations; it MUST also list separately the `jumpdest` bytes located in the metadata trailer outside `push` data, which the EVM would accept as destinations (section 4).
- **FR-DEC-10**: Immediates MUST remain integers in the trace; the presentation of printable immediates as strings is solely a matter of the text view (see [sorties.md](sorties.md), section 2.4).
- **FR-DEC-11**: The system MUST expose the disassembly of the code that precedes the metadata trailer as one string per instruction, `<position en hexadécimal>, <mnémonique>, <immédiat en hexadécimal>`, the last element being empty for an instruction without an immediate; the original mnemonics (`dup1`…`dup16`, `swap1`…`swap16`, `UNKNOWN`) are kept there, an `UNKNOWN` instruction carrying as its immediate the value of the unrecognized byte and `push0` the immediate `0x0` (example: `0x0, push1, 0x2a`, `0x4, mstore, `).

## 3. Function discovery: dispatcher analysis

- **FR-DEC-12**: Before any function decompilation, the system MUST perform a light symbolic execution pass from position 0, bounded by the discovery budget (see [architecture.md](architecture.md), section 4) and by the node budget; in this pass, any conditional jump whose condition compares the selector with a constant (FR-DEC-13) MUST become a function entry point (selector, target position, entry stack), the corresponding branch not being explored further.
- **FR-DEC-13**: The system MUST recognize as the selector the four most significant bytes of the first word of the call data, whatever the form of extraction (division by 2^224, right shift by 224 bits, possibly under a mask that keeps at least the 32 least significant bits), and as a selector test, for a constant K less than 2^32: equality of the selector and K in both orders, the negation of a recognized test, the differences K − selector and selector − K, and the exclusive or of K and the selector. When the condition is true for the selector K, the entry point is the destination of the jump, provided that it is a `jumpdest` position; when it is true for any other selector (difference, exclusive or, negation of an equality: last case of a `switch` compiled by the via-IR pipeline), the entry point is the instruction that follows the jump.
- **FR-DEC-14**: An order comparison (or an equality) between the selector and a constant that is not a selector test within the meaning of FR-DEC-13 (binary search of large dispatchers) MUST be treated as a dispatcher test, both its branches being analyzed.
- **FR-DEC-15**: The system MUST regard as the dispatcher the code, starting at position 0, that only tests the selector, tests the call data size, tests the transferred value when one branch boils down to a rejection without data and the other leads to functions (test hoisted by solc above the dispatcher), and writes to memory. Any other condition (access control, value-dependent path) and any other instruction (storage write, call, log, loop, `undefined` node) MUST end the dispatcher: the subtree that begins there is an "irregular" exit, decompiled as a whole with the selector tests it contains, and the dispatcher is declared non-regular.
- **FR-DEC-16**: The system MUST classify each dispatcher exit that leads to no function according to the call data size interval known on its path: `empty` (zero size), `short` (size less than 4), `nomatch` (other cases, after at least one selector or size test), `other` (no test on the path); a branch contradicted by the known interval is dead code and is ignored, and an exit that boils down to a size test is itself split according to that test.
- **FR-DEC-17**: The fallback function MUST be the first `nomatch` exit, or failing that the first non-empty exit; the receive function MUST be the first `empty` exit when its code structurally differs from that of the fallback function; if there are only `empty` exits, the first one serves as the fallback function and there is no receive function. Two exits have the same code when their traces, the memory left by the dispatcher included, are identical up to markers, diagnostic lines, labels without a variable and the numbering of variables and VM nodes.
- **FR-DEC-18**: If an exit has no known start position, if a non-empty exit does not execute the code of the fallback function, or if an empty exit executes neither the code of the receive function nor, failing that, that of the fallback function, the system MUST log the warning `Dispatcher exits run different code: the fallback is the whole code.` and decompile as the fallback function the whole code from position 0, without a receive function; the per-selector functions remain decompiled separately and also appear in the fallback function, which takes over the whole dispatch.
- **FR-DEC-19**: A selector reached by several paths with the same target MUST give a single entry point; reached with another target, only the first is kept and the others are reported as duplicates in the dispatcher summary.
- **FR-DEC-20**: The system MUST mark as protected by the transferred value any entry point every path of which from position 0 crosses a test of the transferred value hoisted above the dispatcher (FR-DEC-15), and likewise the fallback or receive function when all the exits that execute its code are in this case; a function marked this way is non-payable (see [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md), section 2). The summary indicates a hoisted test for the whole dispatcher when all the per-selector entry points are protected.
- **FR-DEC-21**: When the light pass contains no recognized selector test, or when all those it contains are behind code that is not a dispatcher, the system MUST decompile the whole code, from position 0, as the single fallback function; the dispatcher summary then contains no selector, indicates a "whole code" fallback function, present unless all the code boils down to a rejection without data, and non-regular when selector tests exist inside that code.
- **FR-DEC-22**: If the discovery pass raises an exception, the system MUST log it (`Loader issue.`) and decompile the whole code, from position 0, as the single fallback function.
- **FR-DEC-23**: The system MUST identify each function by a key — the selector written `0x` followed by eight hexadecimal digits, `_fallback` for the fallback function, `_receive` for the receive function — and start its execution at its target position with the entry stack of its path; when the target is a position strictly greater than 1 occupied by a `jumpdest` instruction, execution starts at the next byte.
- **FR-DEC-24**: Each symbolic execution of a function MUST begin, at the head of its raw trace, with the memory writes that describe the memory at its starting point: for a function reached through the dispatcher, the memory writes of the dispatcher path up to it, in execution order, a constant write replaced later by a constant write of the same range being omitted and the remaining writes being sorted by address when they are all constants in distinct words aligned on 32 bytes; for an execution from position 0, the write of 0 at addresses 0x40 and 0x60. For code compiled by solc 0.4.22 or later, a function thus starts with the free memory pointer 0x80 at address 0x40 and the zero word at address 0x60. These writes remain in the final trace only if the simplification cannot prove them useless.
- **FR-DEC-25**: The system MUST expose the result of the analysis in a dispatcher summary (selectors and targets, fallback and receive functions with their nature, hoisted value test, regularity, exits, duplicates; format in [sorties.md](sorties.md)) and name each function after its key according to the rules of [resolution-signatures.md](resolution-signatures.md), section 4.1: `_fallback(?)` for the fallback function, `_receive(?)` for the receive function, and for a selector the name derived from its signature or, failing that, `unknown` followed by its eight hexadecimal digits; the name prefix filter of [architecture.md](architecture.md), section 2, applies to these names.

*Contextual note: the analysis is deliberately conservative: a dispatcher preceded by an unrecognized condition (access control above the dispatch) or two of whose exits reach the same code with different stacks gives a "whole code" fallback function, complete but longer. Vyper 0.3.10 and later contracts compiled for gas or size, which route selectors through a jump table (jump to a value read from memory after a `codecopy`), are not split: they give a single fallback function that contains a `jump to a parameter computed at runtime` node.*

## 4. Path exploration

- **FR-DEC-26**: The system MUST explore execution paths breadth-first, by exploration nodes whose identity is made of the start position, the stack height and the list of jump destinations present in the stack.
- **FR-DEC-27**: The system MUST regard as a jump destination present in the stack any integer value that is a known `jumpdest` position or that is strictly between 2,000 and 5,000.
- **FR-DEC-28**: The system MUST bound the exploration to 20 outer iterations of 200 inner iterations; each inner iteration executes all the still-unexplored nodes up to their next jump or their termination, then looks for loops (section 5); the exploration stops as soon as no unexplored node remains.
- **FR-DEC-29**: The system MUST interrupt the exploration, at the end of the current inner iteration, as soon as the elapsed time exceeds the budget of the current execution (symbolic execution budget for a function, discovery budget for the light pass, a zero value meaning "no limit") or as soon as the number of created nodes exceeds the maximum number of nodes; these bounds are therefore not strict: an iteration that has begun is always carried through to its end.
- **FR-DEC-30**: An interruption due to a budget MUST log the warning `VM stopped prematurely. Node count <N>, after <S> seconds.` and keep the partial trace: each node left unexplored appears in it as an `undefined` node carrying the message `decompilation didn't finish`, without the function being considered failed.
- **FR-DEC-31**: The system MUST log the progress of the exploration at most every 2 seconds, in the form `VM progress [<barre>] <P>% (<N> nodes)`, where the 20-character bar has one `#` per 5% slice (padded with `-`) and where P is the ratio between the number of nodes and the maximum number of nodes, capped at 100.
- **FR-DEC-32**: For a conditional jump, the system MUST attempt to evaluate the condition concretely, given the condition that led to the current node; if it is decidable, only the corresponding path is pursued.
- **FR-DEC-33**: If the condition is not decidable, the system MUST produce an `if` node with two branches, the true branch starting at the jump destination and the false branch at the next instruction.
- **FR-DEC-34**: The system MUST permanently apply a so-called "protocol-safe" pruning, which is not configurable: as soon as the number of nodes exceeds 60% of the maximum number of nodes, the false branch of any new undecidable conditional jump is replaced by an `undefined` node carrying the message `branch pruned`, and is not explored.

*Contextual note: pruning guarantees the termination of the exploration on large contracts at the price of an incomplete trace, but the incompleteness is visible: a pruned branch is never presented as a normal stop.*

- **FR-DEC-35**: A jump to a non-integer destination (computed at runtime) MUST produce an `undefined` node carrying the message `jump to a parameter computed at runtime` and the destination; a jump to an integer position outside the disassembled code MUST produce an `undefined` node carrying the message `jump into the metadata trailer` and the position when that position is a `jumpdest` byte of the metadata trailer (FR-DEC-09), and an `invalid` node carrying `jumdest` and the position otherwise; a jump to an instruction that is not a `jumpdest` MUST produce an `invalid` node carrying `jump`.
- **FR-DEC-36**: A path that reaches, without a jump, a position where the disassembly has no instruction MUST end with an `undefined` node carrying the message `execution runs into the metadata trailer` and the position if that position is in the metadata trailer, with a `stop` node if it is beyond the end of the complete bytecode (the EVM then stops normally), and with an `invalid` node carrying `jumpdest` otherwise.
- **FR-DEC-37**: A pop on an empty symbolic stack, or a duplication or a swap that reaches beyond the bottom of the stack, MUST end the path with an `undefined` node carrying the message `stack underflow` and the position of the instruction, without making the function fail: the known entry stack of the execution was incomplete, which says nothing about the bytecode.
- **FR-DEC-38**: The system MUST NOT pursue a path after an instruction it cannot model: an opcode without handling MUST log the warning `unsupported opcode <op> at <position>` and end the path with an `undefined` node carrying `unsupported opcode <op>` and the position; a stack height variation different from the one expected for the opcode MUST log the warning `opcode <op> at <position>: stack effect <observée>, expected <attendue>` and end the path with an `undefined` node carrying `stack effect of <op> not modelled` and the position.

## 5. Loop detection and folding

- **FR-DEC-39**: The system MUST recognize a loop when an unexplored node has the same identity (FR-DEC-26) as one of its ancestors on the current path, with a non-empty stack of the same height.
- **FR-DEC-40**: The system MUST turn into loop variables the stack positions whose value differs between the loop entry and its return, each variable receiving an integer identifier equal to the stack height minus the position, plus 1,000 times a depth: the depth of the node in the exploration, increased as long as it is already used by the variables of another loop label present on the path, so that two nested or successive loops never use the same identifiers.
- **FR-DEC-41**: The system MUST represent a loop in the raw trace by a `label` node carrying the initial values of the loop variables, and each return to the loop head by a `goto` node carrying the reassignments of these variables; these nodes are then converted by the structuring (section 7).
- **FR-DEC-42**: When a later return to a label brings, at a stack position that is not yet a loop variable, a value different from that of the label's stack, the system MUST make that position an additional loop variable and explore the loop body again from the label; since the variables of a label only grow in number, this process terminates. An accumulator that the first iteration leaves unchanged (a sum starting at 0) is thus tracked as a loop variable, and its value after the loop is that of the variable.

## 6. Symbolic semantics of opcodes

### 6.1 Arithmetic, comparisons and bits

- **FR-DEC-43**: The system MUST reduce any integer value of the stack modulo 2^256 and evaluate concretely, according to the 256-bit EVM semantics, any arithmetic, comparison or bit operation all of whose operands are concrete (a division, a modulo, an `addmod` or a `mulmod` by zero being 0).
- **FR-DEC-44**: When at least one operand is symbolic, the system MUST produce a normalized symbolic expression: sums and products flattened with grouping of like terms and constants, subtraction expressed as the addition of a term multiplied by −1, conjunction with a constant of contiguous bits converted to a mask, multiplication or division by a power of two converted to a masked shift.
- **FR-DEC-45**: `addmod` and `mulmod` MUST each produce their own node, `addmod` (a, b, m) and `mulmod` (a, b, m), evaluated exactly when their operands are concrete (for example `addmod(2, 3, 7)` is 5).
- **FR-DEC-46**: Shifts and byte extraction MUST follow the EVM semantics exactly:

  | Opcode | Concrete operands | Constant shift or index | Symbolic shift or index |
  |---|---|---|---|
  | `shl` (k, x) | exact value | k ≥ 256: 0; otherwise mask shifted by k bits to the left | mask shifted by k bits |
  | `shr` (k, x) | exact value | k ≥ 256: 0; k = 0: x; otherwise `mask_shl(256 − k, k, −k, x)` | `shr` node (k, x) |
  | `sar` (k, x) | exact value, sign kept | `sar` node (k, x) | `sar` node (k, x) |
  | `byte` (i, x) | exact value | i ≥ 32: 0; otherwise `mask_shl(8, 248 − 8i, −(248 − 8i), x)` | `byte` node (i, x) |

  The selector extracted by `shr(224, calldataload(0))` is thus written `mask_shl(32, 224, -224, cd(0))`, as by a division.

*Contextual note: a `shl` with a symbolic shift k becomes `mask_shl(256, 0, k, x)`, whose output shift is read as signed (FR-DEC-103); for 2^256 − 256 < k < 2^256, the trace therefore denotes x shifted by 2^256 − k bits to the right, whereas the EVM gives 0. For this case, the semantics is exact only on the other values of k.*

- **FR-DEC-47**: The `not` and `iszero` opcodes and the comparisons MUST produce symbolic nodes of the same name, simplified when possible (double negation, comparison with zero, literal booleans).

### 6.2 Memory, call data and code

- **FR-DEC-48**: `mstore` MUST produce a 32-byte write at the popped address, `mload` a temporary variable numbered `_<N>` equal to the 32-byte word read, and `mcopy` a write of the destination range from the source range when the size is not zero.
- **FR-DEC-49**: `mstore8` MUST produce a one-byte memory write, whose value is the least significant byte of the popped value (the `bytes` (1, 0xff) node for the value 0xff written then read back).
- **FR-DEC-50**: `calldataload` MUST produce the access `cd(<décalage>)`; `calldatacopy` and `returndatacopy` with a non-zero length MUST produce a memory write of the source range `call.data(<début>, <longueur>)` or `ext_call.return_data(<début>, <longueur>)`; `extcodecopy` MUST produce a memory write of the form `extcodecopy(<adresse>, <plage>)`.
- **FR-DEC-51**: `codecopy` with a zero length MUST produce no line; with a concrete position and length, the length not exceeding 65,536 bytes, it MUST produce the write, over the destination range, of the integer formed by the bytes copied from the complete bytecode (metadata trailer included), padded with zeros beyond its end; in the other cases, it MUST produce a write of the form `code.data(<début>, <longueur>)`.
- **FR-DEC-52**: Loading the engine MUST raise, for the whole process, the interpreter's limit on integer-to-decimal-text conversion to at least 157,828 digits (size of a 65,536-byte code copy), without ever lowering it, so that the trace remains convertible to text and JSON.
- **FR-DEC-53**: `codesize` MUST be replaced by the concrete size of the complete bytecode, metadata trailer included, and `pc` by the concrete position of the instruction.
- **FR-DEC-54**: `sha3` MUST produce a temporary variable numbered `_<N>` equal to the hash of the memory range concerned.
- **FR-DEC-55**: `log0` to `log4` MUST produce a `log` node carrying the memory range of the data then the topics in pop order.

### 6.3 State reads and snapshots

- **FR-DEC-56**: `sload` MUST produce a 256-bit storage read at offset 0 of the popped slot, `sstore` a 256-bit storage write at offset 0, `tload` a transient storage read and `tstore` a transient storage write.
- **FR-DEC-57**: Any read of a modifiable state MUST be bound, at the very place of the read, to a temporary variable `_<N>` (snapshot) whose value is that read: storage read, transient storage read, `balance` and `selfbalance`, `extcodesize`, `extcodehash`, `returndatasize`, success of a `call` or a `staticcall`, return code of a `callcode`, address created by `create` or `create2`, result of a precompile and success of a `delegatecall`. The counter N is shared with the other temporary variables. The simplification then replaces the variable by its value wherever no intermediate line can change that value (FR-DEC-58); elsewhere, the snapshot remains (example: reading slot 0, writing `cd(4)` to it, then returning the sum of the old and the new read gives `_1 = storage(0)`, the write, then `return storage(0) + _1`).
- **FR-DEC-58**: The system MUST determine the states that a line can change according to the following table, a loop changing what its body changes and an alternative what its branches change:

  | Line | States it can change |
  |---|---|
  | `store` | storage (only the fields that can coincide with those read, FR-DEC-59) |
  | `tstore` | transient storage |
  | `staticcall`, `precompiled` | results of the last call (success, return data and size) |
  | `call`, `callcode`, `delegatecall`, `create`, `create2`, `selfdestruct` | all: storage, transient storage, account balances and code, results of the last call |
  | other lines | none |

  An expression depends on storage through its storage reads, on transient storage through `tload`, on balances through `balance`, on account code through `extcodesize`, `extcodehash` and `extcodecopy`, and on call results through the result atoms and variables (FR-DEC-105) and the return data slices.
- **FR-DEC-59**: A storage write MUST NOT be considered as changing a read unless their slots can coincide and their fields overlap. Two slots are held to be different when they are two different constants, the same symbolic base augmented by two different constants, a hashed slot (mapping, data of a dynamic array) possibly augmented by a constant and a constant slot, a hashed slot augmented by a computed index and a constant slot less than 2^64, or two hashes of distinct preimages.

*Contextual note: these rules take up the assumptions on which the Solidity storage layout rests (collision-free keccak, hashed data far from the declared slots). Assembly code that would write keccak(k) augmented by a very large index onto a small slot, or a contract prior to Solidity 0.6 whose array length would have been corrupted, would be poorly modeled.*

- **FR-DEC-60**: Environment and block opcodes without an operand MUST produce symbolic atoms carrying their name (`callvalue`, `caller`, `address`, `number`, `gas`, `origin`, `timestamp`, `chainid`, `prevrandao`, `gasprice`, `coinbase`, `gaslimit`, `calldatasize`, `basefee`, `blobbasefee`), `returndatasize` a snapshot of the `returndatasize` atom; `selfbalance` MUST produce a snapshot of the balance of `address`; `balance`, `extcodesize` and `extcodehash` MUST produce a snapshot of a node of the same name carrying their operand (for `balance`, an address masked on 160 bits being stripped of its mask, a constant address being accepted); `blockhash` and `blobhash` MUST produce a node of the same name carrying their operand; `msize` MUST produce a numbered temporary variable.

### 6.4 Calls and creations

- **FR-DEC-61**: `call` and `staticcall` to an address that is not a precompile (FR-DEC-66) MUST produce a node carrying the gas, the address, the transferred value (0 for `staticcall`), the value `None` in the historical place of the function name, then the entire call data, in the form of a sequence of bytes of their exact length (`None` when empty), the first four bytes of which are the selector called; the pushed result is a snapshot of the `ext_call.success` atom.
- **FR-DEC-62**: After a `call`, a `staticcall`, a `delegatecall` or a `callcode` whose return area length L can be non-zero, the system MUST write into the return area [P, P + L) exactly min(L, `returndatasize`) bytes of the return data of that call, the rest of the area keeping its value: `setmem(range(P, min(L, returndatasize)), <données de retour>(…, min(L, returndatasize)))`. The simplification MUST move this copy down the trace, beyond the lines that do not read the memory it can write and make no other call, down into the branches of alternatives, and write it as a copy of the whole area, `setmem(range(P, L), <données de retour>(…, L))`, in a branch whose condition proves that `returndatasize` is at least L (check emitted by solc 0.4.22 and later for high-level calls); elsewhere, the exact copy remains.
- **FR-DEC-63**: `delegatecall` MUST produce a node without transferred value carrying the gas, the address, `None` then the entire call data (FR-DEC-61), push a snapshot of the success variable `delegatecall_<N>.success`, where N comes from the counter shared with the temporary variables, and write the return area according to FR-DEC-62 from `delegate.return_data`, whose first field is the address called.
- **FR-DEC-64**: `callcode` MUST produce a node carrying the gas, the address, the transferred value, `None` then the entire call data (FR-DEC-61), push a snapshot of the `callcode.return_code` atom and write the return area according to FR-DEC-62 from `callcode.return_data`.
- **FR-DEC-65**: `create` and `create2` MUST produce nodes carrying the value, the code (the memory range of the code, `None` when it is empty) and, for `create2`, the salt, and push respectively a snapshot of the `create.new_address` or `create2.new_address` atom.
- **FR-DEC-66**: A `call` or a `staticcall` to a precompile with a concrete address MUST be handled as follows:

  | Address | Representation | Pushed result |
  |---|---|---|
  | 4 (identity) | memory copy of n = min(length of the arguments, length of the return area) bytes from the arguments to the return area, no line if n = 0; `undefined` node carrying `identity precompile: copied length unknown` and the position when this minimum is not decidable | `memcopy.success` |
  | 1 | `erecover` precompiled node, result variable `signer` | snapshot of `erecover.result` |
  | 2 | `sha256hash` precompiled node, result variable `hash` | snapshot of `sha256hash.result` |
  | 3 | `ripemd160hash` precompiled node, result variable `hash` | snapshot of `ripemd160hash.result` |
  | 5 | `bigModExp` precompiled node, result variable `mod_exp` | snapshot of `bigModExp.result` |
  | 6 | `bn256Add` precompiled node, result variable `bn_add` | snapshot of `bn256Add.result` |
  | 7 | `bn256ScalarMul` precompiled node, result variable `bn_scalar_mul` | snapshot of `bn256ScalarMul.result` |
  | 8 | `bn256Pairing` precompiled node, result variable `bn_pairing` | snapshot of `bn256Pairing.result` |

  For addresses 1 to 3 and 5 to 8, the return area receives the result variable. Any other call, including to precompiles with an address greater than or equal to 9, MUST be handled as an ordinary call (FR-DEC-61).

*Contextual note: the output of a precompile is written as a whole word into the return area, whereas the EVM writes only min(L, size of the output) bytes and an invalid `ecrecover` writes nothing; the identity precompile produces no call line and therefore does not count as the last call for the result atoms; the value transferred by a `call` to a precompile is not modeled (solc emits none); a `returndatasize` read before any call remains the atom (it is 0 in the EVM).*

### 6.5 Terminations and diagnostic mode

- **FR-DEC-67**: Terminal instructions MUST produce the following nodes: `return` and `revert` carrying `None` when the data size is zero and the memory range of the data otherwise (`return` carrying 0 therefore denotes a zero word of 32 bytes, never an absence of data); `stop`; `selfdestruct` carrying the beneficiary address; `invalid` for the `invalid` opcode as for any `UNKNOWN` instruction.
- **FR-DEC-68**: In `--verbose` diagnostic mode, the system MUST insert in the trace, before each instruction that is neither a jump nor a terminal instruction, the stack state, an empty line and the disassembly line (position, mnemonic and, where applicable, immediate) as text lines; these lines remain in the structured trace, hence in the AST and in the text (displayed as comments), and can change the characterization of the function. With `--explain`, these lines are also inserted before jumps and terminal instructions, then removed from the trace before the structuring.

## 7. Structuring of loops and guards

- **FR-DEC-69**: For each `label` node, the system MUST walk through the rest of the trace up to the first `if` that is not a rejection guard (FR-DEC-70); if only one of the two branches of that `if` contains a `goto` to that same label, it MUST produce a `while` node carrying the continuation condition (the condition of the `if` or its negation), the body (the branch that loops), a loop identifier and the initial values of the variables, followed by the exit branch; the instructions encountered before that `if` are placed before the loop, the loop variables being replaced there by their initial values, and copied into the body before each return to the loop head, the variables being replaced there simultaneously by their reassignments (a reassignment that names another loop variable denotes its old value).
- **FR-DEC-70**: In this preliminary walk, any `if` one of whose branches boils down to a single `revert` (with or without data) or `invalid` instruction MUST be converted to a `require` node carrying the condition that avoids that branch and that instruction itself, the walk continuing in the other branch; a branch of several lines (rejection data written to memory before the `revert`) and a `return` branch, even without data, are never converted.
- **FR-DEC-71**: The system MUST convert each remaining `goto` node to a `continue` node carrying the loop identifier and the reassignments of the variables, which are simultaneous assignments.
- **FR-DEC-72**: A label for which no loop is identifiable (no discriminating `if`, or `goto` present in both branches or in neither) MUST be kept as is in the trace, and therefore remains visible in the outputs (display in [sorties.md](sorties.md), section 2.3).
- **FR-DEC-73**: The system MUST remove the residual `jumpdest` markers from the trace before the simplification.
- **FR-DEC-74**: The structuring MUST NOT have its own time bound: it MUST remain covered by the per-function budget (see [architecture.md](architecture.md), section 4), the simplification that follows it being bounded by its own time limit (FR-DEC-76).

*Contextual note: some loops remain as residual labels followed by `continue` placed outside any `while`: those whose first discriminating `if` contains a return to the head in both its branches (an `if`/`else` at the start of the body, for example), and the junction points that the via-IR pipeline reaches twice with the same stack.*

## 8. Fixed-point simplification loop

- **FR-DEC-75**: The system MUST repeat the sequence of simplification passes as long as the trace changes, within a limit of 40 passes, reduced to 20 when the trace has more than 2,000 top-level lines.
- **FR-DEC-76**: The simplification of a function MUST stop at its time limit, which is the earliest of three deadlines: the start of the simplification plus the simplification budget, the start of the function's decompilation plus 75% of the per-function budget (see [architecture.md](architecture.md), section 4: 600 and 720 seconds by default, i.e. 540 seconds for the second deadline; under a global time budget, 75% of the function's budget as this global budget reduces it), and the limit of an enclosing simplification; a zero simplification budget, or a zero or negative per-function budget outside a global time budget, imposes no deadline (under a global budget, the deadline then applies to the function's budget as that budget reduces it, see [architecture.md](architecture.md), FR-ARCH-25). The limit MUST be checked before each pass and inside the rewrites whose cost grows with the square of the trace length (memory cleanup, propagation of memory writes, elimination of variables), which then leave the rest of their trace unchanged; the resulting trace MUST remain exact, merely less simplified, and the final post-processing (FR-DEC-88) still applies to it, without its memory cleanups. The system MUST then log the warning `simplification stopped at its time limit (<S> s): the trace is exact but not fully simplified`, S being the duration of the limit in seconds.
- **FR-DEC-77**: A function whose simplification stopped at its time limit MUST be marked as such (`time_limited`, representation in the JSON AST and in the text according to [sorties.md](sorties.md)) and the system MUST log the warning `<nom>: simplification stopped at its time limit (PANORAMIX_WHILES_TIMEOUT, PANORAMIX_FUNCTION_TIMEOUT): the code is exact but not fully simplified`, whose parenthesis ends with `, time budget` when a global time budget is given ([architecture.md](architecture.md), FR-ARCH-78); such a function has not failed.
- **FR-DEC-78**: The system MUST log the progress every 5 passes in the form `Simplify progress <P>% (pass <k>/<max>)`.
- **FR-DEC-79**: Each pass MUST chain, in this order: simplification of expressions; elimination of variables; memory cleanup; resolution of call return areas (FR-DEC-62); splitting of memory writes and storage writes into fields; elimination of variables again; reduction of storage snapshots to the fields used (FR-DEC-84); simplification of expressions again; expression cleanup (removal of multiplications by 1, literal booleans brought back to the integers 1 and 0, redundant masks on a storage read, on `caller` or on a string literal removed); replacement of `msize`; recognition of string lengths in storage; cleanup of conditions; conversion of memory write loops; propagation of storage indexes out of loops.
- **FR-DEC-80**: The simplification of expressions MUST normalize expressions (sums, products, nested masks, equalities whose two members share terms, modulo by a power of two converted to a mask), without ever simplifying an order comparison by removing common terms (overflow modulo 2^256 would make it false) nor changing the width in bytes of a sequence of bytes (FR-DEC-102), and cache its results for the duration of the process.
- **FR-DEC-81**: The elimination of variables MUST replace each temporary variable by its value in the rest of the trace up to the first line that can change that value (states of FR-DEC-58, write that can overlap memory being read, new assignment of the variable), then remove the assignment when the variable is no longer used; it MUST NOT replace a variable whose value, written to memory, is read back after a line that changes it, nor propagate a value into the condition and body of a loop that can change it or that assigns the variable again before each return to the head; after a loop, the loop variables are replaced only by their exact final values (FR-DEC-87).
- **FR-DEC-82**: The memory cleanup MUST replace the reads of a memory area by the known value written there as long as no intermediate write can overlap it (an undecidable overlap stopping the replacement), remove the writes that have become useless and the write of a range by its own value; it MUST be skipped, with a DEBUG-level message, when the trace has more than 2,000 top-level lines.
- **FR-DEC-83**: The splitting MUST split a memory write of at most 32 bytes whose value combines byte-aligned fields into one write per field, and a 256-bit storage write whose value combines disjoint fields (terms of an `or`, or mask keeping several ranges of whole bytes of the word) into one write per field written: a zero constant term gives no write, the write of a field by its own current value is omitted and a boolean or narrow value is written only on its own bits. The writes of the same word MUST be ordered so that a write whose value reads bits of the slot precedes those that write those bits; when no order is suitable (swap or rotation of fields) or the slot itself depends on the bits written, and when a field overflows the word (warning `unusual store`), the write remains whole. The write of a slot by only one of its own fields, the other bits being set to zero, MUST become the zeroing of the other parts of the slot.
- **FR-DEC-84**: A snapshot of a storage word each use of which takes only one field MUST be reduced to the read of that field; if several fields are used, it MUST be replaced by one snapshot per field, named `_<N>_<décalage>_<taille>`, all placed at the place of the read.
- **FR-DEC-85**: The cleanup of conditions MUST remove any `if` whose condition evaluates concretely (keeping only the branch taken), replace the condition of an always-true `while` by the true boolean constant (then brought back to the integer 1 by the expression cleanup of FR-DEC-79), and remove entirely a `while` whose condition is always false.
- **FR-DEC-86**: The replacement of `msize` MUST substitute for this atom the current upper bound of the memory areas written.
- **FR-DEC-87**: A loop whose body boils down to the write of a memory word followed by a `continue`, with a step of ±32 bytes and a computable number of iterations, MUST be replaced by a single write of the whole range (zero value or copy of another memory range) followed by the final values of the variables; a loop copying consecutive storage words to memory MUST likewise be replaced by a single range write. After any other loop, a loop variable MUST NOT be replaced by a closed form unless it is exact: counter compared as is to a bound that the loop does not change, starting from 0 upward or from above the bound downward, each variable progressing by a constant per iteration; otherwise, the variable after the `while` denotes its exit value. The propagation of storage indexes MUST express a loop index that walks through the data of an array in storage (keccak(slot) + i) relative to keccak(slot) in the loop and give it back its absolute value after the loop, and only when this preserves the semantics (identical hash at each iteration, additive updates, no other assignment, no `continue` to an outer loop).
- **FR-DEC-88**: After the simplification loop, the system MUST apply a final post-processing, in this order: extraction of the common part of maxima (`max(2 + x, 3 + y)` becomes `2 + max(x, 1 + y)`); recognition of arrays in data; then, for the exact trace, three memory cleanups, two cleanups of conditions, the readable renaming of variables and the expression cleanup of FR-DEC-79. The display trace MUST additionally receive, before this same sequence, the heuristics of section 9.1, and, after it, the presentation of left-shifted storage fields of at least one byte as the field itself; when the heuristics change nothing, it coincides with the exact trace apart from this presentation.
- **FR-DEC-89**: The readable renaming MUST assign to the counter of a loop the index 0 (or the first free index from 0) and to the other loop variables the following free indexes from 1 (displayed respectively `idx`, `s`, `t`, `u`, `v`, `w`, `x`, `y`, `z`, `a` to `h`, then `var<N>` beyond), and introduce an assignment of the variable `_msize` when a memory write has as its address a sum containing a maximum, this maximum then being replaced by `_msize` in the rest of the trace.
- **FR-DEC-90**: During this renaming, an `if` whose false branch boils down to a `revert` MUST be rewritten with the condition inverted and the branches swapped, so that the rejection appears in the true branch.

## 9. Heuristics and approximations

### 9.1 Heuristics reserved for the display trace

Some rewrites are inexact from a mathematical point of view, but make a large number of contracts compiled by old versions of solc readable and, in practice, do not change the human interpretation of the code. They are applied only to the display trace.

- **FR-DEC-91**: The system MUST apply the heuristics of this section without reporting them, and only to the display trace: a reader MUST regard the pseudo-code and the `trace` key of the AST as an interpretation, and the exact trace MUST NOT contain any of these rewrites.
- **FR-DEC-92**: An `if` testing the nullity of a length modulo 32 (or of a string length in storage modulo 32) whose true branch contains an array of that length MUST be replaced by its true branch alone.
- **FR-DEC-93**: For the write of a string to storage, the cases "empty string" and "string of fewer than 31 bytes" MUST be hidden in favor of the sole case "string of at least 32 bytes"; for the read of a string from storage, only the "long string" branch MUST be kept.
- **FR-DEC-94**: A storage length write followed by two loops, the first one copying memory words to storage, MUST be replaced, together with these two loops, by a single write of an array to storage.

*Contextual note: the rule of FR-DEC-92 compares, in the legacy code, the true branch with itself; it therefore applies as soon as the true branch contains an array of the length tested, without checking the false branch.*

### 9.2 Approximation common to both traces

- **FR-DEC-95**: The system MUST decide the sign of a symbolic sum (comparison of memory offsets, loop bounds or lengths) by substituting for its variables all the combinations of the values 2^230 − 1 and 0 (the value 96 instead of 0 for the memory word located at address 64, the value 6 for the call data size), each combination replacing all the variables at once; the sum is judged positive or zero if all the variants are, negative if all are negative, and undecidable otherwise or if a variant is not concrete.

*Contextual note: this decision is a heuristic, which also applies to the exact trace: a sum of masked fields of the same value can in theory defeat it (it can be zero for the two values tried and negative for another); no error of this type is known.*

## 10. Path folding for display

- **FR-DEC-96**: For the text view, the system MUST unfold the display trace of each function into linear paths (each `if` becoming an assertion of its condition or of its negation), then merge the common prefixes and suffixes of these paths to rebuild `if`/`else` as concise as possible, producing an `if` without `else` when the true branch ends with a terminal instruction.
- **FR-DEC-97**: The system MUST regard the `return`, `stop`, `selfdestruct`, `invalid`, `revert`, `continue` and `undefined` instructions as terminal.
- **FR-DEC-98**: The folding MUST be used only for the text view: the `trace` key of the JSON AST carries the unfolded display trace, and the exact trace, also unfolded, is exposed only by the Python interface.
- **FR-DEC-99**: A folding failure MUST be logged (`folder failed in a function.`) and the original trace kept for the display of the function concerned.

## 11. Intermediate representation (reference)

The structured trace is a list of instructions; each instruction and each expression is a tuple whose first element is an operator, serialized as a list in the JSON AST. This catalog is the common reference of [sorties.md](sorties.md) and [generation-solidity.md](generation-solidity.md); it holds for the exact trace as well as for the display trace.

- **FR-DEC-100**: The system MUST express the instructions of the structured trace by means of the following forms:

  | Form | Meaning |
  |---|---|
  | `if`, condition, true branch, false branch | alternative |
  | `while`, condition, body, identifier, initial assignments | loop |
  | `continue`, identifier, reassignments | return to the loop head (simultaneous assignments) |
  | `require`, condition, line | guard resulting from the structuring (section 7): the line, `revert` with its data or `invalid`, executes when the condition is false |
  | `label`, node, assignments | residue of an unconverted loop (FR-DEC-72) |
  | `setvar`, identifier, value | variable assignment (temporary or snapshot `_<N>`, field snapshot `_<N>_<décalage>_<taille>`, integer loop variable, `_msize`) |
  | `setmem`, range, value | memory write |
  | `store`, size, offset, slot, value | storage write (field of `taille` bits at bit offset `décalage`) |
  | `tstore`, slot, value | transient storage write |
  | `log`, data, topics… | emission of an event log |
  | `call` / `staticcall`, gas, address, value, `None`, call data | external call (FR-DEC-61) |
  | `delegatecall`, gas, address, `None`, call data | delegated call |
  | `callcode`, gas, address, value, `None`, call data | legacy `callcode` call |
  | `create`, value, code; `create2`, value, code, salt | contract creation |
  | `precompiled`, variable, name, arguments | call to a precompile (FR-DEC-66) |
  | `return` / `revert`, data | termination with data (`None` = no data, 0 = a zero word) |
  | `stop`; `invalid`…; `selfdestruct`, address | other terminations |
  | `undefined`, message, position or expression | interrupted or unmodeled path (table below) |
  | character string | comment line (`--verbose` mode) |

  Messages of the `undefined` nodes:

  | Message | Cause |
  |---|---|
  | `decompilation didn't finish` | exploration budget reached (FR-DEC-30) |
  | `branch pruned` | "protocol-safe" pruning (FR-DEC-34) |
  | `jump to a parameter computed at runtime` | jump to a symbolic destination (FR-DEC-35) |
  | `jump into the metadata trailer` | jump to a `jumpdest` of the metadata trailer (FR-DEC-35) |
  | `execution runs into the metadata trailer` | execution that enters the metadata trailer (FR-DEC-36) |
  | `stack underflow` | insufficient entry stack (FR-DEC-37) |
  | `unsupported opcode <op>`, `stack effect of <op> not modelled` | unmodeled instruction (FR-DEC-38) |
  | `identity precompile: copied length unknown` | length copied by the identity precompile undecidable (FR-DEC-66) |

- **FR-DEC-101**: The system MUST express expressions by means of the following forms: integers (FR-DEC-107); strings (symbolic atoms); `None` (empty sequence of bytes); `mem` (range) for a memory read; `var` (identifier) for a variable; `cd` (offset) for a call data word; `call.data`, `ext_call.return_data`, `callcode.return_data`, `code.data` (start, length) and `delegate.return_data` (address called, length) for byte slices; `extcodecopy` (address, range) for code of another account; `bytes` (n, x) and `data` (parts…) for sequences of bytes (FR-DEC-102); `arr` (length, content…) for a dynamic array; `storage` (size, offset, slot) for a storage read before reconstruction, then `stor` after reconstruction (slot forms in [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md), section 4); `mask_shl` (FR-DEC-103); the operators `add`, `mul`, `div`, `sdiv`, `mod`, `smod`, `exp`, `signextend`, `addmod`, `mulmod`, `and`, `or`, `xor`, `not`, `iszero`, `bool`, `eq`, `lt`, `gt`, `le`, `ge`, `slt`, `sgt`, `sle`, `sge`, `max`, `min`, `shr`, `sar`, `byte`; `sha3`, `balance`, `blockhash`, `blobhash`, `extcodesize`, `extcodehash`, `tload`; `param` (name) for a named parameter in the display trace.
- **FR-DEC-102**: Any sequence of bytes MUST carry an exact width: a word (any expression that is not a sequence of bytes) has 32 bytes; `mem` of a range of n bytes and the slices of length n have n bytes; `bytes` (n, x) denotes the n big-endian bytes of x modulo 2^(8n), padded with zeros on the left beyond 32; `data` (parts…) denotes the concatenation of its parts, with a width equal to the sum of their widths. Empty parts are removed and adjacent pieces of the same word merged; a concatenation reduced to one part is that part, and without any part it is `None`; a memory write of an entirely zero sequence has the value 0. Placed in an expression (under a mask, for example), a sequence of bytes denotes the big-endian integer formed by all its bytes. Examples: the rejection `require(a > 3, "short reason")` has as data `data(bytes(4, 0x08c379a0), 32, 12, <texte>)`, a rejection `Panic(0x11)` `data(bytes(4, 0x4e487b71), 17)`, and the call data of a call of a single byte 0x61 `bytes(1, 0x61)`.
- **FR-DEC-103**: The `mask_shl` node MUST carry four parameters — size, offset and output shift, expressed in bits, then the value — and denote the result obtained by keeping the `taille` bits of the value located from bit `décalage` (the other bits being set to zero, without displacement), then shifting this result by `décalage de sortie` bits to the left (to the right if this parameter is negative); `mask_shl(256, 0, 0, v)` is identical to `v`, `mask_shl(255, 0, 1, v)` is `2 × v` and `mask_shl(255, 1, -1, v)` is `v / 2`; a size computed at runtime is signed, and a negative or zero size keeps no bit.
- **FR-DEC-104**: A memory range MUST be expressed by the `range` form (start, length), in bytes; the length can be symbolic (for example `min(L, returndatasize)` for a return area, FR-DEC-62).
- **FR-DEC-105**: The named atoms MUST denote the environment values of FR-DEC-60 as well as the results of operations: `ext_call.success`, `memcopy.success`, `callcode.return_code`, `create.new_address`, `create2.new_address`, `returndatasize`, `<précompilé>.result`; the variables `delegatecall_<N>.success` and the result variables of the precompiles (`signer`, `hash`, `mod_exp`, `bn_add`, `bn_scalar_mul`, `bn_pairing`) also denote call results.
- **FR-DEC-106**: An atom, a result variable or a node that reads a modifiable state MUST denote its value at the line where it appears, the operands of a line being read before the effect of that line (value written, call data of a call, initial assignments of a `while`); the atoms, variables and slices of call results denote the result of the last call of their kind before that line on the path (a static call, a call, a delegated call, a `callcode`, a creation and a precompile each replacing the return data); a value read before a change and used after it remains bound to its snapshot (FR-DEC-57).
- **FR-DEC-107**: The integers of the trace MUST denote EVM words modulo 2^256: a constant whose most significant bit is 1 is written as a negative integer (its two's complement) when this signed value is greater than −8^22, and as an unsigned integer otherwise (probable address or mask); an integer wider than a word comes only from a code copy (FR-DEC-51) or from a sequence of more than 32 bytes.
- **FR-DEC-108**: During serialization into the JSON AST, tuples MUST become lists, `None` the value `null`, and the residual exploration nodes (`label`) MUST be replaced by their textual representation `Node((<position>, <hauteur>, (<destinations>)))`, a form that the identifiers of `while` and `continue` already carry.

---

Navigation: [architecture.md](architecture.md) · [reconstruction-fonctions-stockage.md](reconstruction-fonctions-stockage.md) · [resolution-signatures.md](resolution-signatures.md) · [generation-solidity.md](generation-solidity.md) · [sorties.md](sorties.md) · [integration.md](integration.md) · [README.md](../README.md)
