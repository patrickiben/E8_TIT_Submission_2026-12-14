# Study Guide and Transfer Workbook: Minimum Scalar Ciphertext Length and E8 Compression

Standalone workbook locked to frozen manuscript `PROPOSED_E8_QC14.tex` (SHA-256 `2d9f0068bf3b1db3591f0c391fc9b6e041944e1eb3994b61c3c0de7c8a9a3fc5`).

## The Reliability Decision

The paper compares two ways to recover a fixed message after rounding. Both use a rank-three experiment with an independent uniform public matrix and independent short inputs. The scalar reliability floor rules out every allowed width allocation through 1,056 bytes. The standard-width scalar choice meets the target at 1,088 bytes. The lattice construction meets it at 992 bytes. The reduction from the specified scalar minimum is 96 bytes.

## Global Boundaries (What This Paper Does Not Claim)

- The size minimum applies to the specified scalar rule and one positive width per entire polynomial.
- The reliability bounds average over keys. The guarantee for an individual key remains open.
- The experiment uses an independent uniform public matrix and independent short inputs. A concrete seed generator needs its own justification.
- The directional crossing comparison uses a separate model with independent errors. Its ratios are for crossings in chosen directions.
- The result concerns reliability of the specified variants. Attack cost, security proofs, and changes to the standard are separate questions.
- The timing and instruction checks apply to selected builds and machines. They give no universal speed or leakage guarantee.

## 1. Plain-English Visual Glossary

- **Bit, byte, and message error:** A switch is a bit. A byte is eight switches. Here a message error means that at least one output bit differs from the sent bit.
- **Ciphertext and key:** A ciphertext is the string sent after hiding a message. A key supplies information used to recover it. The theorem averages over how keys and fresh draws are made.
- **Rank, polynomial, and width:** Think of rank as the count of the first lists. A polynomial is stored as a list of numbers called coefficients. Width tells how many bits store one coefficient.
- **Scalar and lattice decoders:** A scalar decoder reads one place at a time. A lattice decoder compares a group with the points in a regular grid of legal patterns.
- **Face and projection:** A face is a wall between candidate points. A projection measures the amount of a move in the direction across that wall.
- **Parity and a shift:** Parity is the evenness or oddness of a count. A shift moves every entry by a common amount.
- **Uniform draw and short draw:** A fair dial gives each mark equal chance. A centered binomial input here gives more weight to modest values near zero.
- **Rounding and residual:** Place a mark closer to one of two ticks. The residual is the signed difference between its stored tick and its input.
- **Lower floor and upper ceiling:** The floor is a quantity no greater than the unknown rate. The ceiling is a quantity no less than that rate. Either can settle a one-sided target.
- **Conditional probability:** Circle the rows with the fixed condition. The conditional probability divides the desired mass inside this circle by the total mass inside it.
- **Bin, block, and pivot:** A bin is a group of inputs having the same rounded label. A block is a shorter consecutive group inside that bin. A pivot is one label left open so it can adjust the total.
- **Residue and a circular sum:** Put one mark at each possible remainder on a dial. Addition that passes the last mark wraps back to the start. A cyclic convolution tabulates the weights of these sums.
- **Tail and moment:** A tail combines the masses past a cutoff. A moment combines weights after applying a given function to each value. Here an exponential moment gives more weight to larger signed values.
- **Two events at once:** The intersection means both events occur on the same draw. When calculating failure across bits, subtracting an upper bound on shared cases can protect a lower bound.
- **Regular inputs and arithmetic channels:** The public matrix acts through smaller arithmetic pieces. A regular short vector leaves at least one useful entry in every piece.
- **Median and range:** Sort the observed values. The middle is the median. The smallest and largest give the ends of the range.

## 2. Twelve Self-Contained Sequential Lessons

