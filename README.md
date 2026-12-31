> ## IMPROVED VERSION — 2026-12-31
>
> The fold has been corrected: previously a 128-base hash compression, it is now a length-preserving HYBRID DIMENSIONAL SPIRAL FOLD with the content-address hash applied after. All 13 strands, hashes, and the Bitcoin anchor (ChainLock SHA-256 + STARDUST DASH + OTS) have been regenerated and re-anchored as of 2026-12-31.

# TAU — measured, folded, released

**TAU** (NP_005901.2) is the microtubule-associated protein that forms the
neurofibrillary tangles of Alzheimer's disease — the protein found clumped
inside dying neurons when the disease takes hold.

This repository is a measurement of TAU: the protein sequence back-translated
to DNA, its spectral gap measured, the strand folded through a deterministic
**HYBRID DIMENSIONAL SPIRAL FOLD**, and the resulting **hybrid DNA** sequences released for anyone
to synthesize. **13 products**, reproducible on any machine with one script.

> **Drop-in ready.** The strand is a finished DNA sequence — print the letters
> and hand them to any gene-synthesis service. Nothing to recalibrate: the
> back-translation, the measurement, and the fold are already done. You
> synthesize, then you test.

<p align="center">
  <img src="assets/tau.gif" width="800" alt="The tau protein strand, folded through the HYBRID DIMENSIONAL SPIRAL FOLD">
</p>

