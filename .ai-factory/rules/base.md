# Project Base Rules

> Auto-detected conventions from codebase analysis. Edit as needed.

## Naming Conventions

- Files: `PascalCase.swift` for types, `camelCase` for variables and functions
- Types (class, struct, enum, protocol): `PascalCase`
- Variables and functions: `camelCase`
- Constants: `camelCase` (Swift convention, not ALL_CAPS)
- Proto-generated files: `snake_case.pb.swift` (protoc output, do not rename)

## Module Structure

- `Sources/ThorKit/` — all library source
- `Core/` — business logic managers (no networking, no storage)
- `Api/` — REST + RPC client, Codable request/response types
- `Storage/` — GRDB databases (internal record types only, never exposed publicly)
- `Models/` — pure Swift structs, public API surface (no GRDB, no Codable annotations)
- `Proto/` — pre-compiled `.pb.swift` files only, never regenerated at build time

## Dependency Rules

- `Models/` has zero internal dependencies — pure Swift structs
- `Storage/` depends only on `Models/`
- `Api/` depends only on `Models/`
- `Core/` depends on `Api/`, `Storage/`, `Models/`
- `Kit.swift` and `Signer.swift` depend on everything — composition root
- `Signer.swift` must never import or reference `Kit`

## Error Handling

- Typed `Error` enums per subsystem (e.g. `ApiError`, `StorageError`)
- No silent failures — all errors propagate via `throws` or `Result`
- `async throws` for all async operations internally
- Public API bridges async errors into Combine via `CurrentValueSubject`

## Logging

- Use `HsToolKit.Swift` `Logger` (same as TronKit/TonKit pattern)
- `minLogLevel` passed into `Kit.instance()`, defaulting to `.error`
- Private keys and seeds must never appear in any log output
