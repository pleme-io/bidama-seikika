# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `seikika` | 正規化 | canonicalization — one type-tagged, length-prefixed byte form for every blue value (nil, bool, int, float bits, str, symbol, keyword, list, map with keys in byte order, record with fields in declared order; a union arm is its record), read back by `decode`, and its root `b3:<BLAKE3>`; a function, a foreign handle, NaN or an infinity is refused with the path to it, never mapped to another value | 2026-11-09 | KEEP_WITH_NOTE | The plain noun for the job (正規化 = canonicalization, normalization to one form). Swept 2026-11-09 with `rg --no-ignore -i` over the pleme-io root (control `shikumi` 1,706 files, `caixa` 139 dirs): `seikika` 0 files, 0 repo dirs, 0 design docs, 0 `keywords.tlisp` rows; crates.io 404. `seiki` alone was refused: one vowel from `seki` (the prompt renderer), and a note in the ledger already warns the two apart. **Adjacent SENSE:** `shomei` hashes bytes and owns Merkle roots; seikika owns the bytes of a value. `json::state_root` in the runtime is the lossy root this replaces for state identity. |