### Lesson 1. Define the event and the width family
**In the paper:** Section 1 (Passage 1), Section 1 (Passage 2), Section 1 (Passage 3).
**Big idea:** A single wrong bit is a failed message. Fix all message bits before drawing keys and fresh inputs.
**Plain-English picture:** A sealed string has four equally long lists. Choose the width of one whole list at a time.
**How the proof works:** Add the four positive widths and multiply by 32 bytes. The number of shorter allocations follows from the four strictly increasing partial sums.
**Pitfall:** A width change within one list and a zero-width list are outside this family. Do not attach a ciphertext minimum to a larger family.
**Worked self-check:** In a toy layout each of four polynomials has 16 coefficients. What is the ciphertext byte length for widths (2, 3, 1; 4)? **Answer:** The widths sum to 2 + 3 + 1 + 4 = 10 bits per coefficient slot. Across 16 coefficients that gives 160 bits, or 20 bytes. Moving one bit from the second polynomial to the third leaves the 20-byte length unchanged.

### Lesson 2. Locate both sides of the target
**In the paper:** Section 1 (Passage 3), Section 1 (Passage 4).
**Big idea:** At 1,088 bytes the scalar upper bound clears the target. Every shorter scalar width tuple is ruled out by a lower bound.
**Plain-English picture:** A floor can rule out a design while a ceiling can admit it. Place the target between the two to see which claims are decided.
**How the proof works:** The lattice construction clears the same threshold at 992 bytes. The distance from the proved scalar minimum is 96 bytes. The two-sided comparison at exactly 992 bytes is retained as a separate stronger statement about that tuple.
**Pitfall:** Separate a certified minimum for the scalar family from a feasible size for the lattice design. The proof does not establish the minimum lattice size.
**Worked self-check:** A design family has a reliability target of 2^-128. Allocation A has a certified upper bound of 2^-144. Allocation B has a certified lower bound of 1.5657 * 2^-128. Which allocation clears the target and which is excluded? **Answer:** Allocation A clears the target because its upper bound 2^-144 lies strictly below 2^-128. Allocation B is excluded because its lower bound exceeds 2^-128 by a factor of 1.5657 (about 0.65 bits).

### Lesson 3. Keep the shared randomness
**In the paper:** Section 1 (Passage 5), Section 1 (Passage 6), Section 4 (Passage 14), Section 4 (Passage 15).
**Big idea:** Both rounding steps see quantities derived from a shared public calculation.
**Plain-English picture:** Circle the rows of a table that give the same first error. Then inspect the last inputs left in those rows.
**How the proof works:** The uniform-matrix calculation conditions on the first rounding. The independent-error model instead supplies fresh draws from error bags. That model is used for the directional comparison.
**Pitfall:** The same individual error counts can correspond to different joint chances. The comparison law needs a proved connection to the decisive event.
**Worked self-check:** Why can two compressors that each look nearly unbiased marginally still produce correlated errors when fed from the same public matrix product A^T r + e_1? **Answer:** Because fixing the first rounding residual selects a restricted subset of underlying short vectors and public products, which shifts the conditional distribution entering the second compressor.

### Lesson 4. Read a byte as a group
**In the paper:** Section 1 (Passage 7), Section 2 (Passage 9), Section 2 (Passage 10), Section 3 (Passage 11), Section 3 (Passage 13).
**Big idea:** The lattice decoder selects a nearest legal pattern for an eight-place group.
**Plain-English picture:** A short arrow from a sent point may stay inside its walls. A large enough arrow in a chosen direction can cross a wall.
**How the proof works:** The code uses an even parity pattern with a common shift. A proof compares directions after accounting for the offset introduced when the codeword was rounded.
**Pitfall:** An equal distance to two walls does not imply equal crossing risk. A strict crossing and a boundary tie have different roles.
**Worked self-check:** What is the smallest even integer that is at least 3,327? **Answer:** It is 3,328. Because a sparse inner-product score can take only even values, the odd integer 3,327 carries zero mass, so raising the cutoff from 3,327 to 3,328 changes no probability mass.

