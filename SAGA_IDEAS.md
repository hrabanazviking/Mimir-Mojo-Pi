# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

1. `compile_set`: propagate worker failures; a stale object must not mask failure.
2. Same: temporary objects then atomic replace; interrupt fake compiler.
3. Same: include compiler, flags and headers in cache identity; change each separately.
4. Same: derive archive membership from manifest; remove a source and inspect members.
5. Same: unique object mapping; test similar nested underscore paths.
6. `build_tcmalloc`: clarify assembly driver, drop dead `saved_cxx`; check trace.
7. Validate source roots and quote includes individually; test workspace with spaces.
8. `EffectiveAddressBits`: isolate clamp; test 39/48/52-bit synthetic operands.
9. `ProbeStackAddressMsb`: document evidence scope and alternative stack caveat; compare fixture starts.
10. Standalone A/B: manifest revisions, patch, compiler flags and platform; reject mismatches.

## 2026-12-17

1. address_bits.cc patch: surface the selected detection route in opt-in diagnostics after allocator startup; verify each route label from a synthetic result.
2. address_bits.cc patch: add width-boundary fixtures covering 39/48-bit maps and the seam; detect an off-by-one mask.
3. internal/BUILD patch: add a linkage smoke target that references address_bits from the consumer; confirm the symbol resolves with static linking.
4. PATCH.md: distinguish kernel-advertised width and effective userspace placement results in the acceptance matrix; compare host metadata across two native builds.
5. system_allocator.h integration described by PATCH.md: property-test RandomMmapHint alignment against supported address masks without allocating at the addresses.
6. memory_tag integration: add a synthetic tag round-trip table for each supported width; check no address bits are lost on plain-pointer paths.
7. address_bits.cc patch: inject detection outcome in an instrumented build to test fallback deterministically, including inability to observe an address.
8. README build instructions: record patch application receipts against a fixed upstream tree digest; test a deliberately mismatched manifest fails before build.
9. PATCH.md static init: inspect compiled constructor metadata before and after link-order edits; snapshot only dependency ordering, not addresses.
10. internal/BUILD patch: add a non-Linux/non-AArch64 compile matrix check that compares legacy constants against the reference build; avoid accidental portability drift.

## 2026-12-18

1. ProbeStackAddressMsb: extract numeric MSB computation into a pure helper and compare powers of two with the immediately adjacent values.
2. EffectiveAddressBits: test cached value stability under simultaneous first calls using an instrumented build.
3. EffectiveAddressBits: assert startup detection has no allocator dependency via binary symbol checks.
4. config_test.cc patch: report probe candidate and selected width separately in test failures; verify a deliberately mismatched fixture yields both fields.
5. address_bits.h: expose selected width as a value type separate from compile-time maximum; exercise compile errors for swapped callers with a small test target.
6. config.h TCMALLOC_ADDRESS_BITS: build a generated table of override combinations and assert unsupported combinations produce a clear diagnostic.
7. address_bits.cc: evaluate cold-first-call versus steady-state cost separately under a minimal native benchmark to avoid conflating init with ordinary allocations.
8. ProbeStackAddressMsb: document treatment of platform pointer metadata and add a synthetic case for addresses with metadata stripped first.
9. PATCH.md: record the exact architecture of each acceptance run and validate reports with missing provenance as incomplete.
10. EffectiveAddressBits: move width-source classification to a diagnostic accessor that doesn't repeat probes; test repeated reads against the original decision.

## 2026-12-19

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. PATCH.md acceptance matrix: track kernel page size separately from VA width so cross-machine comparisons are interpretable; reject fixture rows with one variable missing.
2. PATCH.md upstream readiness: add a source-to-test coverage index for platform branches described in the patch; validate each named branch has a disposition.
3. PATCH.md build evidence: capture toolchain executable versions as structured metadata; verify reports from different compilers are not silently pooled.

## 2026-12-20

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. PATCH.md Test evidence: add a regression row for an ordinary unmodified-width host so the intended non-regression result is explicit; compare address width and successful smoke status against separately logged target-platform results.
2. PATCH.md MmapAligned diagnostic: distinguish virtual-address reservation exhaustion from physical allocation failure in the user-visible remedy; check synthetic diagnostic strings direct developers to the correct evidence in each case.

