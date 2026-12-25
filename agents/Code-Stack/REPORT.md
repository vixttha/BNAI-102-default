# Code Stack · BNAI-102-default

Source commit `e06461074ceb68c80c33a5aa81c5b6d569f92249` · package v0.0.3.4 · inherited engine v0.0.3

## Observed stack

**Languages**

- Rust · 1 tracked files

**Formats**

- Markdown · 1 tracked files

- **.** · Rust
- CI definitions observed · 0
- Files requiring classification review · 0

## Language recommendations

| Component and role | Language | Verdict | Why | Benefit | Cost or validation needed |
| --- | --- | --- | --- | --- | --- |
| . · Native library or measured CPU kernel | [Rust](https://doc.rust-lang.org/cargo/reference/manifest.html) | **keep** | Present in this component and a fit for the detected or stated role. An alternative should solve a specific constraint. | Cargo provides a standard build and package workflow for native tools and libraries. | Native interop adds ABI, packaging and platform testing work. End-to-end speedup depends on the measured workload. Evidence · [src/main.rs](https://github.com/vixttha/BNAI-102-default/blob/e06461074ceb68c80c33a5aa81c5b6d569f92249/src/main.rs) |
| . · Native library or measured CPU kernel | [C++](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. | Can integrate existing native libraries through a compiled toolchain. | Native builds, memory ownership and platform-specific distribution add maintenance. Evidence · [src/main.rs](https://github.com/vixttha/BNAI-102-default/blob/e06461074ceb68c80c33a5aa81c5b6d569f92249/src/main.rs) |
| . · Native library or measured CPU kernel | [Cython](https://docs.cython.org/en/latest/src/quickstart/overview.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. | Can compile a narrow Python-compatible kernel with optional static types. | Adds compiled artifacts and platform-specific distribution. Profile before adopting. Evidence · [src/main.rs](https://github.com/vixttha/BNAI-102-default/blob/e06461074ceb68c80c33a5aa81c5b6d569f92249/src/main.rs) |

Profiles screened out by component role · C#, Go, Java, JavaScript, Kotlin, PHP, Python, Ruby, Swift, TypeScript

## Refresh and owner decisions

Comparison · initial
Changed tracked paths · 0
Recommendations to revisit · 0


## Technology discovery

Static findings; installed and runtime versions are unknown.

| Technology | Category | Component | Scope | Evidence |
| --- | --- | --- | --- | --- |
| format:markdown | data&#95;format | . | not applicable | observed · README.md · inherited-formats |
| language:rust | programming&#95;language | . | not applicable | observed · src/main.rs · inherited-languages |

### Coverage

- programming&#95;language · supported · inventory
- framework · supported · python, javascript, rust, go
- runtime · supported · python, javascript, rust, go
- library · supported · python, javascript, rust, go
- database · reserved · no detector
- application&#95;engine · supported · godot, unity, blender
- data&#95;format · supported · inventory
- build&#95;system · supported · manifest, python, javascript, rust, go, tooling
- communication&#95;protocol · reserved · no detector
- development&#95;tooling · supported · python, javascript, rust, go, ci, tooling
- deployment&#95;technology · supported · tooling

### Diagnostics

- None reported within supported scope

### Discovery limitations

- Static pinned source signals only; runtime and installed versions unknown.
- Direct supported declarations only; no transitive or lockfile resolution.
- Unmatched packages have unknown classification; reserved categories have no detectors.
- Inherited ownership and component conventions are bounded; presence is not proof of use.
- Names and version constraints use bounded grammar; do not place secrets in names or paths.
- Limits: 256 KiB per manifest, 32 levels, 16384 nodes, 2048 manifests, 16384 observations, 2048 diagnostics.

## Component intelligence

Static architecture only; runtime connections unresolved.

Coverage: partial

### Component .

- Status: observed; root fallback: True
- Inherited component: True
- Runtime verified: False
- Boundary: source-backed · observed · src/main.rs · inherited-language-sample · blob f328e4d9d04c31d0d70d16d21a07d1613be9d577 · source e06461074ceb68c80c33a5aa81c5b6d569f92249
- Role: native · ecosystem · inferred · observed · src/main.rs · inherited-role-signal · blob f328e4d9d04c31d0d70d16d21a07d1613be9d577 · source e06461074ceb68c80c33a5aa81c5b6d569f92249
- Technology: format:markdown · scope not specified · category data&#95;format · data-format · runtime verified False
  - Evidence: observed · README.md · inherited-formats · blob 5c81ae8e2938c44cfd68ceb024d815d6f3607b25 · source e06461074ceb68c80c33a5aa81c5b6d569f92249
- Technology: language:rust · scope not specified · category programming&#95;language · source-language · runtime verified False
  - Evidence: observed · src/main.rs · inherited-languages · blob f328e4d9d04c31d0d70d16d21a07d1613be9d577 · source e06461074ceb68c80c33a5aa81c5b6d569f92249

### Static relationships

- technology-association: . · format:markdown · scope not specified
- technology-association: . · language:rust · scope not specified
- role-association: . · language:rust · scope not specified · native · inferred · source-language-role-signal · observed · src/main.rs · inherited-languages · blob f328e4d9d04c31d0d70d16d21a07d1613be9d577 · source e06461074ceb68c80c33a5aa81c5b6d569f92249

### Shared technologies

- None within retained scope.

### Architecture diagnostics

- unresolved-functional-responsibility · . · not specified

### Architecture coverage and limitations

- Limited: False
- Association units: 14
- programming&#95;language · supported · inventory
- framework · supported · python, javascript, rust, go
- runtime · supported · python, javascript, rust, go
- library · supported · python, javascript, rust, go
- database · reserved · no detector
- application&#95;engine · supported · godot, unity, blender
- data&#95;format · supported · inventory
- build&#95;system · supported · manifest, python, javascript, rust, go, tooling
- communication&#95;protocol · reserved · no detector
- development&#95;tooling · supported · python, javascript, rust, go, ci, tooling
- deployment&#95;technology · supported · tooling
- Static source and declared goals only; no runtime dependency, communication, compatibility or actual use verified.
- Inherited component ownership is a path convention, not a verified architectural boundary; goal roots may influence ownership.
- Shared identities and containment are static associations, not dependency edges.
- Unknown or unsupported responsibilities remain unresolved; partial coverage is not evidence of absence.
- New output omits unsafe paths and arbitrary goal text; inspect the inherited goal record for its requirement.
- Limits: 2048 profiles, 16384 architecture association units (including evidence and index memberships), 2048 diagnostics.

## Evidence limits

This report uses tracked source, manifest signals and a bundled comparison catalog. A CI definition shows intended coverage. Runtime, performance and platform claims require separate validation.
The linked primary documentation is catalog evidence. This run did not fetch the links or execute target code.
