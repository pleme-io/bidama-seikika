# bidama-seikika

seikika (正規化): canonicalization — one type-tagged, length-prefixed byte form for every blue value (nil, bool, int, float bits, str, symbol, keyword, list, map with keys in byte order, record with fields in declared order; a union arm is its record), read back by `decode`, and its root `b3:<BLAKE3>`; a function, a foreign handle, NaN or an infinity is refused with the path to it, never mapped to another value

seikika (正規化): a blue bidama: canonicalization — one type-tagged, length-prefixed byte form for every blue value (nil, bool, int, float bits, str, symbol, keyword, list, map with keys in byte order, record with fields in declared order; a union arm is its record), read back by `decode`, and its r...

## Use

In a project's Bluefile:

```
source("bidama-seikika", "github:pleme-io/bidama-seikika", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("seikika", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/seikika/seikika.b
```

`nix flake update blue` takes a new blue.

## Regenerate

The locks and the catalogue are generated, never edited:

```
blue lock . bidamas/*/
nix flake lock
nix run .#regen
```

Every other file but `bidamas/` and `heni/` is rendered by repo-forge from this repository's `(defrepo bidama-seikika ...)` row in pleme-io/repo-forge `repos.lisp`; `repo-forge check --catalog repos.lisp --only bidama-seikika` says where it drifted.

## History

Split from pleme-io/blue's `bidamas/seikika` with its history.
