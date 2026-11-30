# webtrainer-core

![webtrainer-core](assets/social-card.png)

> **Preview build.** Research code, not published to crates.io (`publish = false`), no stability, compatibility or support guarantee, results not peer reviewed.

The order-free, integer-grid gradient exchange, in Rust: a count monoid over quantised
gradient/Hessian pairs (`add`, its group inverse `sub`, `hsum`, the ridge `leaf`) and the quantisers that put
real-valued gradients on the integer grid (block-absmax uniform quantiser and a Lloyd-fit codebook).

Because integer addition is exactly associative and commutative, merging contributions is independent of
arrival order and partition, so a late contribution is one more `add`. This crate is **the algebra only**:
no network transport, no consensus replacement, no training loop.

It has no dependencies. Lean theorem names (`Song.Boost.*`, `Song.BoostKernel.*`, `Song.WebTrainer.*`) in the doc
comments refer to the formal statements this code was ported from; those proofs are not in this repository.

## Build

```sh
cargo build --release
cargo test --release
```

## Claims

This README makes no performance or accuracy claims. Two comparative statements that appear in source doc
comments (a quantiser comparison and a codebook accuracy comparison) are carried over from the Lean source,
have not been re-measured here and have no receipt; treat them as unverified.

## Licence and attribution

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Prior work and unverified provenance are listed in
[ATTRIBUTION.md](ATTRIBUTION.md). Security reports: [SECURITY.md](SECURITY.md). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

*Not legal advice. Lifted-code and licence findings need counsel review.*