## 2026-12-21

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. PATCH.md RandomMmapHint design: add a table-driven acceptance specification for tag placement and alignment using hypothetical 39- and 48-bit address widths without calling the kernel; check each modeled hint obeys its chosen maximum address and required alignment.
2. PATCH.md two width consumers: add a single-width invariant to the proposed regression checks so address hint generation and tag interpretation cannot disagree after an initialization change; validate round-trip classification with miniature synthetic addresses.

## 2026-12-22

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. patches/tcmalloc-39bit-va.patch BUILD: add a compile-only platform matrix verifying target linkage for address_bits and memory_tag in ARM64 Linux and non-ARM branches, so dependency drift is caught before packaging; check both configurations against a minimal consumer.
2. patches/tcmalloc-39bit-va.patch EffectiveAddressBits: add a documented assumption-check result to offline diagnostics distinguishing raw inferred bit width, clamped width and compile-time maximum; use synthetic addresses only and avoid allocation or logging inside allocator startup.
3. patches/tcmalloc-39bit-va.patch address_bits.cc: define and check the compile-time lower/upper bound relationship for the clamp with a static assertion local to the platform branch, making incompatible configurations fail clearly; verify a supported and deliberately inconsistent compile fixture.

## 2026-12-23

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. PATCH.md A/B test methodology: include a separate startup-phase result for each binary before entering the allocation loop so a startup failure cannot be confused with an allocation-loop failure; test a synthetic failed-start receipt and a successful run receipt.
2. PATCH.md standalone link-order caveat: add a dedicated negative-control classification for an incorrectly linked fixture distinct from allocator correctness, making diagnostic comparison interpretable; validate a toy acceptance matrix that reports wrong linkage as invalid evidence.
3. PATCH.md upstream readiness: enumerate the Bazel and standalone differences in a patch portability checklist and mark each as tested on its actual build route; check a deliberately incomplete hypothetical matrix cannot claim full upstream readiness.
4. PATCH.md test evidence: record requested allocation count and actually checked allocation count separately, refusing a PASS receipt when a harness terminates early; check a temporary fixture with 199 of 200 expected completed checks.

## 2026-12-24

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. patches/tcmalloc-39bit-va.patch system_allocator.h sanitizer branch: explicitly test that the compile-time sanitizer placement agrees with the effective tag decoder in supported configurations, documenting rather than treating unsupported combinations as proven; construct a pure synthetic tag/mask fixture before running platform CI.
2. patches/tcmalloc-39bit-va.patch system_allocator_test.cc: split runtime-width discovery from static parameterized-test registration when possible, so the probe is not implicitly triggered by test enumeration; verify registration and the explicit runtime test under an instrumented fixture.
3. patches/tcmalloc-39bit-va.patch memory_tag.h TagMask: add a pure property test for all supported tag values and non-tag address bits, ensuring a tag encoded with the selected mask decodes independently of adjacent bits; use a hypothetical address table rather than dereferencing pointers.
4. patches/tcmalloc-39bit-va.patch config_test.cc page-table parsing: extract a pure parser for the kernel configuration excerpt to report missing or unsupported level data distinctly; verify toy configuration strings with missing and malformed lines.
5. README root cause and fix: maintain a single source-to-symbol patch inventory generated from the diff headers, so updates to the touched files are visible to upstream reviewers; check a renamed synthetic hunk changes the inventory.

## 2026-12-25

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. patches/tcmalloc-39bit-va.patch mock_huge_page_static_forwarder.h: explicitly document the address-width assumption captured by the mock forwarder versus the real allocator, adding a test that both expose the same width contract in a supported configuration without allocating large memory.
2. patches/tcmalloc-39bit-va.patch address_bits.cc: add a pure boundary test that the selected width remains invariant across repeated calls supplied equivalent synthetic candidate observations, distinguishing the stateful first observation from pure width selection.
3. patches/tcmalloc-39bit-va.patch internal/BUILD: introduce a dependency-check fixture for the public header's direct includes, so unrelated transitive dependencies cannot hide missing includes in standalone consumers; compile a minimal header-only translation unit in authorized CI.

