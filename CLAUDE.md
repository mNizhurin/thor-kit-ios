# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

`thor-kit-ios` is a **Swift Package under construction** — a blockchain kit for THORChain (Cosmos SDK L1), following the same architecture as other horizontalsystems kits. The parent workspace at `../CLAUDE.md` contains the full pattern matrix and workspace conventions.

Reference projects (all siblings of this directory):
- `../TronKit.Swift/` — primary pattern reference: proto files committed to repo, own tx assembly, HsCryptoKit signing
- `../TonKit.Swift/` — secondary pattern: structural template for external protocol layer + HsCryptoKit
- `../EvmKit.Swift/` — Swift Package structure, Kit facade, Signer separation pattern
- `../solana-kit-ios/` — completed kit to reference for GRDB patterns, ConnectionManager, ApiSyncer

Full technical research: `../.ai-factory/notes/10-thorchain-kit-research.md`

## Build Commands

```bash
swift build
swift test
swift package resolve
open Package.swift
```

## Target Architecture

### Package structure
```
Package.swift
Sources/ThorKit/
    Kit.swift                    ← public facade, static Kit.instance() factory
    Signer.swift                 ← secp256k1 + BIP44 coinType 931 + bech32 address derivation
    Core/
        SyncManager.swift
        BalanceManager.swift     ← GET /cosmos/bank/v1beta1/balances/{addr}
        TransactionSyncer.swift  ← CometBFT tx_search
        TransactionSender.swift  ← build SignDoc → sign → broadcast
        ApiSyncer.swift          ← block height polling
        ConnectionManager.swift  ← NWPathMonitor
    Models/
        Address.swift            ← bech32 validation, thor1 prefix
        Transaction.swift
        SyncState.swift
        FullTransaction.swift
    Storage/
        MainStorage.swift        ← GRDB: balance, last block height
        TransactionStorage.swift ← GRDB: transactions, sync cursors
    Proto/                       ← pre-compiled .pb.swift files (committed, never generated at build)
        cosmos_tx_v1beta1_tx.pb.swift
        cosmos_bank_v1beta1_tx.pb.swift
        google_protobuf_any.pb.swift
    Api/
        CosmosApi.swift          ← Cosmos REST (LCD) + CometBFT RPC client
```

### Entry point: `Kit.swift`
Static factory `Kit.instance(address:rpcSource:walletId:minLogLevel:)`. Owns all subsystems. Wires internal events to Combine publishers. Lifecycle: `start()` / `stop()` / `refresh()`.

Public Combine API:
```swift
var lastBlockHeightPublisher: AnyPublisher<Int, Never>
var syncStatePublisher: AnyPublisher<SyncState, Never>
var transactionsSyncStatePublisher: AnyPublisher<SyncState, Never>
var balancePublisher: AnyPublisher<Decimal, Never>
var transactionsPublisher: AnyPublisher<[FullTransaction], Never>
```

### Signer.swift
Separate from `Kit` — EvmKit pattern enforced. Derives secp256k1 keypair from mnemonic via `HdWalletKit.Swift` (BIP44, coin type 931). Computes `thor1...` address as `bech32("thor", ripemd160(sha256(compressed_pubkey)))`. Signs transactions using `HsCryptoKit.Crypto.ellipticSign()`.

### Cosmos transaction signing
```
SignDoc {
    body_bytes      = proto_serialize(TxBody { messages: [MsgSend], memo })
    auth_info_bytes = proto_serialize(AuthInfo { signer_infos, fee })
    chain_id        = "thorchain-mainnet-v1"
    account_number  = from GET /cosmos/auth/v1beta1/accounts/{address}
    sequence        = from same endpoint (increments with each tx)
}
signature = secp256k1( sha256(proto_serialize(SignDoc)) )
```

Client builds the full tx locally (unlike TronKit where the node builds `rawData`). Must fetch `account_number` + `sequence` before every send.

### Proto files (`Proto/`)
Generated once with `protoc-gen-swift` from Cosmos SDK `.proto` sources, then committed. Never regenerated at build time — same pattern as `TronKit.Swift/Sources/TronKit/Proto/`. Required source protos:
- `cosmos/tx/v1beta1/tx.proto` → `TxBody`, `AuthInfo`, `SignDoc`, `Tx`
- `cosmos/bank/v1beta1/tx.proto` → `MsgSend`
- `google/protobuf/any.proto` → `Any`

### Database layer
Two GRDB databases under `Application Support/thor-kit/<walletId>/`:
- `main` — balance, last block height
- `transactions` — transactions, sync cursors

Follow `solana-kit-ios` GRDB patterns: `FetchableRecord`/`PersistableRecord` on internal record types, pure Swift structs in `Models/` (no GRDB annotations on public types), `eraseDatabaseOnSchemaChange = true` migration strategy.

### API endpoints
| API | Base URL | Used for |
|-----|----------|----------|
| Cosmos REST (LCD) | `https://thornode.ninerealms.com` | Balance, account state, broadcast |
| CometBFT RPC | `https://rpc.thorswap.net` | Tx history, block height |
| THORNode | `https://thornode.ninerealms.com/thorchain/` | Network fee (`native_tx_fee_rune`) |

### SPM dependencies
```swift
.package(url: "https://github.com/apple/swift-protobuf.git", ...),
.package(url: "https://github.com/horizontalsystems/HsCryptoKit.Swift", ...),
.package(url: "https://github.com/horizontalsystems/HdWalletKit.Swift", ...),
.package(url: "https://github.com/groue/GRDB.swift", ...),
.package(url: "https://github.com/horizontalsystems/HsToolKit.Swift", ...),
.package(url: "https://github.com/horizontalsystems/HsExtensions.Swift", ...),
```

No new dependencies beyond what TronKit already uses. `swift-protobuf` is already present in the iOS wallet's `Package.resolved`.

## THORChain Facts

| Property | Value |
|----------|-------|
| Address prefix | `thor1...` (bech32) |
| HD path | `m/44'/931'/0'/0/0` (coin type 931) |
| Key curve | secp256k1 |
| Native token | RUNE, 1e8 base units |
| Chain ID | `thorchain-mainnet-v1` |
| No token accounts | Single native asset only (MVP scope) |
