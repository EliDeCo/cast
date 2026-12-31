# Agent Instructions (cast)

This is a formally verified Rattle + AnTT project managed by **maraca** (zero-Bazel native toolchain & package manager).

## Fast Loop

- **Verify proofs + run tests + check Couplet & contracts:** `maraca shake`
- **Compact AI-friendly proof diagnostics:** `maraca shake --brief`
- **Build binary / library (native, ~2s incremental):** `maraca build`
- **Cross-compile (e.g. WebAssembly / Linux / macOS / Windows):** `maraca build --target wasm`
- **Search 3,000+ verified Rattle packages:** `maraca search <query>`
- **Add a verified dependency:** `maraca add <seed_name>`
- **Audit contracts, axioms, proof holes & mutation strength:** `maraca audit --couplet --mutate`
- **Verify against independent kernel:** `maraca shake --recheck-core`
- **Publish to maraca.dev:** `maraca publish`

## Proof & Contract Standards

- Keep **0 axioms** and **0 `?` proof holes** across `specs/` and `proofs/`.
- Prefer **value-level** postconditions (`ensures`) that relate the return value to the inputs rather than bounds-only checks, so `maraca audit --mutate` kills every mutant and `maraca.dev` grades the seed `★ Fully Spec-Verified (full_spec)`.
- Full agent reference: <https://maraca.dev/skill.md> · MCP server: `maraca mcp` (or `maraca mcp install`)