### Lesson 5. Aggregate directional evidence
**In the paper:** Section 5 (Passage 16), Section 5 (Passage 17), Section 6 (Passage 18), Section 6 (Passage 19), Section 7 (Passage 20), Section 7 (Passage 21), Section 8 (Passage 22).
**Big idea:** The proof controls signed noise terms before measuring a tail.
**Plain-English picture:** Place several rulers against a grid. Their marks can stand at the same distance while the arrows point toward them with different frequency.
**How the proof works:** The proof groups directions by a rule that controls their noise contributions. A sum over all representative classes then gives an upper estimate for any crossed wall.
**Pitfall:** A sparse example cannot stand in for a whole group unless its probability is a valid upper bound for that group.
**Worked self-check:** Two isometric dense lattice directions in Model B at 1,088 bytes have equal Euclidean length. Does equal geometric length guarantee equal wall-crossing probability? **Answer:** No. Discrete centered-binomial noise is anisotropic, and in Model B at rank three and (10, 4) the two directions d_3 and d_5 differ in crossing probability by a factor exceeding 60,000 for every byte.

### Lesson 6. Prove the full lattice message bound
**In the paper:** Section 10 (Passage 26), Section 10 (Passage 27), Section 10 (Passage 28), Section 10 (Passage 29), Section 10 (Passage 30), Section 10 (Passage 31), Section 10 (Passage 32).
**Big idea:** Every failed lattice message contributes at least one wall event.
**Plain-English picture:** A short checklist has one place for each block and wall pair. If a wrong message occurs, at least one box must be checked.
**How the proof works:** The proof uses the conditional input law for regular draws and charges exceptional cases separately. It also uses a shift rule that works for every stored byte.
**Pitfall:** The scalar and lattice calculations share inputs but use different event bounds. A one-bit floor does not give the upper bound for all lattice bytes.
**Worked self-check:** In Table 7, the five strata under upward-rounded 2^-192 ceilings sum to 557,670,164 units of 2^-160. How does 557,670,164^100 < 2^2906 prove the failure rate is below 2^-130.94? **Answer:** Taking 100th roots gives 557,670,164 < 2^29.06, so dividing by 2^160 yields a bound strictly below 2^(29.06 - 160) = 2^-130.94.

### Lesson 7. Convert a scalar failure to a noise condition
**In the paper:** Section 11 (Passage 33), Section 11 (Passage 34), Section 11 (Passage 35).
**Big idea:** The error events for the two starting bits share a sufficient interval.
**Plain-English picture:** Draw the residues in a circle and mark both wrong-output sets. The region marked both ways forces an error whichever bit was sent.
**How the proof works:** The subtraction removes the shared term. For a regular short vector every small arithmetic channel stays active, leaving a uniform public product in each channel.
**Pitfall:** The sufficient common interval supports a lower bound. A necessary test that covers both bits supports an upper bound.
**Worked self-check:** For a single bit in ML-KEM with modulus q = 3,329, why does the common failure interval I_0 = {833, ..., 2496} force a decoding error regardless of whether 0 or 1 was sent? **Answer:** Because centering the decoded threshold at floor(q/2) = 1,664 makes both message-0 and message-1 rounding flips occur whenever the modular noise falls inside I_0, giving a message-independent sufficient event for lower bounds.