## 2026-12-26

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. patches/tcmalloc-39bit-va-master.patch internal/address_bits.cc: document and test initialization from a non-main thread against the assumption of a main-stack-like high mapping, separating observed stack address from confirmed runtime width; use an ordinary authorized CI thread fixture and compare observed width.
2. patches/tcmalloc-39bit-va-master.patch huge_page_aware_allocator_test.cc ReleaseMaxSampledPages: make skipped tag cases an explicit coverage count by effective width so sanitation-related exclusions cannot look like exercised tags; check synthetic supported and excluded tag lists.
3. patches/tcmalloc-39bit-va-master.patch huge_region_fuzz.cc MakeTaggedAddress: share a tiny checked tag-encoding fixture with the ordinary test implementation, preventing differences in mock encoding behavior; compare both synthetic outputs for supported tag values.

## 2026-12-27

Default branch `main` at [`b71d95fe7d40`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b71d95fe7d40291a7afb8bf50e0cf3bdc5346459); active.

1. build/build-standalone.sh compile_set: write the archive to a temporary target and publish only after successful archive creation, preserving the last usable archive across an interruption; unlike earlier object-level publication recommendations, test the final archive boundary with a stub archiver returning failure.
2. build/build-standalone.sh compile_set: introduce a declared archiver/toolchain interface with a compatibility preflight for deterministic archive mode, so two compiler toolchains do not silently share assumptions about the host archiver; test mock archivers with different supported capabilities.

## 2026-12-28

Default branch `main` at [`5ebd5dac25bb`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/5ebd5dac25bb8e45bad2a4ea7986037fe1a76555); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: code/static analysis.

1. build/build-standalone.sh compile_set: verify exact expected object filenames using a source-to-object manifest rather than counting all *.o in a reused directory, so a removed source and a missing replacement cannot cancel out; stub source lists with one stale extra object.
2. build/build-standalone.sh compile_set: avoid flatten-name collisions from slash-to-underscore transformation with stable relative-path hashing and explicit source map; verify two fixtures whose flattened names collide build distinct object names.
3. build/build-standalone.sh build_tcmalloc: verify intended architecture and compiler target using a compile-only preflight before preparing stand-alone archives; mock wrong target and expected target metadata, no device changes.
4. build/build-standalone.sh JOBS: reject invalid nonpositive worker settings and document a bounded default under memory pressure, avoiding accidental unlimited xargs parallelism; table-test 0, negative, fractional and valid settings.

Limitations: Read-only pinned source and cumulative proposal comparison; proposals only; no tests run.

## 2026-12-29

Default branch `main` at [`b0a67214bdf4`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/b0a67214bdf4047354acbff525124a429938d864); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: tests/tcmalloc_va_test.cc.

1. tests/tcmalloc_va_test.cc main: use explicit checked failures independent of assert so optimized builds cannot print PASS after checks are compiled out; compare intentional failing test builds with and without NDEBUG.
2. tests/tcmalloc_va_test.cc main: validate discovered width before left shift, giving a clear failure instead of undefined behavior for an unexpected width; test a pure limit helper with boundary widths.
3. tests/tcmalloc_va_test.cc main: explicitly check the large allocation's requested alignment, rather than only the address ceiling and tag; test a pure alignment predicate with aligned and misaligned synthetic integers.
4. tests/tcmalloc_va_test.cc main: check each sweep allocation's requested 16-byte alignment separately from the high-address test; verify synthetic misalignment is reported by the helper.
5. tests/tcmalloc_va_test.cc main: include verification of written sentinel bytes prior to free with clear test-case identifiers, strengthening the small touch check; test a deterministic corrupted synthetic buffer.
6. tests/tcmalloc_va_test.cc main: replace hardcoded diagnostic formatting with portable uintptr_t conversion format to keep address prints correct on supported ABI layouts; compile-check format warnings on intended 64-bit build targets.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `main` at [`5d0bc985a2c2`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/5d0bc985a2c26313e4386c2bbb54f1ecbdfdd113); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: build/build-standalone.sh, tests/tcmalloc_va_test.cc, PR-NOTES.md; cumulative SAGA_IDEAS.md reviewed. Second sample: patches/tcmalloc-39bit-va.patch exact text.

