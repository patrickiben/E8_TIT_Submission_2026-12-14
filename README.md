# Minimum scalar ciphertext length and E8 compression

Patrick Iben, Independent researcher · patrickiben@gmail.com · ORCID [0009-0005-2443-7973](https://orcid.org/0009-0005-2443-7973)

**Status:** submitted to *IEEE Transactions on Information Theory* on December 14, 2026 (Regular Manuscript, Coding and Decoding).

How does the choice of lattice geometry affect the length of a ciphertext? This paper compares scalar and E₈ compression in a uniform-matrix model.

**For a first reading**, open the interactive lab alongside the one-page reference. The study guide and reading companion follow the argument in more depth. The preprint gives the precise model and assumptions.

**[Read the preprint (PDF)](preprint/Iben_2026_Minimum_scalar_ciphertext_length_and_E8_compression.pdf)** · [Open the interactive lab](https://patrickiben.github.io/E8_TIT_Submission_2026-12-14/)

[One-page reference](education/teaching/E8_QC14_One_Pager.pdf) · [Study guide](education/teaching/E8_QC14_Study_Guide.pdf) · [Reading companion](education/teaching/E8_QC14_Companion.pdf) · [Slides](education/teaching/E8_QC14_Slides.pdf)

## Abstract

We determine the minimum ciphertext length for coefficientwise scalar decoding at a decryption failure target of 2^-128 in a rank-three variant of the Module-Lattice-Based Key-Encapsulation Mechanism. The model uses an independent uniform public matrix, independent centered binomial coefficients, and deterministic compression with a positive integer width for each polynomial. For every fixed message, averaged over keys and encryption randomness, all 40,920 scalar width allocations through 1,056 bytes exceed the target. The usual scalar widths at 1,088 bytes give failure probability below 2^-144. A stride-32 E8 encoding gives failure probability below 2^-130.94 at 992 bytes under the same law, a saving of 96 bytes from the scalar minimum. The proof conditions on the first compression error, controls the resulting input law of the second compressor, and bounds the overlap of bit errors where a single-coordinate bound is insufficient. In a separate model with independent compression errors, the crossing probabilities of two geometrically equivalent decoding directions differ by a factor greater than 60,000 for every encoded byte.

## Contents

| Path | What it is |
|---|---|
| `preprint/` | The manuscript PDF as submitted |
| `PROPOSED_E8_QC14.tex`, `PROPOSED_E8_QC14.pdf` | Manuscript source and PDF as uploaded |
| `e8-mlkem-supplement.tar.gz` | Supplement: programs, measurements, and `reproduce.sh`, which reruns the complete check (see its README) |
| `education/teaching/` | Educational companions: companion (plain and interleaved), study guide, slides, one-pager, and the interactive lab |
| `prior_publication/` | Prior-publication statement and the earlier Zenodo preprint ([10.5281/zenodo.25017483](https://doi.org/10.5281/zenodo.25017483)) |
| `SUBMITTED_Reviewer_PDF_11a8b5f9.pdf` | The reviewer PDF the journal portal built from these files |
| `E8_TIT_cover_letter.txt`, `PORTAL_SHEET.md` | Cover letter and portal entries |
| `SHA256SUMS` | SHA-256 of every file |

## Verify and reproduce

    shasum -a 256 -c SHA256SUMS
    tar -xzf e8-mlkem-supplement.tar.gz
    cd e8-mlkem-supplement
    sh reproduce.sh "$HOME/e8-new-run"

The supplement README lists the tested platform and requirements.

## AI disclosure

Section 13 of the manuscript names the AI tools used and what they assisted with. The author is responsible for the work.