### Lesson 8. Account for losses at fine widths
**In the paper:** Section 11 (Passage 36), Section 11 (Passage 37), Section 11 (Passage 38), Section 11 (Passage 39).
**Big idea:** Full rounding groups with nonzero multipliers leave many independent choices for the last input.
**Plain-English picture:** After fixing the first residual, set aside the groups with too few usable terms. Among the rest, uneven waves on the circle have a bounded effect.
**How the proof works:** A floor on the conditional mass carries a comparison event to the true law. Deduct shortages and lost-channel cases. The lost-channel charge can use an exponential weight to account for the joint tail.
**Pitfall:** The joint charge must cover cases that both lose a channel and reach the interval. Two original marginal probabilities cannot be multiplied without justification.
**Worked self-check:** In a fine scalar allocation, why can we not simply multiply the marginal probability of a non-regular short vector by the marginal bit-error probability? **Answer:** Because the non-regular event and the rounding-error event share the same short-vector draw. Section 11.2 bounds their joint intersection directly via exponential tilting instead of assuming independence.

### Lesson 9. Handle overlap and coarse widths
**In the paper:** Section 11 (Passage 40), Section 11 (Passage 41), Section 11 (Passage 42), Section 11 (Passage 43).
**Big idea:** Pairwise corrections prevent bit errors from being counted twice. Coarse widths can instead leave enough free digits to find a direct lower bound.
**Plain-English picture:** For fine widths, walk alternate pairs round an even cycle. For coarse widths, hold a bin label fixed and still move its hidden digit within a small block.
**How the proof works:** One method subtracts pairwise ceilings from a sum of bit floors. The coarse methods choose a pivot bin, control its offset, and retain free variability inside the remaining groups.
**Pitfall:** The coarse pivot probability and required counts are real parts of the total lower bound. The one-bit and pairwise arguments use separate conditions.
**Worked self-check:** Suppose 256 bit events each have a lower bound of 0.0001 and all C(256, 2) = 32,640 pairs have an overlap upper bound of 10^-9. What Bonferroni lower bound follows? **Answer:** 256 * 0.0001 - 32,640 * 10^-9 = 0.0256 - 0.00003264 = 0.02556736.

### Lesson 10. Check the width census and its arithmetic
**In the paper:** Section 11 (Passage 44), Section 11 (Passage 45), Appendix E (Passage 55), Appendix E (Passage 56), Appendix H (Passage 60), Appendix I (Passage 61), Appendix I (Passage 62).
**Big idea:** The upper certificate at the working scalar size and the lower certificate through every shorter size complete the minimum proof.
**Plain-English picture:** Put a tag on each ordered tuple. When a permutation preserves the law, reuse the value while still counting each tagged tuple once.
**How the proof works:** Directed rounding preserves lower bounds in the cyclic sums. The upper proof sums over all possible counts of lost channels and covers both bit values. A second lower computation tests the threshold with another way to account for exceptional inputs.
**Pitfall:** A successful same-law recomputation checks the arithmetic. It does not verify the formal proof or a concrete seed generator in a deployed implementation.
**Worked self-check:** How many ordered positive integer 4-tuples (d_{u,1}, d_{u,2}, d_{u,3}; d_v) have sum at most 33 (ciphertext length at most 1,056 bytes)? **Answer:** Their four strict partial sums choose 4 distinct integers from {1, ..., 33}, giving C(33, 4) = 40,920 ordered allocations.

### Lesson 11. Compare correctness and speed separately
**In the paper:** Section 12 (Passage 47), Section 12 (Passage 48), Section 13 (Passage 49), Appendix G (Passage 58), Appendix G (Passage 59).
**Big idea:** A proof about which string is recovered, a binary instruction audit, and a timing campaign answer different questions.
**Plain-English picture:** Look at three sheets, one of possible recovered words, one of instruction paths, and one of measured times. Each has its own evidence.
**How the proof works:** The observed vector speed for a small decoder call does not imply a faster complete call. The full operation has additional steps. The measurements concern selected implementations and machines.
**Pitfall:** Moving from an analyzed binary to another build or machine can change the evidence. The mathematical statement has its own specified law.
**Worked self-check:** At rank four and (10, 4), complete decapsulation ran at least 5,000 ns slower per call than the (11, 5) E_8 runs (and at least 4,900 ns slower than the (11, 5) standard baseline), while the entire isolated E_8 decoder takes about 150 ns (NEON) or 1,360 ns (non-vector) and shifted by less than 5 ns. What can and cannot be concluded? **Answer:** The slowdown did not arise from slower isolated E_8 decoding, and encapsulation actually ran faster in every cycle; however, the cause inside the compiled decapsulation binaries remains unidentified on this data.

