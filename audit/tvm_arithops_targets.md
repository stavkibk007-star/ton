# TVM arithops.cpp Security Review Targets

This file is an audit target list for Qodo review of `crypto/vm/arithops.cpp`.

Do not report style issues. Only flag TON bounty-relevant security candidates with:

* attacker-controlled TVM input;
* normal computation-phase reachability;
* exact opcode/function path;
* concrete impact;
* required local Fift/TVM PoC.

## Review target: TVM arithmetic / global_version / quiet NaN behavior

Focus on `crypto/vm/arithops.cpp`, especially:

1. `exec_shrmod`

   * invalid shift handling;
   * quiet mode behavior;
   * `global_version >= 14`;
   * stack shift vs immediate shift differences;
   * NaN propagation.

2. `exec_mulshrmod`

   * `global_version >= 13`;
   * invalid `z`;
   * quiet mode;
   * NaN propagation;
   * gas/exception consistency.

3. `exec_shldivmod`

   * invalid `y`;
   * division/mod by invalid or zero values;
   * quiet behavior;
   * rollback/exception consistency.

4. `exec_lshift_tinyint8` / `exec_rshift_tinyint8`

   * immediate shift behavior;
   * `global_version >= 14`;
   * NaN becoming zero or remaining NaN;
   * mismatch with stack-based `exec_lshift` / `exec_rshift`.

5. `exec_lshift` / `exec_rshift`

   * stack-controlled shift;
   * invalid shift range;
   * quiet vs non-quiet behavior;
   * `global_version >= 13`.

6. `exec_pow2`

   * QPOW2 invalid range behavior;
   * `x < 0 || x > 1023`;
   * quiet mode returning NaN vs throwing `range_chk`.

7. `exec_and` / `exec_or` / `exec_xor` / `exec_not`

   * NaN behavior consistency;
   * sibling opcode mismatch;
   * quiet and non-quiet behavior differences.

8. `exec_bitsize`

   * invalid/NaN integer behavior;
   * quiet vs non-quiet behavior;
   * range check consistency.

## What to flag

Flag only if there is a plausible bug class such as:

* same logical operation has different behavior between immediate and stack forms;
* quiet opcode throws when it should return NaN;
* non-quiet opcode silently returns NaN when it should throw;
* `global_version` condition differs between sibling opcodes;
* NaN propagation differs between equivalent arithmetic paths;
* invalid shift/div/mod causes crash or inconsistent computation result;
* gas is charged inconsistently across equivalent paths;
* behavior can cause consensus divergence, validator crash, or serious computation-phase gas/resource issue.

## Required output for any finding

For every finding, include:

1. Exact file/function/line.
2. Opcode name.
3. Attacker-controlled TVM stack/code input.
4. Expected behavior from nearby sibling opcode or global_version rule.
5. Actual suspicious behavior.
6. Possible impact.
7. Why this may fit TON bug bounty scope.
8. Minimal local PoC required:

   * `.fif` test;
   * latest global_version;
   * exact command;
   * stdout/stderr;
   * gas/crash/output evidence.

## Reject

Reject findings if:

* only style/readability;
* no attacker-controlled TVM input;
* only theoretical with no concrete opcode path;
* requires different validator nodes to use different protocol global_version;
* no normal computation-phase reachability;
* no crash, consensus, gas, or state impact;
* needs mainnet/testnet/public endpoint testing.

Final verdicts only:

* NEEDS_LOCAL_POC
* NOT_REPORTABLE