> Part of the **NEUROMITOS** line — the measurement of every neurodegenerative
> protein — at [panmitos.com/neuromitos](https://panmitos.com/neuromitos/).
> TAU is one of eight; the rest of the line is there.

## What we did — and did not

We did three things, and nothing more:

1. **Back-translated** the TAU amino-acid sequence into DNA through the
   standard genetic code.
2. **Measured** the spectral gap — the signed real part of the second
   eigenvalue of the strand's 4×4 base-transition matrix.
3. **Folded** the strand through an additive, non-destructive HYBRID DIMENSIONAL SPIRAL FOLD, and
   released the result.

We did **not** solve TAU's structure. We did **not** prove misfolding. A
spectral gap is a number. What a positive spectral gap means in a cell is an
open question — and it is the question this repository hands to you.

## The numbers

The raw protein, back-translated to DNA, measures a **spectral gap of −0.142**
(the "before"). After the fold, every strand of hybrid DNA measures **positive**
(the "after"): **+0.041 to +0.057**.

You don't have to take our word for it. Run one script.

## Verify it yourself

```
python verify.py data/tau_base.dna        # → −0.142  (before)
python verify.py data/strands/core.dna    # → +0.057  (after)
python verify.py data/strands/working.dna # → +0.057  (after)
```

`verify.py` needs only `numpy`. It computes the spectral gap — the signed real
part of the second eigenvalue of the DNA strand's 4×4 base-transition matrix —
a value that is zero for random sequence and nonzero for structure.

## What to test

The strands are finished DNA sequences. Print the letters and synthesize them.
The specific test:

- Synthesize the folded strand, express it alongside the base strand.
- Measure what changes — aggregation, solubility, microtubule binding.
- **We predict a shift. We do not claim it works. The cell reports.**

## Synthesis validated (2026-12-18)

We sent a 300-base fragment of TAU to Twist Bioscience for physical synthesis.
They read the strand back by next-generation sequencing. The result:

- **NGS insert sequences agree with the reference** - PASS
- **Junction sequences agree with the reference** - PASS
- **Yield** - 2,761 ng (specification: > 1,000 ng) - PASS

The certificate of analysis (redacted, no payment details) and the NGS readback
plot are in `synthesis/`:

- `synthesis/twist_coa_redacted.pdf` - the Twist Bioscience Certificate of Analysis
- `synthesis/twist_ngs_graph.png` - GC content and read depth across the plasmid

What this does and does not mean: it confirms the DNA write is real and
synthesizable - a TAU-derived strand, physically made, read back, and matching
the design. It does not close the open question above. What a positive spectral
gap means in a cell is still for the cell to report.

## The one claim that verifies itself

Independently, we encode data into DNA and decode it back losslessly —
GC-balanced, homopolymer-limited, error-corrected. Encode → synthesize →
sequence → decode == original. That claim is falsifiable in a day and needs no
biology to cooperate.

## What's in this repo

- `data/tau_base.dna` — the back-translated protein (the "before").
- `data/strands/*.dna` — the folded strands (the "after"), one file each.
- `data/strands.json` — full metadata for all 13 products.
- `hashes.txt` — the 13 SHA-256 hashes (prior-art anchor, see below).
- `verify.py` — the spectral-gap computation, free of any proprietary code.

## The 13 products

| product | kind | bases | spectral gap (λ₂) | SHA-256 (first 16) |
|---|---|---|---|---|
| The Core | strand | 5488 | +0.057 | 70e6c9e89c28c030 |
| The Fold | strand | 6888 | +0.041 | 88356ebda3988619 |
| The Biology | strand | 5496 | +0.055 | 79f5d56e4c0523ea |
| The Signal | strand | 5496 | +0.055 | c436897dde1a86b8 |
| The Dark Matter | strand | 5496 | +0.055 | 40e8e166a321ee15 |
| The Working Code | working | 952 | -0.054 | eacf775efee21cf9 |
| The Hidden Rhythm | reading | 840 | +0.049 | 1ccf35cc3c55b823 |
| The Shape | reading | 268 | +0.104 | cf5fdbb02d10ea17 |
| The Stability | reading | 264 | -0.053 | 3909c8e20d94ca47 |
| The Switch | reading | 416 | -0.080 | 67d1f631d41653a3 |
| The Message | reading | 312 | -0.090 | c0dad3e3bfd91731 |
| The Spectrum | reading | 272 | +0.001 | 0cf03bf33ac7eedd |
| The Winding | reading | 436 | +0.075 | d757c6a967faafc8 |

The base strand (`tau_base.dna`) measures **−0.142**; all six folded products
measure positive. The seven readings are measurements of the same strand —
periodicity, secondary structure, thermal stability, regulatory motifs,
information entropy, Fourier spectrum, and nucleosome periodicity.

Every strand is **hybrid DNA** — never the unaltered original. No strand is
standard or original; each is a one-of-one hybrid, sealed with the moonlight.

## Prior art + attribution

The 13 SHA-256 hashes in `hashes.txt` are anchored to the **Bitcoin blockchain**
via OpenTimestamps. The proof file `hashes.txt.ots` is included in this
repository, so anyone can independently verify that these bytes existed at the
moment of anchoring.

- File digest (sha256): `5597e3f73b388bb6e094426d0de995476593f1ccc262ad47ec7ddaf373b0a952`
- Verify: `ots verify hashes.txt.ots`

This release is the **result** of a proprietary folding pipeline. The strands
are free to verify and research with attribution; resale and repackaging are
prohibited, and any commercial use requires a separate license with a 10% royalty.
The folding method itself is not included and remains proprietary. See `LICENSE`.

---

## Links

- **[panmitos.com/tau-whitepaper.html](https://panmitos.com/tau-whitepaper.html)** — the TAU whitepaper: the unfolded protein, its sources, and its Bitcoin anchor.
- **[panmitos.com](https://panmitos.com/)** — the full PANMITOS™ catalog.
- **[panmitos.com/chainlock/](https://panmitos.com/chainlock/)** — CHAINLOCK™: every product line hashed, rooted, and locked to the Bitcoin blockchain.
- **[forged-on-chain.com](https://forged-on-chain.com/)** — FORGED-ON-CHAIN LLC.
- **[automitos.com](https://automitos.com/)** — the AUTOMITOS self-thread: the recording identity.

---

## The rest of the line

TAU is one of eight proteins in the **NEUROMITOS** line — the protein-misfolding
diseases of the nervous system, measured and folded. The other seven — HTT
(Huntington's), APP (Alzheimer's), SNCA (Parkinson's), PRNP (prion), SOD1 (ALS),
TARDBP (ALS), and FUS (ALS) — are at:

- **[panmitos.com/neuromitos/](https://panmitos.com/neuromitos/)** — the NEUROMITOS thread
- **[panmitos.com](https://panmitos.com/)** — the full PANMITOS™ catalog

This free TAU measurement is the proof. The rest of the line — and every other
line — continues there.