### Lesson 12. Read the mathematical appendices
**In the paper:** Appendix A (Passage 50), Appendix B (Passage 51), Appendix C (Passage 52), Appendix C (Passage 53), Appendix D (Passage 54), Appendix F (Passage 57).
**Big idea:** The appendices justify the face test, sign symmetries, numerical prices, and scope of the comparison.
**Plain-English picture:** Groups of walks can revisit the same legal point. Count unique points or directions before assigning a price.
**How the proof works:** The geometry establishes legal patterns and the way one class of moves reaches others. Separate calculations test higher moments and control strict exits. The smoothing example concerns a separate lattice sum.
**Pitfall:** A theorem about a geometric sum and a theorem about the chance of a wrong message use different hypotheses and conclusions.
**Worked self-check:** One draw gives either sign of one equally often. Another gives zero most of the time and either sign of two with total chance one quarter. What are the second and fourth moments? **Answer:** Both second moments are one. The fourth moments are one and four. The rare large value matters more after the second squaring.

## 3. Core Mechanisms and Verified Results Summary

| Component | Length / Scope | Certified Bound or Observation | Evidence Class |
|---|---|---|---|
| Finite Geometry & Allocation Count | 240 E8 roots; C(33,4) = 40,920 tuples | 6 opposite-pair root classes (120 pairs, 40 Lean 4 theorems); 41 fine reps + coarse branch | ANALYTIC |
| Scalar Converse (Theorem 1, Section 11) | 40,920 allocations <= 1,056 B (Model U) | >= 1.5657 * 2^-128 (+0.65 bits) at (9,10,10;4); coarse >= 10.714441 * 2^-128 | MODELED_LOCKED |
| Scalar Feasible Witness (Theorem 1, Section 11.5) | 1,088 B at (10,10,10;4) (Model U) | < 2^-144 (exact rational 129-stratum sum: 2^-144.674) | MODELED_LOCKED |
| Stride-32 E8 Construction (Theorem 2, Section 10) | 992 B at (9,9,9;4) (-96 B, Model U) | < 2^-130.94 (557,670,164 units of 2^-160; 557,670,164^100 < 2^2906) | MODELED_LOCKED |
| Model B Directional Asymmetry (Section 6) | 1,088 B, independent-error law | Isometric dense faces d_3 vs d_5 differ by > 60,000x per byte | MODELED_LOCKED |
| Apple M4 Max Timings (Section 12, Appendix G) | 5 cycles, 70 batches (2,485 runs) | Rank-3 (9,4) NEON +0.76%; Rank-4 (10,4) decap >= 5,000 ns vs (11,5) E8 (>= 4,900 ns vs std baseline; cause unidentified) | MEASURED_DATED |

## 4. Locked 12-Item Transfer and Boundary Assessment

