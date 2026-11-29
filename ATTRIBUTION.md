# Attribution

Preview build. Priors, algorithms and any lifted code behind `webtrainer-core`. Anything not verifiable from
this repository alone is **UNVERIFIED**; it is never assumed fine.

*Not legal advice. Lifted-code findings need counsel review.*

Method: source headers and comments searched for `ported / adapted / based on / derived from / copied /
vendored`; algorithms compared with the literature. No external repository was diffed line by line.

## A. Ported from the Lean formalisation (needs confirmation)

| what | where | source | licence | how much | permission | status |
|---|---|---|---|---|---|---|
| `Song.Boost`, `Song.BoostKernel`, `Song.WebTrainer`, `Song.Seal` definitions and theorem statements (`add`, `sub`, `hsum`, `leaf`, `clampCode`, `absmax`, `invScaleOf`, `qCode`, `qGrad`, `cbAssign`, `lloydStep`, `lloydFit`, `cbQuant`) | `src/lib.rs` | A Lean 4 development ("Song.*") by the fold / machine-proof framework authors. The crate says it is "ported to Rust". The Lean repository is not in this repo and its location and licence were not checked | **UNVERIFIED** | adapted (Rust port of Lean definitions; no Lean text vendored) | **UNVERIFIED** (the commit history shows an initial commit by the author "Paperboy", later commits by Clay and an AI assistant) | **UNVERIFIED**: owner to confirm the Lean source's licence and that the port is permitted |

## B. Algorithms and papers implemented (reimplemented, no code copied)

| algorithm | source | how much |
|---|---|---|
| Lloyd's algorithm (k-means / scalar quantiser fit) | Lloyd (1957 Bell Labs memo; Trans. Inf. Theory 1982) | reimplemented |
| Weight codebooks for compression | Han, Mao, Dally, "Deep Compression", ICLR 2016, arXiv:1510.00149 | idea only |
| Newton-step leaf `-Σg / (Σh + λ)` over gradient/Hessian histograms; histogram subtraction | Friedman (2001) gradient boosting; Chen & Guestrin, XGBoost, KDD 2016, arXiv:1603.02754; Ke et al., LightGBM, NeurIPS 2017 | reimplemented from the maths |
| Block-absmax symmetric quantisation | standard | reimplemented |

## C. Prior systems named in the documentation (no code taken)

`nousnet` / Psyche (DisTrO) by Nous Research / PsycheFoundation, and DiLoCo (Douillard et al., arXiv:2311.08105,
Google DeepMind; the doc comment attributes it to another organisation, **UNVERIFIED**) are discussed as the
designs this primitive is meant to avoid needing consensus for. The code here is not derived from either.
`PsycheFoundation/nousnet` carries an Apache-2.0 `LICENSE` and no `NOTICE` file. `webtrainer`, the separate
fork of `nousnet`, is outside this repository; its upstream licence text and notices must be preserved there.

## D. Relicensing

The first commit declared `MIT OR Apache-2.0`; a later commit changed `Cargo.toml` to `Apache-2.0` only and added
`LICENSE`. The initial commit was by a different author from the relicensing commit. Whether every contributor
consented to dropping the MIT option is **UNVERIFIED** (owner action). `LICENSE` has no copyright holder line.

## E. Dependencies

None. No third-party licences to list.
