# CanopyForge — Architecture, Modules & Validation

**Version**: `1.0.0`  
**Repository**: `crvscience-canopyforge`

## Source Modules (`src/`)
- `src/agents.rs`
- `src/allometry.rs`
- `src/app.rs`
- `src/camera.rs`
- `src/ecology.rs`
- `src/icon.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/models_3d.rs`
- `src/persistence.rs`
- `src/scorecard.rs`
- `src/strategies.rs`
- `src/wgpu_renderer.rs`

## Test Suites (`tests/`)
- `tests/simulation_invariants.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/canopyforge-3d-pnw-old-growth-recovery.pdf`
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
