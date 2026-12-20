# Porto Wine Traceability — Smart Contracts (DAML)

Permissioned-DLT traceability for PDO-certified Port wine, from the Douro Valley to the
consumer scanning a QR code abroad. Final project for **Blockchain Smart Contracts:
Hands-On with DAML and Corda** (ISCTE, AECI_05164).

- **Platform:** DAML (Canton / DAML Sandbox)
- **Authors:** Xana and a fellow student (pair project)

## What this models

A `WineBatch` travels through a consortium: **Quinta do Vale** (vineyard) → **Sandeman
Winery** → **IVDP** (certifier) → **LogisTrans** (distributor) → **ViniShop Oslo**
(retailer) → **Consumidor** (read-only QR verification). Lifecycle state machine:

```
PENDING ──IssueCertification──▶ CERTIFIED ──RecallBatch──▶ RECALLED (terminal)
   │
   └────RejectCertification──▶ REJECTED (terminal)
```

## Repository structure

```
.
├── daml/                    # DAML source root
│   ├── WineBatch.daml       # Contracts: templates + choices
│   └── Tests/
│       └── EndToEnd.daml    # DAML Script tests (E2E lifecycle + per-task tests)
├── config/                  # Canton consensus node (Part 2)
│   ├── canton.conf          # Domain (Sequencer+Mediator) + participant config
│   └── bootstrap.canton     # Startup script: start, connect, upload .dar
├── docs/                    # Report + diagrams
│   ├── part1_network.md     # Part 1 (nodes, on/off-chain, privacy)
│   ├── part2_consensus.md   # Part 2 (consensus comparison + Canton config)
│   ├── relatorio.md         # Final report
│   └── diagrams/            # Network topology, state machine
├── daml.yaml
└── README.md
```

> Note: in DAML, tests are Script modules compiled with the contracts, so they live
> under the `daml/` source root (`daml/Tests/`) rather than a top-level `tests/` dir.

## How to run

```bash
# Build
daml build

# Run the full end-to-end lifecycle (batch PW-2026-0042)
daml test                       # runs all DAML Script tests
# or interactively:
daml start                      # Sandbox + Navigator UI
```

## Coverage vs. assignment grid

| Part | Component | File |
|------|-----------|------|
| 1 (5 val) | Nodes, network, on/off-chain, privacy | `docs/part1_network.md` |
| 2 (4 val) | Consensus, Canton Domain config | `docs/part2_consensus.md` |
| 3.1 (2 val) | `WineBatch` template + validations | `daml/WineBatch.daml` |
| 3.2 (2 val) | `TransferCustody` | `daml/WineBatch.daml` |
| 3.3 (2 val) | IVDP certification (issue/reject) | `daml/WineBatch.daml` |
| 3.4 (1.5 val) | `VerifyProvenance` sanitized view | `daml/WineBatch.daml` |
| 3.5 (1.5 val) | `RecallBatch` | `daml/WineBatch.daml` |
| 4 (2 val) | E2E script + report | `daml/Tests/EndToEnd.daml` |

## AI use declaration

This project used Claude (Anthropic) as a coding assistant. See the "Uso de Ferramentas
de IA" section of `docs/relatorio.pdf` for what was requested and what we modified.