1. **build/build-standalone.sh compile_set** — Propagate compiler failure from the worker instead of echoing and continuing; do not rely solely on object presence.
   - Payoff: Failed rebuild of an existing object cannot be reported as successful.
   - Check: Mock compiler fails when stale object already exists.
2. **build/build-standalone.sh compile_set** — Use null-delimited source file transport or an explicit array manifest to preserve paths with spaces and quotes.
   - Payoff: Build remains correct in ordinary unusual checkout paths.
   - Check: Test synthetic nested paths with spaces and apostrophes.
3. **build/build-standalone.sh compile_set** — Generate compiler dependency files and compare source/header/toolchain fingerprint before reusing an object.
   - Payoff: Header-only or flag changes reliably trigger recompilation.
   - Check: Mock unchanged source but changed included header and changed flags.
4. **build/build-standalone.sh libabsl_standalone.a cache check** — Replace existence-only library caching with a source/flags/architecture build receipt.
   - Payoff: A previously present Abseil archive is not assumed compatible with a new build.
   - Check: Fixture archive with mismatched toolchain metadata.
5. **build/build-standalone.sh build_tcmalloc** — Distinguish assembly and C++ compiler invocation explicitly instead of relying on the same CXX path while commenting that assembly uses the C driver.
   - Payoff: Toolchain variants compile the declared source types predictably.
   - Check: Stub C and C++ compilers and compare selected source extensions.
6. **build/build-standalone.sh build_tcmalloc** — Accept explicitly selected build targets and reject unknown positional modes before creating output.
   - Payoff: Operator can request pristine-only or patched-only rebuild without accidental extra work.
   - Check: Mock target parser with missing, valid, unknown arguments.
7. **build/build-standalone.sh archive publication** — Emit an auditable manifest for patched versus pristine outputs naming source revision and effective defines.
   - Payoff: A/B results can prove what each archive represents.
   - Check: Synthetic two-source build receipts with differing revisions.
8. **patches/tcmalloc-39bit-va.patch address_bits.cc ProbeStackAddressMsb** — Add a first-call test on a worker stack and separate main-stack comparison in independent processes, recording the observed width rather than assuming the first caller uses the main stack.
   - Payoff: Tests the cached probe's documented stack-placement assumption without conflating initialization order.
   - Check: Review independently admitted ordinary process fixtures using equivalent runtime addresses.
9. **patches/tcmalloc-39bit-va.patch config_test.cc VA_BITS parsing** — Handle end-of-file without terminal newline and require key at a line boundary when extracting the explicit kernel width.
   - Payoff: Legitimate config fragments are not rejected solely for serialization formatting; unrelated key suffixes are not mistaken for the named field.
   - Check: Pure synthetic strings with/no trailing newline and a longer unrelated key.
10. **patches/tcmalloc-39bit-va.patch system_allocator.h random address calculation** — Extract a pure candidate-address arithmetic helper and assert both end-of-range and required alignment properties for ordinary narrow-width synthetic inputs.
   - Payoff: Makes the changed random mask semantics reviewable without invoking an allocator or consuming memory.
   - Check: Table-test hypothetical widths 39 and 48, valid sizes and alignment boundaries.

Coverage note: Static patch, shell and C++ test sample only; no compilation, device access or allocator tests performed.



## 2026-12-31

Default branch `main` at [`1f9312833041`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/1f93128330415ce21c591148b3cb11c922e195da); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **build/build-standalone.sh compile_set** — Use collision-free source-to-object identity rather than flattening slash separators
   - Payoff: Distinct source paths cannot map to same object name
   - Check: Compare synthetic paths with identical flattened names
2. **build/build-standalone.sh compile_set** — Build archive from exact expected object list rather than globbing all historical objects
   - Payoff: Removed sources do not linger in rebuilt archives
   - Check: Fixture manifest with one removed source and stale old object
3. **build/build-standalone.sh compile_set** — Publish completed archive by atomic replacement of temporary archive
   - Payoff: Readers never open a partially produced archive
   - Check: Inject archiver failure and confirm prior output remains
4. **build/build-standalone.sh JOBS** — Validate requested positive integer parallelism before launching workers
   - Payoff: Avoids unintended unlimited or malformed parallel build
   - Check: Test zero, negative, text, valid positive