- **T01 (CORE):** Which length is the minimum for the specified scalar family, and what length does the E8 construction attain? **Answer key:** The scalar minimum is 1,088 bytes. The lattice construction meets the same target at 992 bytes. The reduction is 96 bytes.
- **T02 (CORE):** Why does a proof of the scalar minimum need both an upper and a lower probability bound? **Answer key:** A lower bound above the target excludes shorter scalar allocations. An upper bound below the target admits the specified allocation at 1,088 bytes.
- **T03 (CORE):** Why keep the first rounding error fixed while bounding the last input? **Answer key:** The two rounds use a common public calculation. Conditioning on the first residual restricts the possible last inputs. The proof needs a comparison inside those restricted groups.
- **T04 (CORE):** Why subtract pairwise overlap in a message-level lower bound? **Answer key:** Two bit errors can occur on the same draw. Adding single-event floors can double count draws. Subtracting a ceiling on every pairwise overlap makes a valid lower bound.
- **T05 (BOUNDARY):** Does the scalar minimum cover arbitrary different widths at every position within one polynomial? **Answer key:** The family uses one positive width per whole polynomial. Varying widths within a polynomial lies outside it.
- **T06 (BOUNDARY):** Can a key chosen after the experiment be guaranteed to satisfy the average failure bound by itself? **Answer key:** The theorem averages over keys. It also bounds the average after taking a worst message at each key. Neither is a bound for a chosen individual key.
- **T07 (BOUNDARY):** Does the size result supply the failure probability of a specific seed generator or prove resistance to attack? **Answer key:** The result assumes a uniform public matrix and independent short inputs. A generator or attack claim requires separate evidence.
- **T08 (BOUNDARY):** Does the ratio above sixty thousand compare full messages in the deterministic 992-byte experiment? **Answer key:** It concerns directional crossings for each byte in the separate independent-error model at 1,088 bytes. The events and input law differ.
- **T09 (TRANSFER):** Four positive widths sum to at most 6 in a toy family. How many ordered tuples are there? **Answer key:** Choose four positions out of the six available partial sums. The number is 15. Each choice has one unique width tuple.
- **T10 (TRANSFER):** Two possible errors have floors of 0.04 and 0.03. Their intersection has mass at most 0.01. What floor follows for any error? **Answer key:** At least 0.06. Add the two floors to get 0.07 and subtract the upper bound on overlap.
- **T11 (TRANSFER):** A proposed device needs a failure rate at most 0.005. One design has a ceiling of 0.004. Another has a ceiling of 0.006. Which designs clear or miss the target on this evidence? **Answer key:** The first clears it. The second is undecided. A ceiling above the target is compatible with true rates on both sides. To establish a miss, prove a floor above the target.
- **T12 (TRANSFER):** A rounded-down mass table keeps 960 of 1,000 units and puts 15 in a chosen tail. How large can the true tail be using only that information? **Answer key:** It is at most 55 per thousand. Add all 40 unallocated units to the 15 retained tail units. Its floor is 15 per thousand.

### Four-Criterion One-Sentence Teach-Back Rubric

- **CLAIM:** Give the 1,088-byte scalar minimum and the attained 992-byte lattice length.
- **EVIDENCE:** Name deterministic rounding and the common input law.
- **BOUNDARY:** Keep the scalar width family and the average over keys explicit.
- **TRANSFER:** Explain that a new design with a different scope needs its own bounds.

## 5. Complete 62-Passage Reading Index

