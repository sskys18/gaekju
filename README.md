# Gaekju

Gaekju is a perpetual-futures exchange project for Giwa Chain. Its accepted design is a Rust off-chain matcher whose batches are verified on-chain with SP1 proofs. This replaces the original fully on-chain order-book design; early material describing an EVM CLOB or Lighter-style on-chain matching is superseded by [ADR-0012](docs/adr/0012-zkvm-matcher-pivot.md).

## Project status and scope

The architecture documents describe the intended system, not a complete, runnable exchange. The current `main` tree contains the `gaekju-types` and `gaekju-sequencer` crate paths, but not the planned prover, matching-core, indexer, API, keeper, mirror, SDK, or CLI crates. The root Cargo workspace still lists several of those absent crates, and the sequencer manifest depends on the absent `gaekju-matching-core`. As a result, the checked-in workspace is incomplete and this README does not claim that a root build or end-to-end demo works.

This repository is not a live trading venue, a production deployment, or a source of investment products. No production performance, availability, or security properties should be inferred from the architecture documents.

## Intended architecture

```text
Trader
  | EIP-712 signed intent over REST or WebSocket
  v
Rust sequencer
  | deterministic matching, live events, sealed batches
  v
SP1 prover
  | re-executes the matching state machine and returns a proof bundle
  v
Giwa Settlement contract
  | verifies proof and applies the accepted state delta
  +--> Vault, PositionManager, and related market contracts

Sequencer events + settlement events -> Indexer -> PostgreSQL -> API -> clients
Lighter market data -> Mirror agent -> signed intents to the sequencer
Keeper services -> on-chain liquidation and funding operations
```

This is the target architecture documented by the project. Users submit EIP-712 intents to the sequencer for off-chain matching. The prover is intended to re-execute the same deterministic state machine over a batch. The settlement contract then checks the proof and batch continuity before dispatching state changes to the contract modules. Deposits, withdrawals, and force-included intents use the on-chain Router. The design specifies that force-included intents must be resolved within a bounded number of batches.

The sequencer, prover, indexer, API, and supporting services form separate components. Live sequencer acknowledgements are not on-chain finality: the design distinguishes pending, sealed, and final states, with finality reached only when settlement accepts a batch.

## Current implementation versus design

The architecture pages and ADRs explain the intended components and interactions. They do not mean that every component described there exists in this repository. In particular, no SP1 prover crate or end-to-end proof submission pipeline is present in the current `main` tree. The sequencer package also references a matching-core crate that is not present. Build and test instructions are omitted until the workspace and its dependencies are complete.

The Solidity contracts are maintained separately in [`gaekju-contracts`](https://github.com/sskys18/gaekju-contracts). The distinct [RWA settlement demo](https://github.com/sskys18/gaekju-rwa-settlement-demo) is a separate project with a mock verifier; it is not the production implementation of this perp exchange architecture.

## Architecture and design documents

- [Architecture overview](docs/architecture/overview.md)
- [Smart contract architecture](docs/architecture/contracts.md)
- [Rust backend architecture](docs/architecture/rust-backend.md)
- [Order lifecycle and data flow](docs/architecture/data-flow.md)
- [ADR-0012: zkVM-proven off-chain matcher](docs/adr/0012-zkvm-matcher-pivot.md)
- [Full design specification](docs/specs/2026-04-06-gaekju-design.md)
- [Architecture decision records](docs/adr/README.md)
- [Market configurations](docs/reference/market-configs.md)
- [Formulas reference](docs/reference/formulas.md)
- [Glossary](docs/reference/glossary.md)

## License

MIT. See [LICENSE](LICENSE).