5. **build/build-standalone.sh ROOT** — Resolve explicit root and validate three expected dependency trees before creating output directories
   - Payoff: Missing setup diagnosed immediately
   - Check: Check missing source root and valid fixture
6. **build/build-standalone.sh build_tcmalloc** — Record actual compile-source count by language rather than inferring it from an untyped list
   - Payoff: Improves exact build receipt interpretation
   - Check: Synthetic C++ and assembly manifest
7. **tests/tcmalloc_va_test.cc main** — Add small non-overlapping concurrent-live allocation sweep alongside allocate/free reuse test
   - Payoff: Exercises address coexistence independent of repeated reuse
   - Check: Retain limited pointers until all checked then free
8. **tests/tcmalloc_va_test.cc main** — Include allocations at size-class boundary plus one byte each side
   - Payoff: Covers rounding behavior not captured by powers-of-two sweep
   - Check: Run bounded synthetic sizes around 4096 and 65536
9. **tests/tcmalloc_va_test.cc main** — Make expected kernel VA width an optional explicit scenario parameter and distinguish inferred width from expected width
   - Payoff: Allows actual comparison to external test manifest
   - Check: Fixture expected matching and mismatching width

Coverage note: 9 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`4f13ca6870dc`](https://github.com/hrabanazviking/Mimir-Mojo-Pi/tree/4f13ca6870dc207cd48dcb6eb040a9fdb0e5e1b6); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **build/build-standalone.sh JOBS** — Toolchain portability: Use a documented fallback for environments lacking nproc with typed explicit worker selection.
   - Payoff: Improves standalone build portability.
   - Check: Mock nproc missing and specified JOBS..
2. **build/build-standalone.sh BUILD DONE** — Build final target receipt: Report each target as built, reused or skipped and include archive verification status.
   - Payoff: Allows consumers to interpret partial target rebuilds.
   - Check: Stub cache hits and patched-only selection..
3. **build/build-standalone.sh compile_set** — Archive reproducibility: Set documented stable member ordering after source mapping and distinguish deterministic format from reproducible compiler output.
   - Payoff: Improves A/B comparison across source traversal changes.
   - Check: Stub different enumeration orders with stable archive-member list..
4. **tests/tcmalloc_va_test.cc main** — Test coverage sizes: Make allocation sweep bounds table-driven and emit covered sizes and repetitions in test summary.
   - Payoff: Shows actual coverage rather than just success.
   - Check: Toy pure enumeration check for unique sizes and expected repetitions..
5. **tests/tcmalloc_va_test.cc main** — Page-stride check: Add optional bounded page-stride touch pattern with guardrail cap distinct from the default startup-oriented first-page touch.
   - Payoff: Can evaluate page coverage under separately approved fixture workload.
   - Check: Pure helper test for addresses and cap, no allocations on user system..
6. **tests/tcmalloc_va_test.cc main** — Failure diagnostics: Add named phase and case identifier to failure output independently from assertion mechanism.
   - Payoff: Helps locate failing allocation shape in review.
   - Check: Mock test runner phase failure output..
7. **tests/tcmalloc_va_test.cc main** — Portable summary: Separate human-readable summary from optional structured result with requested alignments, widths and checked tag counts.
   - Payoff: Facilitates comparisons without regex parsing.
   - Check: Synthetic result serialization round trip..
8. **PATCH.md runtime width design** — Formula reference table: Publish a versioned pure arithmetic table for TagShift/TagMask derived from documented width formulas, with shift cap explicit.
   - Payoff: Makes reasoning across widths reviewable without hardware probes.
   - Check: Check 39,47,48-bit arithmetic against documented formulas..
9. **PATCH.md Test evidence** — Build provenance separation: Use separate fields for actual source patch tree and expected upstream patch revisions.
   - Payoff: Avoids confusing stand-alone functional subset with canonical full patch.
   - Check: Synthetic subset and full patch receipt distinction..
10. **PATCH.md upstream readiness** — Readiness checklist revocation: Assign each remaining readiness item an evidence revision and mark invalidated on upstream base change.
   - Payoff: Avoids stale proof surviving rebase unnoticed.
   - Check: Mock prior successful check followed by changed base..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