- **Passage 1** (Section 1, lines 53-73): What counts as a successful recovery
- **Passage 2** (Section 1, lines 74-91): What may change when bits are redistributed
- **Passage 3** (Section 1, lines 92-109): Why the scalar minimum needs two directions
- **Passage 4** (Section 1, lines 110-148): A target between two bounds
- **Passage 5** (Section 1, lines 149-175): The same budget can carry different mixtures
- **Passage 6** (Section 1, lines 176-186): The shared source of rounding
- **Passage 7** (Section 1, lines 187-209): A direction that looks the same
- **Passage 8** (Section 1, lines 210-227): What earlier work supplies
- **Passage 9** (Section 2, lines 228-238): Using all eight positions
- **Passage 10** (Section 2, lines 239-260): A near wall and a sure crossing
- **Passage 11** (Section 3, lines 261-284): Signs from seven labels
- **Passage 12** (Section 3, lines 285-308): A map in two coordinate systems
- **Passage 13** (Section 3, lines 309-328): Reading the diagram in both directions
- **Passage 14** (Section 4, lines 329-343): How the errors combine
- **Passage 15** (Section 4, lines 344-363): Three ways to model the same machine
- **Passage 16** (Section 5, lines 364-373): Why the stride matters
- **Passage 17** (Section 5, lines 374-397): Making a table of one score
- **Passage 18** (Section 6, lines 398-428): Hold the cutoff still
- **Passage 19** (Section 6, lines 429-441): A byte can move the wall
- **Passage 20** (Section 7, lines 442-474): Counting opposite directions once
- **Passage 21** (Section 7, lines 475-484): One extra endpoint
- **Passage 22** (Section 8, lines 485-505): Building a bound for the whole message
- **Passage 23** (Section 8, lines 506-540): Equal space on the wire
- **Passage 24** (Section 9, lines 541-562): A bit that must flip
- **Passage 25** (Section 9, lines 563-577): A shortcut that misses the risk
- **Passage 26** (Section 10, lines 578-613): Read the budget by columns
- **Passage 27** (Section 10, lines 614-630): One test for every byte
- **Passage 28** (Section 10, lines 631-646): Inside a rounding group
- **Passage 29** (Section 10, lines 647-667): From mixing to a safe multiplier
- **Passage 30** (Section 10, lines 668-683): Leaving a gap in the sum
- **Passage 31** (Section 10, lines 684-703): What the missing terms pay for
- **Passage 32** (Section 10, lines 704-729): Losses that a minimum must pay
- **Passage 33** (Section 11, lines 730-746): From a rounded number to an incorrect bit
- **Passage 34** (Section 11, lines 747-757): What survives the subtraction
- **Passage 35** (Section 11, lines 758-778): When the public mixing leaves all choices
- **Passage 36** (Section 11, lines 779-792): Keep the choices inside a rounding group
- **Passage 37** (Section 11, lines 793-823): How mixing gives a floor on each residue
- **Passage 38** (Section 11, lines 824-838): Which losses belong in a lower bound
- **Passage 39** (Section 11, lines 839-864): Pay only for a rare channel loss that matters
- **Passage 40** (Section 11, lines 865-904): When many bits can fail on the same draw
- **Passage 41** (Section 11, lines 905-920): Where variability survives coarse rounding
- **Passage 42** (Section 11, lines 921-944): Why the largest grid makes a good pivot
- **Passage 43** (Section 11, lines 945-974): Combining a coarse source of free digits with a pivot
- **Passage 44** (Section 11, lines 975-1008): How the scalar design at the next length clears the target
- **Passage 45** (Section 11, lines 1009-1019): A complete list of shorter choices
- **Passage 46** (Section 11, lines 1020-1041): Reading the smallest certified margin
- **Passage 47** (Section 12, lines 1042-1055): Repairing odd parity
- **Passage 48** (Section 12, lines 1056-1064): What a compiled program can show
- **Passage 49** (Section 13, lines 1065-1133): Putting a name to the evidence
- **Passage 50** (Appendix A, lines 1134-1151): Why the nearest walls suffice
- **Passage 51** (Appendix B, lines 1152-1178): One orbit with several noise laws
- **Passage 52** (Appendix C, lines 1179-1193): What equal spread can hide
- **Passage 53** (Appendix C, lines 1194-1213): A second route to an upper bound
- **Passage 54** (Appendix D, lines 1214-1248): When a crossing costs a byte
- **Passage 55** (Appendix E, lines 1249-1266): Where the missing probability goes
- **Passage 56** (Appendix E, lines 1267-1281): Counting sums around a circle
- **Passage 57** (Appendix F, lines 1282-1314): A different question about a lattice
- **Passage 58** (Appendix G, lines 1315-1348): Timing one small piece
- **Passage 59** (Appendix G, lines 1349-1395): Timing the full operation
- **Passage 60** (Appendix H, lines 1396-1423): Why a simple estimate stops early
- **Passage 61** (Appendix I, lines 1424-1440): Testing several zeros at once
- **Passage 62** (Appendix I, lines 1441-1454): The last rare event
