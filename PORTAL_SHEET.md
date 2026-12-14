# T-IT submission sheet: "Minimum scalar ciphertext length and E8 compression"

Portal: https://ieee.atyponrex.com/journal/t-it

Source: sealed closure `/Users/patrickiben/Documents/E8_QC14_G14fix_Closure_2026-12-14`, seal `RESEARCH_OUTPUT.sha256.json` = `be686d85e57fd1190146583e6087ffe86f0e940f348f7c231ad598babae25991`. The two upload files below are byte-identical copies of the sealed ones. `SHA256SUMS` in this folder lists all three upload files.

## Your answers (14 December 2026)

| Item | Answer | Where it goes |
|:--|:--|:--|
| ORCID | https://orcid.org/0009-0005-2443-7973 | Portal author profile, and the cover letter header |
| "This paper is posted on the arXiv." | No | Cover letter, checkbox format |
| "Reviewers can deploy AI models to help them evaluate this paper." | Yes | Cover letter, checkbox format |

The T-IT Information for Authors asks for the two answers "either in the cover letter or at the beginning of the manuscript". They are in the cover letter, so the frozen manuscript stays unchanged.

## Files to upload

| Upload as | File in this folder | Bytes | SHA-256 |
|:--|:--|:--|:--|
| Manuscript (single column, 35 pages) | `PROPOSED_E8_QC14.pdf` | 393,102 | `4d0bb74f4904bb0d39a88407dd40fcbaa867c751d3231d679c5d5185a894d937` |
| Supplementary material | `e8-mlkem-supplement.tar.gz` | 2,471,252 | `f9ddffb16a455ec7dba618df500c4f18c145f6e9752e8d70a2fc471ae6382afb` |
| Cover letter (upload, or paste into the text box) | `E8_TIT_cover_letter.txt` | see `SHA256SUMS` | see `SHA256SUMS` |

Do not upload `e8-mlkem-witness.tar.gz` from the closure. The paper does not refer to it, and T-IT requires that all supplementary material be referred to in the paper. The supplement is referred to in the Code and data availability section.

## Text fields

Title:

    Minimum scalar ciphertext length and E8 compression

Abstract (plain text, 165 words; T-IT limit 250; identical in wording to the PDF):

    We determine the minimum ciphertext length for coefficientwise scalar decoding at a decryption failure target of 2^-128 in a rank-three variant of the Module-Lattice-Based Key-Encapsulation Mechanism. The model uses an independent uniform public matrix, independent centered binomial coefficients, and deterministic compression with a positive integer width for each polynomial. For every fixed message, averaged over keys and encryption randomness, all 40,920 scalar width allocations through 1,056 bytes exceed the target. The usual scalar widths at 1,088 bytes give failure probability below 2^-144. A stride-32 E8 encoding gives failure probability below 2^-130.94 at 992 bytes under the same law, a saving of 96 bytes from the scalar minimum. The proof conditions on the first compression error, controls the resulting input law of the second compressor, and bounds the overlap of bit errors where a single-coordinate bound is insufficient. In a separate model with independent compression errors, the crossing probabilities of two geometrically equivalent decoding directions differ by a factor greater than 60,000 for every encoded byte.

Index terms (8 words; T-IT asks for five to ten):

    E8 lattice; deterministic rounding; ciphertext compression; decoding errors
