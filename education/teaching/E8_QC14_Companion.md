# When does a shorter ciphertext still work?

The P prefix numbers each manuscript passage for the source map. Use the displayed passage number and section to find the same reading in the PDFs and interactive studio. Locked to frozen manuscript PROPOSED_E8_QC14.tex (SHA-256 2d9f0068bf3b1db3591f0c391fc9b6e041944e1eb3994b61c3c0de7c8a9a3fc5). Practice examples use small, illustrative numbers.

The paper compares two ways to recover a fixed message after rounding. Both use a rank-three experiment with an independent uniform public matrix and independent short inputs. The scalar reliability floor rules out every allowed width allocation through 1,056 bytes. The standard-width scalar choice meets the target at 1,088 bytes. The lattice construction meets it at 992 bytes. The reduction from the specified scalar minimum is 96 bytes.

The size minimum applies to the specified scalar rule and one positive width per entire polynomial.
The reliability bounds average over keys. The guarantee for an individual key remains open.
The experiment uses an independent uniform public matrix and independent short inputs. A concrete seed generator needs its own justification.
The directional crossing comparison uses a separate model with independent errors. Its ratios are for crossings in chosen directions.
The result concerns reliability of the specified variants. Attack cost, security proofs, and changes to the standard are separate questions.
The timing and instruction checks apply to selected builds and machines. They give no universal speed or leakage guarantee.

## Reading the argument passage by passage

### P01. What counts as a successful recovery
**Where we are:** Section 1, manuscript lines 53-73.
**What the passage is doing:** The opening sets a shared reliability target and asks how short two forms of ciphertext can be. It also previews a separate example about directions.
**In ordinary language:** The sender hides a message in a string. The receiver has a secret key and tries to recover the same bits. Here one wrong bit counts as a failed message. A narrower format sends fewer bits and forces more rounding. That can raise the chance of a mistake. We want to know which designs still meet a fixed risk target.

The paper holds the law of the random inputs fixed. It compares one rule that reads each place alone with one rule that reads a group. The first part of the answer rules out all shorter choices in the stated family. A separate result shows that the group rule meets the same target at a shorter size. Those are different proof tasks. One needs a floor on a probability. The other needs a ceiling.

A reading path. Start by marking the event in each result. In the size comparison the event is any wrong bit. In the example about walls it is a particular crossing. Later the timing table changes the object again. It records time on selected machines. A common word like error can obscure these shifts. Write the event or outcome down before trying to compare rates. The reader can then ask whether the two rates live on the same set of draws.

What the receiver sees. A ciphertext is the string sent after the sender hides the data. The secret key lets the receiver undo most of that change. A little noise remains. A decoder turns the result into a guess about the original message. A scalar decoder reads one place at a time. A lattice is a regular grid of points. A lattice decoder can inspect a whole group and choose a nearby legal point. Both receivers here have the same task. Neither gets to ask for another copy of a damaged byte.
**Evidence status:** Interpretive. This passage sets the reading question and its context.
**Do not accidentally conclude:** The example about two directions uses a model with fresh independent error draws. Keep its result about crossing a line separate from the result about the failure of a message. The size comparison applies to the stated family and input law.
**Try it:** A toy receiver gets the last bit wrong and all other bits right. What value does the paper assign to the message failure event? Answer: It assigns one. The number of bits that happen to be right does not alter that indicator.

### P02. What may change when bits are redistributed
**Where we are:** Section 1, manuscript lines 74-91.
**What the passage is doing:** The introduction fixes one positive width for a whole polynomial at a time. The first three widths may differ. The last width belongs to a fourth polynomial.
**In ordinary language:** A width says how many bits are kept for a coefficient. Imagine four lists, all equally long. You may choose a width for each list. Every entry inside a list uses that same choice. This gives a wider family than a rule that forces the first three widths to match.

The total size adds the four widths and multiplies by the length of one list. Changing one width by a single bit adds a fixed number of bytes. Moving a bit between two lists keeps the total length fixed. It can change the noise that the receiver sees. An argument about one such move does not settle the whole budget. This is why the proof scans ordered choices. It also proves where symmetry between the first three lists lets it reuse cases.

One quantity at a time. Think of shelves of equal length. Width is the depth of a shelf. Moving depth between shelves changes what each one can hold. It keeps total volume fixed. A reliability theorem has to rule out the full set of shelves allowed by the budget. A successful design is one example from that set. A minimum needs that example and a proof that every smaller choice in the family misses.

Comparing columns. A log in base two tells how many doublings would take one to a given number. A negative log calls for halvings instead. When you scan across a row, mark the scalar lower endpoint and the lattice upper endpoint first. A clear gap in that order proves a strict comparison within the same model. Next check whether the desired target lies between the two marks. One code can beat the other while both pass a loose target or both miss a tighter one.
**Evidence status:** Definition. These terms fix how the experiment counts outcomes.
**Do not accidentally conclude:** The family uses positive widths. Removing a list altogether would define a different family. Allowing one choice per coefficient would also change the question. Those options require their own analysis.
**Try it:** In a toy layout each of four lists has 16 entries. What is the byte length for widths two, three, one, and four? Answer: The widths sum to 10. There are 160 bits and hence 20 bytes. Moving a bit from the second width to the third leaves the byte count unchanged.

### P03. Why the scalar minimum needs two directions
**Where we are:** Section 1, manuscript lines 92-109.
**What the passage is doing:** The scalar theorem gives a floor at every shorter allocation and a ceiling for a specific allocation at the claimed minimum. Both statements use the same law.
**In ordinary language:** To prove a proposed minimum, think of trying every smaller container. A floor above the target rules out a container. A ceiling below the target proves that a chosen container works. The paper proves both sides for its scalar format. Its width choices are discrete. The last budget that must be ruled out is one step below the proposed minimum.

The error event is any error in a fixed message. The draws for the key and the fresh randomness supply its chance. The boundaries for all fixed messages use the same numbers. For the upper bound the full proof also uses one event that covers every message when the key is fixed. That stronger construction matters when one first takes a worst case over messages.

Why inequalities matter. A bound stays useful even when it leaves the exact chance unknown. If a floor already lies above the target, the exact rate has to lie above it as well. A ceiling works in the other direction. Comparison of two ceilings alone cannot show that the design with the higher ceiling misses. The proof needs a floor for that part. Check both directions before announcing a minimum.

Reading powers of two. A probability written as two to a negative power gets smaller as the size of the negative exponent grows. Start at one and halve it once for each step. A target of one part in two to the power one hundred and twenty eight is very small. A finite experiment could run for a long time and see no failure. That would also happen at many rates above the target. A count of possible inputs with proved limits on their weights can separate rates that a short experiment cannot tell apart.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The theorem gives a minimum in the stated scalar family. It gives no minimum for all ways of encoding a string. An average over keys gives no uniform guarantee for each individual key.
**Try it:** A toy design has allowed lengths 20, 22, and 24 bytes. Its target is 0.01. Floors at 20 and 22 bytes are 0.03 and 0.02. A ceiling at 24 bytes is 0.005. What has been proved? Answer: The minimum among these three lengths is 24 bytes. Each smaller length has a lower bound above the target, and 24 bytes has an upper bound below it.

### P04. A target between two bounds
**Where we are:** Section 1, manuscript lines 110-148.
**What the passage is doing:** The theorem locates the two chances on opposite sides of the same target. The upper limit covers the full lattice message. The lower limit needs only one scalar bit.
**In ordinary language:** Think of an inspector with two rules. To clear a limit, even the largest value still allowed by the evidence must be small enough. To rule out a design, even its smallest possible value must be too large. Both tests succeed here. The limits apply to each fixed choice of what to send. They average over how the key is made and how fresh noise is drawn. The paper also considers the hardest message for each key. In that case the maximum comes first. The result still takes an average over keys.

Reading powers of two. A probability written as two to a negative power gets smaller as the size of the negative exponent grows. Start at one and halve it once for each step. A target of one part in two to the power one hundred and twenty eight is very small. A finite experiment could run for a long time and see no failure. That would also happen at many rates above the target. A count of possible inputs with proved limits on their weights can separate rates that a short experiment cannot tell apart.

To see who gets that protection, keep track of which choices can depend on the key and which must be made first.

The order of averaging. There are two ways to tell a story about a difficult message. Pick a single message in advance and average its chance of failure over all keys. Or let each key have its own most difficult message and then average those worst chances. The second number cannot be smaller. A lower bound for the first can therefore support a lower bound for the second. In the other direction an upper bound for the second protects the first. Reversing either inference needs additional evidence.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A bound above the target alone cannot prove failure. An average over keys still leaves room for some bad keys.
**Try it:** Suppose the allowed rate is one per hundred. One design has at most two per thousand. A second has at least twelve per thousand. Which clears the rule? Answer: Ten per thousand is the dividing line. Only the first clears it. Two upper bounds would leave the second case open.

### P05. The same budget can carry different mixtures
**Where we are:** Section 1, manuscript lines 149-175.
**What the passage is doing:** The wider scalar family includes unequal widths studied in earlier design work. The proof controls the law after the first rounding and uses several branches to cover that family.
**In ordinary language:** A budget can be split in different ways. Moving a bit from one list to another can trade a first-round error against a second-round error. The article studies every permitted split. One of the named unequal choices also appeared in a comparison involving a two-dimensional decoder. Changing the decoder changes the event under study. Two papers can discuss the same widths while counting different errors.

The first rounding and the last rounding both depend on public mixing. After the first error is observed, the choices for the second input are restricted. The proof derives the remaining density for fine widths. It keeps free digits for coarse widths. It also pays for exceptions and overlap. This is why one simple tail formula cannot do all the work.

Follow the inputs. Circle the draws that yield one specified first error. The second compressor may see only some of the original inputs on those draws. One can bound what is left after circling. A replacement law can help with that comparison. It is justified only through an inequality that accounts for what was changed. The actual device continues to round the actual inputs.

How a lower estimate fails. Dropping a restriction from a sum of positive weights adds terms. This is safe when looking for a larger number to put above the truth. In a lower estimate a larger number may be too large. Write out the restricted sum as the original total minus the share excluded. Lower the original total and raise the amount subtracted. Both choices move the answer down. Even if two losses overlap, subtracting both in full is conservative for this purpose.
**Evidence status:** Interpretive. This passage sets the reading question and its context.
**Do not accidentally conclude:** Compare both the byte count and the decoder. Matching widths alone do not establish that two designs have the same failure event. A histogram of first errors cannot fix the joint law with the last error.
**Try it:** Two designs send four lists of the same lengths and widths. One reads a single bit at a time and one reads pairs. May one copy the first design’s error rate to the second? Answer: No. The size is the same, but the decision rule and failure event differ. A new argument for the pair decoder is needed.

### P06. The shared source of rounding
**Where we are:** Section 1, manuscript lines 176-186.
**What the passage is doing:** Two parts of the short message use the same hidden calculation. A proof must track what the first rounding error reveals about the next one.
**In ordinary language:** Rounding stores a nearby mark in place of a precise value. The difference is a rounding error. Keep a list of how often each error occurs in the first part. Make another list for the last part. You still do not know which pairs occur. For that you need the rows that join the lists. The main proof groups the rows by the first error. It then asks how far the last error can depart from a simpler rule within each group. This is why the familiar trick of drawing two errors from separate bags needs a check.

Reusing a source. Imagine a number drawn from a hat. Use it to set a price and a fee. Even if the two rules are different, knowing the price can narrow the range of possible fees. Conditional probability asks how often an event occurs among the cases left after a fact is known. You need the size of that smaller group to answer it. If you later combine the groups, weight each one by its original chance. Merely averaging the group answers assumes the groups occur equally often.

The source shared by the two rounding steps comes from the way the public table enters both parts of the calculation.

What uniform means. Uniform means each possible choice has the same chance. In the main experiment this rule applies to the public matrix, a table used to make the key and the ciphertext. The short inputs have their own specified law. It would be a mistake to make them all uniform too. A real implementation can use a short seed and expand it into many values. Showing that such a computation has the required joint behavior for a very rare event would be a separate problem.
**Evidence status:** Interpretive. This passage sets the reading question and its context.
**Do not accidentally conclude:** The same count for each error does not fix their joint count. A rule that always rounds the same input the same way can still yield random errors.
**Try it:** Draw one fair coin and copy its result. What is the chance that both entries are heads? Answer: One half. Two fresh fair coins give one quarter. Each entry by itself gives heads half of the time in both experiments.

### P07. A direction that looks the same
**Where we are:** Section 1, manuscript lines 187-209.
**What the passage is doing:** The first table holds the cutoff fixed and changes the direction in which we measure noise. It concerns a separate experiment with independent rounding errors.
**In ordinary language:** Draw a square room. The right wall and the top wall are the same distance from the center. Put a fan on a desk and blow scraps of paper across it. More scraps can hit the right wall. Turning the room through a right angle preserves its shape. To reuse the count you would need to turn the fan as well, or prove it blows equally in both directions. In the paper a change of signs preserves a grid. The rule that produces the errors is the fan. Its products of short lists can favor one wall over another.

What is in a tail. Make a list with one possible score on each line. Next to it write the chance of seeing that score. A tail is the sum of these chances past a chosen mark. A test of absolute size can take in both ends of the list. A test of a positive score takes only the upper end. Check whether the mark itself is included. Whole number scores can put a large share of a tiny tail right on the first line that counts.

A symmetry claim predicts a ratio of one. Small rounding errors in the displayed logs can matter when you test a sharper threshold.

Keeping a ratio safe. A ratio compares two positive quantities by dividing the first by the second. One way to check the direction of a bound is to hold one quantity still. Increasing the top raises the ratio. Increasing the bottom lowers it. For a safe ceiling choose the largest allowed top and smallest allowed bottom. For a floor reverse both choices. This test needs a positive bottom. If a calculation only gives zero as a possible lower endpoint, division by that endpoint gives no finite ceiling.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The table compares crossings, not full messages. Its example uses the longer ciphertext and a different law for rounding.
**Try it:** The logs in the two dense rows differ by about sixteen in base two. What scale of ratio does that suggest? Answer: Doubling sixteen times gives sixty five thousand five hundred and thirty six. This is an estimate from a printed table. The proof for every byte needs more work.

### P08. What earlier work supplies
**Where we are:** Section 1, manuscript lines 210-227.
**What the passage is doing:** Earlier work supplies the spacing of positions and the underlying code. The paper specifies a scaling rule and asks which probability statements survive it.
**In ordinary language:** A recipe can start with the same string of four possible symbols and end with a different row of numbers. First choose the symbols. Then multiply by a scale and round. The order matters. If you round the scale before you multiply, you may miss the mark by one. In a test with a sharp boundary that single step can change which points count. The comparison needs the version the encoder actually uses. The geometry helps us pick two tests of symmetry. The probability proof can then check their counts directly.

Tracing a design choice. An eight place code groups allowed patterns into a small part of a much larger set. This leaves room to correct small changes without sending an extra list of check bits. The larger alphabet at each place is part of what makes that possible. To compare it with another rule, start by fixing the number of bits available for the entire sent string. Then fix the way each stored value is rounded. A result about a related code with another scale may offer an idea without settling this comparison.

The proposed layout keeps the same job for the receiver. It changes the set of choices that the receiver compares on a noisy input.

What the receiver sees. A ciphertext is the string sent after the sender hides the data. The secret key lets the receiver undo most of that change. A little noise remains. A decoder turns the result into a guess about the original message. A scalar decoder reads one place at a time. A lattice is a regular grid of points. A lattice decoder can inspect a whole group and choose a nearby legal point. Both receivers here have the same task. Neither gets to ask for another copy of a damaged byte.
**Evidence status:** Interpretive. This passage sets the reading question and its context.
**Do not accidentally conclude:** Sharing a code before scaling does not identify two encoders. A geometric origin also gives no license to import an unrelated geometric theorem.
**Try it:** Take a scale of one and three quarters and the symbol two. Compare truncating the scale first with rounding the final product up at a tie. What changes? Answer: The first gives two. The second rounds three and a half to four. This toy example isolates the order of operations.

### P09. Using all eight positions
**Where we are:** Section 2, manuscript lines 228-238.
**What the passage is doing:** The sender chooses a common shift and a pattern with even parity. Parity here means whether the count of ones is even or odd.
**In ordinary language:** Place seven switches in a row and add a lamp at the end. Turn on the lamp if the row contains an odd number of lit switches. Now the full row always has an even count. You can pick the first seven freely. The lamp follows from your choice. It may seem as though you have lost the eighth bit. A second choice moves the whole row to another set of marks. That shift stores the remaining bit. Each ideal mark must still be rounded to a point that the arithmetic can store.

Where the quarter steps go. First picture an ideal point between marks on a ruler. The encoder puts down an integer instead. Subtract the ideal point from that integer to get the signed offset. In the present code it is handy to measure this gap in quarter units. An ordinary lit switch contributes two such units. A common shift takes one unit away at every place. If the two effects occur together, a single positive quarter remains. Adding the offsets with the wall weights explains why the sent pattern matters.

The common shift lets the sender choose between two sets of marks. The receiver must still recognize a repeated copy of either set.

Copies of a word. On a clock, a full turn changes the distance traveled but leaves the displayed hour alone. In the decoder an allowed full turn in any place also leaves the stored label unchanged. This is a second pattern inside the grid. A movement of the whole grid might send a full turn to a combination of smaller steps. The resulting point is legal but its label can differ. To see whether a movement acts on labels, try two starting points that differ by a full turn.
**Evidence status:** Definition. These terms fix how the experiment counts outcomes.
**Do not accidentally conclude:** The lamp cannot be chosen independently. Losing a fraction at each mark can shift a sum even when every single change is small.
**Try it:** How many rows can seven switches and a common shift encode? Answer: The switches give one hundred and twenty eight patterns. Each has exactly one legal final lamp. Two shifts give twice as many words, exactly enough to store one byte.

### P10. A near wall and a sure crossing
**Where we are:** Section 2, manuscript lines 239-260.
**What the passage is doing:** The face test uses a low cutoff for a possible crossing and a higher cutoff for a sure crossing. The gap pays for rounding the sent word.
**In ordinary language:** Walk up to a doorway with a ruler whose zero might be off by a small amount. If the mark falls well short, your foot is inside. If it goes well past, your foot is outside. In between you need the exact offset. Here the ruler adds signed amounts from the eight positions. A sparse direction uses only two places, each with double weight. A dense direction uses all eight. Their total exposure to rounding differs. A doubled reading from two places must also be even. That removes some values near the wall.

A face as a distance test. A face is a flat part of the boundary between regions with different nearest grid points. Draw an arrow between two neighboring points. Measure the component of an error along that arrow. A sideways step changes both squared distances by the same amount, so it drops out of their difference. This makes a single weighted sum useful despite the number of places involved. The test keeps track of scale by doubling a short arrow. That convention changes the reported score and the cutoff together.

The distance test and the message test live on the same grid. They use different rules for when two points count as equivalent.

Two reasons to group points. One grouping helps prove that a finite set of directions covers the walls of a cell. Another grouping tells which legal points carry the same byte. They are defined by different sets of allowed differences. Write down the difference between two candidate points and ask which rule it satisfies. A proof about the first grouping alone cannot identify a received byte. The second rule must be applied as well. Keeping these steps separate explains why a wall crossing can require a correction in a lower bound.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Touching a wall need not lose the message. Crossing a wall can lead to a different copy of the same message.
**Try it:** What is the smallest even integer at least three thousand three hundred and twenty seven? Answer: It is three thousand three hundred and twenty eight. A sparse score cannot take the odd value just below it. Including that empty value in a tail would add no mass.

### P11. Signs from seven labels
**Where we are:** Section 3, manuscript lines 261-284.
**What the passage is doing:** A pattern of signed triples selects changes of coordinates that preserve an alternating three-form. A three-form gives a signed number to an ordered triple of vectors.
**In ordinary language:** Put a plus or minus badge on each of seven labels. Read off the product of the badges on each listed triple. Two minus signs cancel. If every listed triple sees an even number of changes, each term keeps its sign. This makes a short test for a symmetry of the form. The decoding problem also has an eighth position. The first sign change fixes that extra place. To use the symmetry for decoding, one must check the grid of legal words as well. The two checks concern different objects.

Why signs survive a change of labels. Binary calculations care only whether a whole number is even or odd. A number and its negative always agree on this test. That helps explain why a sign change can keep a code built from binary checks intact. A real distance calculation has a different reason for tolerating the change. The square of a number equals the square of its negative. Neither observation tells how often a device produces one sign. That last question belongs to the probability calculation and can give a different answer.

A check on the whole form can be organized around a few small inputs. Start with the same order of coordinates on both sides.

How to test a transformation. Start with a list that has one unit at a single place and zero at the others. Follow it through the proposed map. Repeat with the unit at each of the other places. These simple inputs tell you what a linear map does to any sum of the lists. They also expose a missed sign or a pair of swapped columns. A second useful test follows a short direction that lands in a different class. Its new label can be checked against a row in the table.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Preserving a list of triples does not settle the noise law. Checking a sign product alone also misses changes in the order of the entries.
**Try it:** A triple starts with a positive sign. Flip two labels and leave their order alone. What sign remains? Answer: Positive. Swapping two labels as well would reverse it, because the rule is alternating. This is why a permutation needs its own test.

### P12. A map in two coordinate systems
**Where we are:** Section 3, manuscript lines 285-308.
**What the passage is doing:** The proof checks a diagonal sign change and a signed rearrangement of the labels. The latter needs a change of basis to act on decoder coordinates.
**In ordinary language:** Draw the same path on graph paper and on paper with the axes turned. The list of steps changes with the paper. If a friend gives instructions in the turned frame, translate before applying them. Translate back at the end. The paper uses a matrix for each translation. A scale factor enters twice. Missing it changes the length of the output and destroys the wall test. By contrast the first change of signs commutes with the translation. It has the same simple description on both sheets.

How to test a transformation. Start with a list that has one unit at a single place and zero at the others. Follow it through the proposed map. Repeat with the unit at each of the other places. These simple inputs tell you what a linear map does to any sum of the lists. They also expose a missed sign or a pair of swapped columns. A second useful test follows a short direction that lands in a different class. Its new label can be checked against a row in the table.

The simplest examples check individual paths. To learn how far a full set of moves can reach, you must also remove duplicate outputs.

Counting without guessing. An allowed move may take an object back to itself. Several moves may also lead to the same new object. Make a set of distinct outputs before you count them. For opposite pairs choose one way of writing each pair so the negative copy is never added again. Sorting that set by a second rule lets you see which groups it meets. The row total should match the size of the set, and no part can be larger than its entire group.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A length check on one vector does not prove a map preserves the whole grid. Reducing signs modulo two can erase information about a full word.
**Try it:** Suppose each of the two raw changes of basis multiplies length by the square root of two. What must correct the composition? Answer: The two factors multiply to two. Divide the result by two to restore its length if the middle step preserves lengths.

### P13. Reading the diagram in both directions
**Where we are:** Section 3, manuscript lines 309-328.
**What the passage is doing:** The diagram links the code coordinates to the decoder coordinates. The labels on the horizontal arrows tell which symmetry acts at that stage.
**In ordinary language:** Cover the bottom row and follow the top path between two columns. Now go down first and try the lower path. The endpoints must agree when written on the same grid. This is the useful content of the picture. It gives a concrete way to test a pair of walls. Each column describes one direction in two languages. A second issue concerns the repeated copies of each message. A turn of the grid can move those copies to a set that no longer stands for just one message.

Copies of a word. On a clock, a full turn changes the distance traveled but leaves the displayed hour alone. In the decoder an allowed full turn in any place also leaves the stored label unchanged. This is a second pattern inside the grid. A movement of the whole grid might send a full turn to a combination of smaller steps. The resulting point is legal but its label can differ. To see whether a movement acts on labels, try two starting points that differ by a full turn.

The top row is particularly easy to check for the diagonal sign change. Its effect on parity explains part of the agreement.

Why signs survive a change of labels. Binary calculations care only whether a whole number is even or odd. A number and its negative always agree on this test. That helps explain why a sign change can keep a code built from binary checks intact. A real distance calculation has a different reason for tolerating the change. The square of a number equals the square of its negative. Neither observation tells how often a device produces one sign. That last question belongs to the probability calculation and can give a different answer.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Horizontal arrows do not assert equal probabilities. Vertical arrows do not move a sample of noise through time.
**Try it:** Suppose two points store the same message because their difference is an allowed repeat. What must a symmetry do to that difference? Answer: It must send it to another allowed repeat if it is to preserve the grouping. Preserving lengths alone cannot check this condition.

### P14. How the errors combine
**Where we are:** Section 4, manuscript lines 329-343.
**What the passage is doing:** The model specifies the short random inputs, then expands what the receiver sees. The shared product cancels. The remaining terms explain why the receiver can get a different word.
**In ordinary language:** Think of two bills with the same large charge. Subtract one bill from the other and the charge drops out. Small fees survive. A fee on a single item might also be charged on every unit of a large order. In this calculation some errors reach the answer directly. Others first get multiplied by a list of small numbers. The first rounding error belongs to this second group. Keep the sign from the subtraction. Later a sign can sometimes be absorbed into a fair draw, but that takes an argument.

A short random input. For the small draws used in the main example, flip two fair coins and count heads. Do the same with two more coins. Subtract the second count from the first. This is a centered binomial draw of parameter two. Zero is much easier to get than either extreme. The result lies between negative two and positive two. Independent repeats give a list with a known weight for every possible pattern. That weight matters when counting rare products of the lists.

The minus sign in the error formula affects a product. Look at how one input to that product can influence many output places.

Weights for a product. Multiply two short lists as polynomials. Each entry of the answer collects products whose indices add to the chosen position, with a sign for wraparound. A single input may appear in many entries. So even if the input lists come from fresh coins, the resulting entries need not be independent. Fixing one list before working out the weighted sum leaves one weight on each entry of the other list. Those remaining draws can now be handled separately and their counts combined by addition.
**Evidence status:** Definition. These terms fix how the experiment counts outcomes.
**Do not accidentally conclude:** A small first error can matter after multiplication. Errors from separate places can share a factor even if the starting draws were independent.
**Try it:** Two bills read one hundred plus seven and one hundred plus four. What remains after subtracting the second from the first? Answer: Three. If the second fee rises by two, the difference falls to one. This checks the sign of a fee on the subtracted side.

### P15. Three ways to model the same machine
**Where we are:** Section 4, manuscript lines 344-363.
**What the passage is doing:** Model A allows a bounded final disturbance. Model B draws both errors independently. The uniform matrix experiment runs both actual rounding rules on values that share an input.
**In ordinary language:** Give three people the same drawing of a machine. The first replaces the first error by a random draw. For the last step any error within a safe range is allowed. The second draws from a bag at each step. The third chooses a random table at the start and then follows the exact rules. All three can study the same code and length. Their answers can differ. A useful label on a result would tell you which parts of the machine each person kept. It would also name the order in which the hardest message and the average key enter.

What uniform means. Uniform means each possible choice has the same chance. In the main experiment this rule applies to the public matrix, a table used to make the key and the ciphertext. The short inputs have their own specified law. It would be a mistake to make them all uniform too. A real implementation can use a short seed and expand it into many values. Showing that such a computation has the required joint behavior for a very rare event would be a separate problem.

The models can share a table of individual error counts while assigning very different weights to pairs. Compare the information left after one observation.

Reusing a source. Imagine a number drawn from a hat. Use it to set a price and a fee. Even if the two rules are different, knowing the price can narrow the range of possible fees. Conditional probability asks how often an event occurs among the cases left after a fact is known. You need the size of that smaller group to answer it. If you later combine the groups, weight each one by its original chance. Merely averaging the group answers assumes the groups occur equally often.
**Evidence status:** Definition. These terms fix how the experiment counts outcomes.
**Do not accidentally conclude:** A worst case inside a range is not a fresh draw. Independent rounding errors do not make every product coordinate independent.
**Try it:** Take two keys and two messages. Only the first message fails on the first key and only the second fails on the other. How large is the average worst rate? Answer: One for equally likely keys. Either fixed message gives only one half.

### P16. Why the stride matters
**Where we are:** Section 5, manuscript lines 364-373.
**What the passage is doing:** Positions a fixed distance apart form a block. Grouping the product by those positions exposes small sums in which a wrap around the end changes a sign.
**In ordinary language:** Put the coefficients, the numbers in a polynomial, in a long row. Start in one column of a grid and read down it. Each step skips the width of the grid. That is the stride. At the bottom the next step returns to the top with a minus sign. Such a wrap is called negacyclic. A product combines many pairs of positions. For a chosen output block, the place of one input block determines which block of the other input can meet it. The rule also tells you when an extra turn occurs.

Finding a position. Number the places from zero. Divide a position by the stride and keep both the whole quotient and the remainder. The remainder tells which byte owns the place. The quotient tells which part of that byte lies there. Each position is used once. This is why a short block in the decoder can gather entries that seem far apart in the product. In a product, adding the two input remainders can cause a carry. That carry moves the selected entry along its block.

A position in a block and a number stored in that position can each wrap around. Keep the two kinds of wrap separate.

A clock for coefficients. A residue is the remainder after taking away as many full turns as needed to land in a chosen range. Two positions that differ by a whole turn have the same residue. A calculation on ordinary integers can visit many copies of a clock position. Add their counts before testing a decision rule defined on the clock. For a different test defined on the unwrapped score, keep the copies apart. This distinction separates the scalar residue test from a projection before reduction.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Neighbors on the printed row need not be neighbors in a block. Ignoring the minus sign changes a sum even when the list of absolute values looks right.
**Try it:** Start with eight places numbered zero through seven. Send a positive unit at place six forward by three. Where does it land? Answer: The total is nine. Subtract eight to get position one and reverse the sign once. The contribution there is negative one.

### P17. Making a table of one score
**Where we are:** Section 5, manuscript lines 374-397.
**What the passage is doing:** A projection is a weighted sum along one chosen direction. Fixing one input list turns a product into a sum of separate draws. The proof then averages over the fixed list.
**In ordinary language:** Think of two dice and a small card with weights. Read the card first. It tells you how much each die contributes. Make a table of possible totals and how often each occurs. When you add an independent die, shift the old table by each possible score and add the weighted copies. This is convolution. Repeat with a new card and mix the tables using the chance of drawing each card. The method avoids pretending the weights are fresh at every place. When a weight is zero the die can be ignored and its total chance stays one.

Weights for a product. Multiply two short lists as polynomials. Each entry of the answer collects products whose indices add to the chosen position, with a sign for wraparound. A single input may appear in many entries. So even if the input lists come from fresh coins, the resulting entries need not be independent. Fixing one list before working out the weighted sum leaves one weight on each entry of the other list. Those remaining draws can now be handled separately and their counts combined by addition.

A table of totals needs the weights of its inputs. Equal weights on the possible values would count the wrong draws in this example.

A short random input. For the small draws used in the main example, flip two fair coins and count heads. Do the same with two more coins. Subtract the second count from the first. This is a centered binomial draw of parameter two. Zero is much easier to get than either extreme. The result lies between negative two and positive two. Independent repeats give a list with a known weight for every possible pattern. That weight matters when counting rare products of the lists.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A zero weight never deletes the entire outcome. Mixing cards before adding the dice can lose the dependence that comes from a shared card.
**Try it:** Add two fair draws that are each zero or one. Which total is most likely? Answer: One occurs in two of four pairs. Zero and two each occur once. Giving the second draw zero weight instead leaves two totals with equal chance.

### P18. Hold the cutoff still
**Where we are:** Section 6, manuscript lines 398-428.
**What the passage is doing:** Table three changes the cutoffs in a controlled way. It separates the effect of using different rounding allowances from the shape of the noise in each direction.
**In ordinary language:** Imagine two jumpers with different qualifying heights. A larger count of successful jumps could be due to the lower bar. Let both try the same height. Repeat at a few nearby marks. A difference that persists deserves another explanation. Here the jump is a signed score in absolute value. The paper compares the chances beyond each mark. Each chance sits in a narrow interval. For a lower bound on their ratio, the smaller possible numerator and the larger possible denominator are safe. Choosing two low endpoints can give a number that is too large.

Keeping a ratio safe. A ratio compares two positive quantities by dividing the first by the second. One way to check the direction of a bound is to hold one quantity still. Increasing the top raises the ratio. Increasing the bottom lowers it. For a safe ceiling choose the largest allowed top and smallest allowed bottom. For a floor reverse both choices. This test needs a positive bottom. If a calculation only gives zero as a possible lower endpoint, division by that endpoint gives no finite ceiling.

Holding a cutoff fixed is useful only when both calculations also count the same sides of the mark and treat equality in the same way.

What is in a tail. Make a list with one possible score on each line. Next to it write the chance of seeing that score. A tail is the sum of these chances past a chosen mark. A test of absolute size can take in both ends of the list. A test of a positive score takes only the upper end. Check whether the mark itself is included. Whole number scores can put a large share of a tiny tail right on the first line that counts.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Moving the cutoff changes which points count. A ratio for a single pair cannot stand in for a full sum of errors.
**Try it:** The first chance is between six and eight units. The second is between two and three of the same units. What ratio is safe from below? Answer: Six divided by three gives two. Eight divided by two gives the upper endpoint four.

### P19. A byte can move the wall
**Where we are:** Section 6, manuscript lines 429-441.
**What the passage is doing:** The exact rounding shift depends on the byte that was sent. The proof checks all possible shifts with both choices for what happens at a tie.
**In ordinary language:** Stand one step from a line and toss a coin onto the floor. Count how often it lands across the line. Move half a step closer. The old count no longer answers your question. Here each possible byte changes the starting point by a known amount. A signed test can see a different change for each direction. Keep both shifts for a given byte together when you compare them. A table of paired shifts lets the proof check every byte while doing the same tail sum only once per distinct test.

A signed shift. A shift toward a positive wall can also move a point away from the negative wall. The probability for an absolute crossing therefore uses two cutoffs. Start with the positive test. Subtract the shift from the required score. For the negative test reverse the score and use the opposite shift. Now any effect of a tie can be added on the correct side. Rounding a fractional shift to an integer too early can count a point that lies just inside the wall.

The shifts in the table come from the last fraction left by the encoder. Reconstruct one such fraction before combining the entries.

Where the quarter steps go. First picture an ideal point between marks on a ruler. The encoder puts down an integer instead. Subtract the ideal point from that integer to get the signed offset. In the present code it is handy to measure this gap in quarter units. An ordinary lit switch contributes two such units. A common shift takes one unit away at every place. If the two effects occur together, a single positive quarter remains. Adding the offsets with the wall weights explains why the sent pattern matters.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The smallest log ratio can fall below sixteen. Treating equality as a crossing does not give the same event as a strict crossing.
**Try it:** A score can be four, five or six with equal chance. At the cutoff five, how much does a tie change the count? Answer: A strict crossing includes only six. Counting the tie also includes five. The chance doubles even though the cutoff stays fixed.

### P20. Counting opposite directions once
**Where we are:** Section 7, manuscript lines 442-474.
**What the passage is doing:** Signed shifts and changes of polynomial powers sort the directions into six classes. A class collects directions related by these allowed moves. A pair counts a direction and its negative together.
**In ordinary language:** Hold one end of a ruler and point it across a room. Swap ends. A signed reading reverses. Its size stays the same. For an event that already takes the absolute value we need only one copy of this pair. Now try moving one ruler to another using only turns allowed by the product rule. Some sit in larger groups than others. The table records the number of pairs in each group. Those numbers count how many times to include a safe bound when we add up possible errors.

Which moves preserve a product. Make a change to the index used by a polynomial. To respect multiplication, apply that same change to both inputs. A further shift of the product can be made by shifting just one input. Shifting both would move the result twice. These rules give a concrete set of moves to try on a direction. For a probability argument you must still check the input weights. When a move reverses some signs, a draw with equal chances at opposite values can absorb those reversals.

Class counts save a great deal of work. A safe count for the full group still needs a way to absorb a possible sign bias.

Safe tables for both signs. Suppose two opposite outcomes have different weights. For an upper calculation give each the larger weight. For a lower calculation give each the smaller one. Either table is now unchanged by a sign flip. Their totals may move above and below one. Keep those totals as they are. A sum of products of nonnegative weights can only increase when a weight is raised. This simple order rule is what makes the replacement useful even when the new table is no longer a probability law.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A count of pairs cannot also count each sign twice. A move allowed by the grid may fail the stricter test for a product.
**Try it:** The sparse groups have thirty-two, sixteen, and eight pairs. The dense groups have sixteen, thirty-two, and sixteen. How many signed directions are there? Answer: The groups give fifty six plus sixty four pairs. Doubling their sum gives two hundred and forty directions.

### P21. One extra endpoint
**Where we are:** Section 7, manuscript lines 475-484.
**What the passage is doing:** The two extreme signed rounding errors occur with slightly different counts. That breaks an easy argument for using the exact law of one representative throughout its class.
**In ordinary language:** Fill a bag with red and blue beads. Suppose you have one more blue than red. Swapping the colors changes the chance of drawing red. A small imbalance may make little difference to an ordinary draw. A proof which claims the counts match exactly still fails. The paper uses bounds that work after a sign flip. A separate calculation compares the chosen representatives with their class weights. The two statements have different uses. The weighted example shows which terms can be large. A bound for a whole group must protect against every allowed change of sign.

Safe tables for both signs. Suppose two opposite outcomes have different weights. For an upper calculation give each the larger weight. For a lower calculation give each the smaller one. Either table is now unchanged by a sign flip. Their totals may move above and below one. Keep those totals as they are. A sum of products of nonnegative weights can only increase when a weight is raised. This simple order rule is what makes the replacement useful even when the new table is no longer a probability law.

The same endpoint imbalance has another visible effect. It can leave a small trace in an average even after many terms have been combined.

A trace of bias. An error with nearly balanced endpoints can have a small nonzero mean. Pair every positive value with its negative. Equal counts cancel their contributions to the mean. A single extra occurrence at an endpoint leaves a contribution proportional to its distance from zero. In a signed sum of such draws, add the signed means before squaring the average. Averaging the squares is a different operation. It also includes the variation of the sum about its own mean.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Matching absolute sizes does not give matching signed counts. Weighting a representative by the size of a class cannot repair a failed symmetry.
**Try it:** The two endpoint counts are one hundred and twenty eight and one hundred and twenty nine. How much mass is lost by keeping the smaller count on each side? Answer: Exactly one input out of the full input list is lost. The lower table is short of total probability one.

### P22. Building a bound for the whole message
**Where we are:** Section 8, manuscript lines 485-505.
**What the passage is doing:** An upper sum includes all blocks and classes. A lower estimate starts with a single sure crossing and deducts cases where a different lattice point still decodes to the same byte.
**In ordinary language:** Imagine a hall with many exits. Staff at each exit count everyone who crossed. A visitor who leaves and returns can appear twice. The sum still covers everyone who left at least once. The same argument gives a safe upper bound even when nearby walls tend to be crossed together. For the opposite direction choose just one exit. Some people who use it may be back inside by the time of the count. Subtract an upper limit for all such returns. The remaining count can certify a minimum.

Counting a union. A union means at least one listed event occurs. On a particular draw give a mark for each event that takes place. If the union happens, the number of marks is at least one. Averaging over draws proves that adding the individual chances gives an upper bound. This argument needs no independence. If the same draw often triggers several events, the bound can be loose. For a lower limit it is safer to find a single event that already forces the outcome we care about.

The upper sum covers every crossing. A genuine lower estimate gives another way to check whether a proposed replacement for that sum is possible.

Testing an estimate from below. A direct way to challenge a proposed upper bound is to find an event it cannot cover. The event must count real failures in the same experiment. A different rank, another bit width, or a new rounding rule could change the answer. Once those choices agree, compare your lower limit with the proposed ceiling. A strict separation in the wrong order disproves the ceiling. It takes only one valid lower estimate to do this. You do not have to find the exact failure rate.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A sum of chances can exceed one. One strict crossing need not imply a wrong byte if it reaches another copy of that byte.
**Try it:** Two exits recorded five and seven names. Three names occur on both lists. How many different people left? Answer: Nine. The sum twelve is safe from above. It is too large as an exact count because it charges the three shared names twice.

### P23. Equal space on the wire
**Where we are:** Section 8, manuscript lines 506-540.
**What the passage is doing:** The paper distinguishes the ratio of terms in an upper sum from a ratio of true probabilities. The next table fixes a rank and a pair of widths in each row.
**In ordinary language:** A width tells how many bits each stored value takes. Rank tells how many lists use the first width. Keep the number of places in each list fixed. Dropping one bit from the first width saves one bit on every place in every such list. Either code can use the shorter space. The practical question is whether it can still meet the error target. Look across a single row for that comparison. Moving down a column can change rank, widths or both. The two columns for the lattice also use different rules for the last error.

Comparing columns. A log in base two tells how many doublings would take one to a given number. A negative log calls for halvings instead. When you scan across a row, mark the scalar lower endpoint and the lattice upper endpoint first. A clear gap in that order proves a strict comparison within the same model. Next check whether the desired target lies between the two marks. One code can beat the other while both pass a loose target or both miss a tighter one.

What matters to a designer is the position of both log bounds relative to the target. Being far apart alone cannot settle that question.

Reading powers of two. A probability written as two to a negative power gets smaller as the size of the negative exponent grows. Start at one and halve it once for each step. A target of one part in two to the power one hundred and twenty eight is very small. A finite experiment could run for a long time and see no failure. That would also happen at many rates above the target. A count of possible inputs with proved limits on their weights can separate rates that a short experiment cannot tell apart.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A smaller upper endpoint alone cannot prove a lower true risk. A nearby row can contain a different experiment even when its length matches.
**Try it:** There are three lists with two hundred and fifty six positions each. Save one bit per position in those lists. How many bytes are saved? Answer: Seven hundred and sixty eight bits make ninety six bytes. The last list stays unchanged.

### P24. A bit that must flip
**Where we are:** Section 9, manuscript lines 541-562.
**What the passage is doing:** The scalar lower bound uses the overlap of the error sets for the two possible starting bits. One event inside that overlap suffices for every message in Model B.
**In ordinary language:** Imagine two clocks with the same number of marks. One hand starts near the top and the other starts near the bottom. Move both hands by the same number of ticks. Each hand has a set of moves that will send it to the wrong half. The two sets differ at an edge. Keep only the moves shared by both sets. An error there ruins whichever bit was stored. The chance of those moves gives a lower bound for the whole message. We never need to know how many other bits will be wrong.

The order of averaging. There are two ways to tell a story about a difficult message. Pick a single message in advance and average its chance of failure over all keys. Or let each key have its own most difficult message and then average those worst chances. The second number cannot be smaller. A lower bound for the first can therefore support a lower bound for the second. In the other direction an upper bound for the second protects the first. Reversing either inference needs additional evidence.

The common event deliberately leaves out some true errors. This is safe for a minimum and illustrates how to handle more difficult exclusions later.

How a lower estimate fails. Dropping a restriction from a sum of positive weights adds terms. This is safe when looking for a larger number to put above the truth. In a lower estimate a larger number may be too large. Write out the restricted sum as the original total minus the share excluded. Lower the original total and raise the amount subtracted. Both choices move the answer down. Even if two losses overlap, subtracting both in full is conservative for this purpose.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Taking the union of the sets would include a move that can leave a bit correct. Multiplying one lower bound by the number of places can also overcount.
**Try it:** One set contains moves three through six. The other contains moves two through six. How many moves force an error for both? Answer: Four. They are three, four, five and six. The extra move two would inflate a lower bound meant to cover either starting point.

### P25. A shortcut that misses the risk
**Where we are:** Section 9, manuscript lines 563-577.
**What the passage is doing:** The sparse example is so small that even assigning it to every pair gives a sum below an established minimum. This disproves that use of the sparse tail.
**In ordinary language:** A town has many bridges. Say you know the count of cars on a quiet side bridge. Multiply it by the number of bridges. You have a safe upper bound only if you can defend that count as a ceiling for each bridge, or prove a separate aggregate bound. Here a single busy crossing already forces more errors than the shortcut allows for the full network. The error is in the choice of a common count. Adding the counts would be safe if each were a true upper bound.

Testing an estimate from below. A direct way to challenge a proposed upper bound is to find an event it cannot cover. The event must count real failures in the same experiment. A different rank, another bit width, or a new rounding rule could change the answer. Once those choices agree, compare your lower limit with the proposed ceiling. A strict separation in the wrong order disproves the ceiling. It takes only one valid lower estimate to do this. You do not have to find the exact failure rate.

Use the order of the endpoints to test the proposed shortcut. Look at the row with the right law before drawing a conclusion.

Comparing columns. A log in base two tells how many doublings would take one to a given number. A negative log calls for halvings instead. When you scan across a row, mark the scalar lower endpoint and the lattice upper endpoint first. A clear gap in that order proves a strict comparison within the same model. Next check whether the desired target lies between the two marks. One code can beat the other while both pass a loose target or both miss a tighter one.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The fault does not discredit the union bound. A result for a larger rank or a different way of rounding cannot fix a wrong estimate for this row.
**Try it:** A proposed ceiling is one in a thousand at each of ten places. A direct argument forces at least two in a hundred over the whole set. Can the proposed ceiling work? Answer: No. Adding ten copies gives only one in a hundred, below the known minimum.

### P26. Read the budget by columns
**Where we are:** Section 10, manuscript lines 578-613.
**What the passage is doing:** The proof divides lattice failure into cases. Each column in table six carries out the same accounting with a different numerical estimate. The theorem takes the larger complete sum.
**In ordinary language:** Set one tiny unit of risk and use it throughout the table. Write down a whole number of units for each allowance. Round up even when a very rare case costs less than one unit. A column now adds like a bill. The first line carries most of the total. The lines for rare cases are still essential because their probabilities can exceed the target if charged too crudely. The two columns describe alternative ways to pay for the same risk. Add down a column and check the result in the original units.

Small units and safe rounding. Choose a single unit far smaller than the target. Divide every allowance by that unit. A fractional result can be rounded up to a whole number as long as the entry is an upper allowance. Doing this separately can add a few units beyond what you would get by rounding the total once. The small difference is expected. Check each column by adding the printed entries exactly, then restore the common unit. Two checks that round at different stages can both give valid ceilings.

Both columns have to cover all the probability that their arithmetic might have discarded. The direction of rounding is part of the argument.

Arithmetic near zero. Most decimal displays round to the nearest mark. That gives a readable number but can move an endpoint in an unsafe direction. Directed rounding means moving the lower endpoint down and the upper endpoint up whenever a step is inexact. This can be done even for very small chances. A second approach counts possible draws with integers and keeps all remainders as an allowance. Agreement between these methods tests the arithmetic. Both still need the same event and the same sign conventions.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Adding both totals counts the same risk twice. Taking a smaller number from one line without checking its assumptions can break the proof.
**Try it:** How many units of size two to the negative one hundred and sixty fit under the target at equality? Answer: The exponents differ by thirty two. The answer is 4,294,967,296. Subtract the right total of 557,670,164 to leave 3,737,297,132 units to equality.

### P27. One test for every byte
**Where we are:** Section 10, manuscript lines 614-630.
**What the passage is doing:** For a fixed key, run the possible messages with shared random draws. A signed shift then gives one necessary event for any byte crossing that face.
**In ordinary language:** Imagine laying several drawings on the same light table. Mark each spot that turns red on at least one sheet. That area covers the red part of any single drawing. The paper finds one cheap test for the combined area. It uses the sign of each weight to shift where it measures the final rounding error. Moving that point by a single step can avoid a large jump at a rounding edge. The price of the shift is a small reduction in the height the noise must reach.

What one shift saves. Moving a rounded input across a boundary can change the output by a full step. Measuring the new error relative to the old one might therefore require a large allowance. A better reference is just to the side picked by the sign of the test. Try all starting values against every legal shift and record the largest excess. This finite check finds an allowance that works for all messages at once. Its value depends on the width of the last rounding rule and on the allowed shifts.

A shift chosen for an upper estimate has to work even at an awkward rounding boundary. Compare it with the exact byte shifts used earlier.

A signed shift. A shift toward a positive wall can also move a point away from the negative wall. The probability for an absolute crossing therefore uses two cutoffs. Start with the positive test. Subtract the shift from the required score. For the negative test reverse the score and use the opposite shift. Now any effect of a tie can be added on the correct side. Rounding a fractional shift to an integer too early can count a point that lies just inside the wall.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The same shift does not serve both signs. Taking a maximum of probabilities can give less than the probability that some message fails.
**Try it:** For a dense direction eight positions each have weight one in absolute value. Allow two units per weight. How does a cutoff of 3325 change? Answer: Subtract sixteen to get 3309. For two weights of size two the charge is eight, so 3328 becomes 3320.

### P28. Inside a rounding group
**Where we are:** Section 10, manuscript lines 631-646.
**What the passage is doing:** After the first rounding, the proof fixes its observed errors. For regular inputs the remaining choices come from separate uniform groups. A second test asks whether enough secret slices mix those choices.
**In ordinary language:** Throw numbered tickets in bins according to the error made by rounding each number. A bin is a fiber, the set of inputs giving a fixed output of a map. If the original draw was uniform, the tickets left in a known bin are equally likely. The bin itself can be small. It would be wrong to put all the tickets back before the next step. Instead combine many such draws with the secret weights. Some sets of weights spread the values well. Set aside the secrets for which this argument lacks enough good sets.

Which lists are useful. A slice is a short list of entries taken from a larger one. Treat a slice of the secret as the rule for mixing a fresh input list. Some rules allow you to undo the mixing. Such a rule is called invertible. It loses no choices just by mapping two distinct inputs to the same output. The paper tests this property by evaluating at each required root. Finding enough useful slices makes it possible to spread what remains of the first public draw.

Two tests are easy to confuse here. One concerns how the public draw spreads out and the other concerns the available secret slices.

A regular input. Think of a calculation split into a set of smaller slots. A regular input leaves enough freedom in every slot for the public draw to spread over all possibilities in the required step. If all the needed weights vanish together at a slot, that argument fails there. It is the argument that needs repair. The receiver may still recover the message. The paper sorts the troublesome inputs by how many slots are affected so that it can use different estimates for different cases.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The bins need not have equal sizes. Rejecting a secret for this estimate does not mean the decoder rejects a message.
**Try it:** There are ninety six slices and the proof needs sixty four usable ones. How many can fail before the supply is too small? Answer: Thirty two may fail. A thirty third leaves only sixty three. This explains the first count charged by the rejection bound.

### P29. From mixing to a safe multiplier
**Where we are:** Section 10, manuscript lines 647-667.
**What the passage is doing:** The proof bounds the chance of selected final inputs relative to uniform draws. It applies the resulting multiplier to the ordinary cases and keeps both signs of a face.
**In ordinary language:** Think of a fair wheel and a slightly biased wheel. If every mark on the second wheel costs at most twice its fair share, so does any set of marks. Add the inequalities for just those marks. In this proof a mark is a whole list of selected coordinates. The multiplier depends on how many places we ask about together. The technical step tests how far the sums stay from uniform by looking at waves of different frequencies. The constant wave accounts for the average. Bounds for the other waves control the peaks.

A joint check on several places. A sparse wall asks about a pair of places. A dense wall can involve the whole byte. To count how often a combination arises, keep the relevant places together as a single outcome. The proof compares the weight of each such outcome with the weight under a uniform draw. Once a common upper factor has been established, even a complicated set of outcomes can use that factor. The number of places sets the power of the factor in the final sum.

A large supply of slices provides the freedom needed to control whole groups of final inputs. Simply counting the positions would not give this result.

Which lists are useful. A slice is a short list of entries taken from a larger one. Treat a slice of the secret as the rule for mixing a fresh input list. Some rules allow you to undo the mixing. Such a rule is called invertible. It loses no choices just by mapping two distinct inputs to the same output. The paper tests this property by evaluating at each required root. Finding enough useful slices makes it possible to spread what remains of the first public draw.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Separate limits on individual places would miss shared peaks. Dropping the good case restrictions from an upper sum does not justify doing so in a lower sum.
**Try it:** Two fair bits always agree. Can their individual fair chances give a joint upper multiplier of one against two independent bits? Answer: No. The pair of heads has probability one half instead of one quarter. The joint comparison needs at least a factor of two.

### P30. Leaving a gap in the sum
**Where we are:** Section 10, manuscript lines 668-683.
**What the passage is doing:** One or two simultaneous zeros remove part of the randomness used by the ordinary proof. The argument deletes groups of terms and keeps track of the price in the cutoff.
**In ordinary language:** Put signed scores on a ring. Move a short window around it and leave out the entries inside the window. Over a full turn every item is left out equally often. Thus the average of the remaining totals is a known fraction of the original total. Some position does at least that well. We need not know which one in advance. Count every possible start when bounding the chance. The proof also pays for the final noise directly in this case. It starts again at the face cutoff because the earlier shift belongs to a different argument.

What averaging guarantees. Suppose a set of numbers has average ten. They cannot all be strictly less than ten. The same observation works for lists containing negative numbers. In the window argument some retained sum must reach the average. The choice of window can depend on the draw. To turn this fact into a probability bound, list all possible starts first. Then add the chances for those fixed tests. Treating a chosen window as though we picked it before seeing the data could miss most of the successful draws.

Changing the proof for missing slots also changes which rounding allowance is appropriate. Compare the earlier shift argument before choosing the starting cutoff.

What one shift saves. Moving a rounded input across a boundary can change the output by a full step. Measuring the new error relative to the old one might therefore require a large allowance. A better reference is just to the side picked by the sign of the test. Try all starting values against every legal shift and record the largest excess. This finite check finds an allowance that works for all messages at once. Its value depends on the width of the last rounding rule and on the allowed shifts.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** One favorite start need not work. Applying the shift charge as well as the new allowance can silently mix two routes.
**Try it:** On a ring of sixteen entries whose sum is eighty, delete two consecutive entries in every possible way. What is the mean retained sum? Answer: Each entry appears in fourteen of sixteen totals. The mean is seventy. Some retained total reaches at least seventy even when entries are signed.

### P31. What the missing terms pay for
**Where we are:** Section 10, manuscript lines 684-703.
**What the passage is doing:** One omitted group restores freedom in the public values. Another gives a bound on the chance of satisfying the zero conditions. Together they let us charge a rare crossing.
**In ordinary language:** Think of a puzzle with some boxes left empty. The filled boxes determine a score. The empty boxes still have to meet a separate rule. For each fixed arrangement of the filled boxes, count how many ways to finish it. A uniform upper limit for that count lets you charge the score and the rule together. The argument needs the score to ignore those empty boxes. If you had already used them in the score, you could no longer count their freedom a second time.

Paying for an intersection. An intersection means both tests succeed on the same draw. Start with one test and keep only the draws that pass it. On every retained outcome of the first stage, bound the chance of passing the second stage with the remaining randomness. Multiply that uniform bound by the chance of reaching the second stage. This works without assuming that the tests are independent. The key is that the second bound applies after fixing everything already used by the first test.

The price of omitting terms depends on how many starts may serve as witnesses. The average explains why that finite list of starts is enough.

What averaging guarantees. Suppose a set of numbers has average ten. They cannot all be strictly less than ten. The same observation works for lists containing negative numbers. In the window argument some retained sum must reach the average. The choice of window can depend on the draw. To turn this fact into a probability bound, list all possible starts first. Then add the chances for those fixed tests. Treating a chosen window as though we picked it before seeing the data could miss most of the successful draws.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Conditioning on a zero can tie the remaining values together. A cost for many common zeros must be added even if the first two cases are small.
**Try it:** Each of six independent groups has at most half a chance to meet its rule for fixed retained values. How large can the chance of meeting all six be? Answer: At most one in sixty four. This toy product requires the stated independence in the remaining draws.

### P32. Losses that a minimum must pay
**Where we are:** Section 10, manuscript lines 704-729.
**What the passage is doing:** For the scalar lower bound the proof subtracts lost events from a comparison probability. It needs the overlap between a rare bad vector and a bit error.
**In ordinary language:** Take a stack of winning tickets. Some have incomplete records. You can claim a minimum win count by subtracting at most the number of wins that might vanish. Subtracting every incomplete record in the entire raffle is safe but may leave nothing. Instead identify what a ticket must show to be both incomplete and a winner. Here the same deletion idea controls that joint event. A fixed starting bit permits a shift of a uniform variable. The proof compares the remaining chance from below after imposing the good conditions.

How a lower estimate fails. Dropping a restriction from a sum of positive weights adds terms. This is safe when looking for a larger number to put above the truth. In a lower estimate a larger number may be too large. Write out the restricted sum as the original total minus the share excluded. Lower the original total and raise the amount subtracted. Both choices move the answer down. Even if two losses overlap, subtracting both in full is conservative for this purpose.

The second debit is small because the proof charges a bit error together with a failed test. Charging the entire failed test would cost more.

Paying for an intersection. An intersection means both tests succeed on the same draw. Start with one test and keep only the draws that pass it. On every retained outcome of the first stage, bound the chance of passing the second stage with the remaining randomness. Multiply that uniform bound by the chance of reaching the second stage. This works without assuming that the tests are independent. The key is that the second bound applies after fixing everything already used by the first test.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A fixed choice of message is important in this step. Replacing the restricted expectation by a larger unrestricted one could invent a lower bound.
**Try it:** A raffle has at least forty winners. A first check can lose at most three and a second at most seven more. If we can then keep at least half, what remains? Answer: At least fifteen. The two losses come before taking half in this calculation.

### P33. From a rounded number to an incorrect bit
**Where we are:** Section 11, manuscript lines 730-746.
**What the passage is doing:** This passage defines the scalar decision, the width maps, and a set of noise values that flips either stored bit.
**In ordinary language:** A scalar decoder reads one place at a time. It first applies the stated rounded reconstruction maps and subtracts a secret product. Then it rounds once more to decide between the two possible bits. The result can be tracked as a sent value plus a noise value. The residues are points on a circle. When a sum crosses the end of the circle it returns at the beginning.

The paper finds the wrong region for each starting bit. Their intersection contains values that force a wrong bit in either case. This lets the proof keep the starting bit arbitrary. A large enough width preserves each residue, though it still takes up space. The counting family includes such padded choices.

The direction of the set test. An included set is a witness to failure. Its chance gives a floor. A containing set catches every case of failure. Its chance gives a ceiling. Often the same arithmetic uses both ideas. Start by writing explicit arrows from the event to the error and from the error to the larger event. Reversing an arrow can make a numerical bound look stronger than the proof allows.

The order of averaging. There are two ways to tell a story about a difficult message. Pick a single message in advance and average its chance of failure over all keys. Or let each key have its own most difficult message and then average those worst chances. The second number cannot be smaller. A lower bound for the first can therefore support a lower bound for the second. In the other direction an upper bound for the second protects the first. Reversing either inference needs additional evidence.
**Evidence status:** Definition. These terms fix how the experiment counts outcomes.
**Do not accidentally conclude:** The common interval is enough to prove a lower bound. It can omit some errors for one bit. For an upper bound use a necessary condition valid for both starting bits.
**Try it:** Suppose a toy error set for bit zero is {3, 4, 5} and for bit one it is {2, 3, 4, 5}. Which event can support a message-independent lower bound? Answer: The common set {3, 4, 5}. Its occurrence forces an error whichever of the two starting bits was used.

### P34. What survives the subtraction
**Where we are:** Section 11, manuscript lines 747-757.
**What the passage is doing:** The algebra separates the error before the last rounding from the final rounding residual. The common lower event and the upper proof use different edge thresholds.
**In ordinary language:** The public term appears once on each side of a subtraction. Cancel the identical pieces. What remains includes short draws and terms in the first rounding error. That first error is multiplied by secret entries. The last-round error is then added on top. The proof keeps track of this order.

A circle is a useful picture for the residue. One can also follow sums on the ordinary number line before wrapping them around the circle. This ordinary lift helps to bound the chance of large sums with an exponential weight. The message can shift the input of the final compressor. It does not change the common interval of lifted noise after reduction that the lower proof uses.

An ordinary lift. Work on the full line for sums and on the circle for the decoded residue. A threshold on the circle can force a minimum distance on the line. Every representative of that residue lies at least that far from zero. On the other hand a large distance on the line can wrap back to a small one. A lower proof for the circular error cannot simply replace that event by any far excursion on the line.

A clock for coefficients. A residue is the remainder after taking away as many full turns as needed to land in a chosen range. Two positions that differ by a whole turn have the same residue. A calculation on ordinary integers can visit many copies of a clock position. Add their counts before testing a decision rule defined on the clock. For a different test defined on the unwrapped score, keep the copies apart. This distinction separates the scalar residue test from a projection before reduction.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The threshold that certifies a common error differs from the threshold needed to cover either kind of error. Apply the same wrap and tie rules as the decoder before using either one.
**Try it:** A lifted value equals a sum of the remaining noise, a term of magnitude at most 4, and a last error of magnitude at most 7. If the lifted value has magnitude at least 20, how large must the remaining noise be? Answer: Its magnitude is at least 9 by the triangle inequality. Subtract the two allowances, producing 20 − 4 − 7.

### P35. When the public mixing leaves all choices
**Where we are:** Section 11, manuscript lines 758-778.
**What the passage is doing:** The polynomial breaks into smaller arithmetic pieces. On the regular event all of them retain public randomness. A separate estimate controls the probability that some piece vanishes in every component.
**In ordinary language:** Imagine a set of channels carrying independent draws. In each channel the public matrix is uniformly random. A channel is lost if all the coefficients needed from the short vector vanish there. The proof calls a vector regular if no channel is lost. After fixing such a vector, the linear map on each channel reaches every output with equal probability.

The different channels and columns use independent parts of the matrix. The proof can therefore replace their output by a full uniform list on the regular event. This is a conditional statement. It says what law to use after fixing the short inputs and knowing the vector is regular. An enumeration of small groups gives a separate charge for the chance that regularity fails.

Why six groups appear. The check of a lost channel uses two parity groups in each component of the short vector. Both must hit their required residues. It fixes the unused coefficients and bounds each of the remaining chances. The groups then use disjoint draws. A product of the bounds is valid within one channel. A sum over channels accounts for the chance that at least one channel is lost.

Which lists are useful. A slice is a short list of entries taken from a larger one. Treat a slice of the secret as the rule for mixing a fresh input list. Some rules allow you to undo the mixing. Such a rule is called invertible. It loses no choices just by mapping two distinct inputs to the same output. The paper tests this property by evaluating at each required root. Finding enough useful slices makes it possible to spread what remains of the first public draw.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Keep the vector fixed before saying the new list is uniform. A vector with a lost channel is allowed by the experiment. Its term must be counted or bounded where the proof needs it.
**Try it:** A toy map over residues modulo 5 sends x to 2x. A second map sends x to 0x. Which map preserves a fair draw? Answer: The map with multiplier 2. Its outputs on 0 through 4 are 0, 2, 4, 1, 3. The zero multiplier gives 0 every time.

### P36. Keep the choices inside a rounding group
**Where we are:** Section 11, manuscript lines 779-792.
**What the passage is doing:** Fine first compression gives groups of inputs with a given residual. Full groups with usable coefficients feed the comparison for the last input.
**In ordinary language:** Hold the short draws fixed and keep only regular inputs. For each coefficient, also fix the first residual. Each possible coefficient now lives inside the group that gives that residual. A change of scale turns that set into a block of consecutive residues on the circle.

The proof uses groups with a full block of choices. A coefficient that is multiplied by zero contributes nothing, so the full group alone is insufficient. Keep the full groups whose multipliers are nonzero. There are independent choices inside those groups once the residuals have been fixed. This creates enough mixing to say that any particular last input retains some chance. The later calculation deducts cases where too few of these groups are available.

A group can be complete. In a room with three possible exits, a sign can forbid two without making the remaining exit less likely than another. That is the effect of conditioning on a fixed residual. The distribution inside the admissible group is fair under the given experiment. How large the group is and where it sits can vary between residuals. The proof selects a class with a useful length before bounding the mixing.

Which lists are useful. A slice is a short list of entries taken from a larger one. Treat a slice of the secret as the rule for mixing a fresh input list. Some rules allow you to undo the mixing. Such a rule is called invertible. It loses no choices just by mapping two distinct inputs to the same output. The paper tests this property by evaluating at each required root. Finding enough useful slices makes it possible to spread what remains of the first public draw.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A full group and a usable coefficient refer to separate tests. The exceptional cases cannot be removed from a lower bound for free. The fine argument has its own width range.
**Try it:** A toy group has possible inputs 2, 3, and 4 modulo 7. What happens to the group when its multiplier is zero? Answer: Only the value zero remains. The three choices before multiplication give no variation in the output.

### P37. How mixing gives a floor on each residue
**Where we are:** Section 11, manuscript lines 793-823.
**What the passage is doing:** A frequency estimate bounds the nonuniform part of the last input. A separate count gives an upper charge for sets with too few useful terms.
**In ordinary language:** Picture each residue as one stop on a circular dial. A fair draw gives the same mass to all stops. An uneven draw can be measured by how strongly parts of it line up with waves around the dial. Combining independent inputs multiplies these wave factors. This reduces the uneven part when many useful groups are present.

One frequency always represents the fair background. The estimate bounds all the other frequencies together. Subtract their greatest possible effect to find a floor on the mass at any stop. To evaluate one of the needed moments the paper counts collisions of independent sums. It also counts how often the required number of full and useful groups is unavailable.

A separate shortage charge. If a trial needs a certain number of usable positions, a shortage is a different event from an error in the last output. A lower estimate can subtract an upper bound on shortages. The test for usability combines the full group condition with a nonzero secret entry. The proof uses independent pairs at one output and lower bounds each success chance. It then bounds the chance of too few successes.

A joint check on several places. A sparse wall asks about a pair of places. A dense wall can involve the whole byte. To count how often a combination arises, keep the relevant places together as a single outcome. The proof compares the weight of each such outcome with the weight under a uniform draw. Once a common upper factor has been established, even a complicated set of outcomes can use that factor. The number of places sets the power of the factor in the final sum.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The floor may be useful for a single coordinate without being positive for a larger set of coordinates. A collision count measures a feature of the chosen group law. It does not directly count failed messages.
**Try it:** The fair mass at each point of a toy dial is 0.10. The largest possible downward deviation is 0.03. What lower bound is available for any point? Answer: At least 0.07. This is the fair mass less the greatest downward deviation.

### P38. Which losses belong in a lower bound
**Where we are:** Section 11, manuscript lines 824-838.
**What the passage is doing:** The comparison law produces a common-error mass under matched first residuals. Two explicit charges remove cases where the comparison cannot justify a lower bound.
**In ordinary language:** Start with a comparison experiment that has simple draws for the first rounding and the final residual. Calculate how much of its probability is in the common interval. That mass is a useful starting value. Two parts of it may be unavailable in the actual lower proof. Some draws do not give enough useful groups. Other draws lose a channel of public randomness.

Subtract a safe upper bound for each lost part. The subtracted mass can be larger than the actual loss. That is conservative when proving a floor. Now apply the previously proved floor on the conditional mass of a last input. The resulting number is a lower bound only because every step moves it in the safe direction.

A set of choices after conditioning. Draw a box around each set of first residuals. For a fixed box and short draw, one can list precisely which last inputs give an error. The fair comparison counts them with equal weights. The actual law has a floor under those fair weights on usable boxes. The proof takes that floor first and then sums across the boxes left after the two charges. This joins the comparison to the actual experiment.

How a lower estimate fails. Dropping a restriction from a sum of positive weights adds terms. This is safe when looking for a larger number to put above the truth. In a lower estimate a larger number may be too large. Write out the restricted sum as the original total minus the share excluded. Lower the original total and raise the amount subtracted. Both choices move the answer down. Even if two losses overlap, subtracting both in full is conservative for this purpose.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Treat both charges as upper bounds on losses. The comparison experiment does not claim the physical rounding steps are independent. If the remainder is negative it gives no useful positive floor.
**Try it:** The starting mass is at least 0.020, with charges at most 0.003 and 0.004. The conditional factor is 1/2. What floor follows? Answer: The remainder is at least 0.013. Multiplication by 1/2 gives at least 0.0065.

### P39. Pay only for a rare channel loss that matters
**Where we are:** Section 11, manuscript lines 839-864.
**What the passage is doing:** The fine-width proof bounds a joint event. An exponential reweighting pays for the far tail and controls how the weights change the chance of losing a channel.
**In ordinary language:** Charging every lost channel can cost too much. The proof needs the lost-channel cases that also reach the common error interval. It measures both events on the same draw. To do this it uses a weight that increases with the size of a signed sum. The original chance of a large signed sum is at most the reweighted total divided by the weight at the threshold.

The reweighting itself makes some short coefficients more likely. The derivation bounds how much more mass each value can gain. Independence of disjoint groups survives because the weight splits into factors over the entries. This lets the proof control the chance of losing a channel after the change of weights. It pays for positive and negative excursions.

A bound that may choose the smaller charge. Two independently valid ceilings for the same joint event can be compared. The smaller one is still a ceiling. One route charges the full chance of losing a channel. The other route takes the tail of the sum into account. The proof keeps the better safe value in each case where that second calculation is used.

Paying for an intersection. An intersection means both tests succeed on the same draw. Start with one test and keep only the draws that pass it. On every retained outcome of the first stage, bound the chance of passing the second stage with the remaining randomness. Multiply that uniform bound by the chance of reaching the second stage. This works without assuming that the tests are independent. The key is that the second bound applies after fixing everything already used by the first test.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The two events may be dependent. The product of their original probabilities has no justification here. The altered law is a proof device, and its normalization is part of the bound.
**Try it:** A toy event has original mass 0.006. Under a changed law each point can gain weight by at most a factor of 3. What upper bound follows for that event under the changed law? Answer: Its mass is at most 0.018. Sum the pointwise upper bound over that event.

### P40. When many bits can fail on the same draw
**Where we are:** Section 11, manuscript lines 865-904.
**What the passage is doing:** For a whole message the proof combines per-bit floors and pairwise ceilings. Alternating pairs of indices control the two-location calculation without assuming independence.
**In ordinary language:** A message fails if any bit fails. A floor for one bit gives a floor for the message. When that floor is too small, use every bit. Simply adding their floors can be too high. In a shared draw, two bits can both fail at once. The same draw then appears in the sum twice. Subtracting a ceiling for each pairwise overlap gives a safe correction.

There can still be dependence within a pair. Here the paired input indices follow cycles on a circle. Their lengths are even. Walking along every other edge splits each cycle into two sets of disjoint pairs. Inside one set the terms use separate variables. A square-root product bound combines the two sets without assuming independence between them.

Which shift creates the pairs. Compare two output locations by looking at which input positions share a coefficient. The difference of the locations shifts positions cyclically. Even cycle lengths allow the use of alternate edges. A cycle of length two has two directed edges. They belong to different sets, which preserves the disjoint-pair property within each set. It is worth checking this smallest cycle because it arises in the same proof.

Counting a union. A union means at least one listed event occurs. On a particular draw give a mark for each event that takes place. If the union happens, the number of marks is at least one. Averaging over draws proves that adding the individual chances gives an upper bound. This argument needs no independence. If the same draw often triggers several events, the bound can be loose. For a lower limit it is safer to find a single event that already forces the outcome we care about.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Single-bit and two-bit events have different scopes. The last residuals are used by magnitude in the overlap estimate. One cannot multiply the single-bit probabilities or reuse the lower bound for a pairwise loss.
**Try it:** Two bit-error events each have mass at least 0.03. The pairwise overlap is at most 0.01. What is a floor on one or more errors? Answer: At least 0.05. Add the two floors to obtain 0.06 and subtract at most 0.01 for joint cases.

### P41. Where variability survives coarse rounding
**Where we are:** Section 11, manuscript lines 905-920.
**What the passage is doing:** The coarse argument keeps independent small digits inside blocks of a larger rounding cell. A count on the residue circle then guarantees that a usable noise value causes an error.
**In ordinary language:** When rounding is coarse, a whole interval of inputs gives the same stored value. After its bin is fixed, there is still freedom within the bin. In this proof one slightly larger bin can be trimmed to the same size as the other bins. Split the retained values into equal blocks of consecutive choices. Fix the bin and block and still leave a small digit that can vary.

When the offset is in a suitable range, enough possible inputs to the last compressor give the wrong bit. A set of admissible noise values can be translated around the residue circle. If its size plus the size of the wrong-input set exceeds the size of the circle, the two sets must meet.

A fixed stored bin leaves freedom. Start with the coarse bins and fix their labels. The stored value of each coefficient is now fixed. Moving a retained digit within its block changes the original input while keeping its reconstructed value fixed. This is the variation the lower proof uses. The terminal compressor still sees the varied input through the public calculation, so these free digits can produce the desired shift toward a wrong decision.

Small units and safe rounding. Choose a single unit far smaller than the target. Divide every allowance by that unit. A fractional result can be rounded up to a whole number as long as the entry is an upper allowance. Doing this separately can add a few units beyond what you would get by rounding the total once. The small difference is expected. Check each column by adding the printed entries exactly, then restore the common unit. Two checks that round at different stages can both give valid ceilings.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The trimming step spends probability. The counting argument proves that at least one noise value works, which needs a mass floor on all candidates. It does not give the mass of every wrong output by itself.
**Try it:** Two sets of points on a circle of 10 points have sizes 6 and 5. Can a shift of either one make them disjoint? Answer: No. Disjoint sets would contain 11 distinct points in a universe with only 10.

### P42. Why the largest grid makes a good pivot
**Where we are:** Section 11, manuscript lines 921-944.
**What the passage is doing:** For the coarsest branch the proof first obtains enough unit and double multipliers. It chooses a unit entry on the largest grid to control the reconstructed offset.
**In ordinary language:** A unit multiplier keeps the full step of a grid. A double multiplier takes two steps at once. The proof asks for enough of each kind and uses a probability bound on shortages. It also requires a unit on a polynomial with a largest width in this branch. One such position serves as a pivot, meaning that its bin is left open while the other bins are fixed.

The ideal ticks of the smaller grids are also ticks on the largest grid. The pivot can therefore adjust all the ideal grid contributions to a chosen offset. Actual reconstructed ticks differ slightly from ideal ones. The signs of the other entries give a bound on the sum of these errors. The pivot enters with its own small error.

Use the correct scale. The ideal grid and its rounded reconstruction are different objects. An exact adjustment of the ideal grid still requires an allowance for the remaining reconstruction noise. First prove the probability of reaching a good chosen grid point. Then check that its permitted deviations stay inside the good interval. These two checks explain why the pivot condition and the bound on the other signs are separate.

What one shift saves. Moving a rounded input across a boundary can change the output by a full step. Measuring the new error relative to the old one might therefore require a large allowance. A better reference is just to the side picked by the sign of the test. Try all starting values against every legal shift and record the largest excess. This finite check finds an allowance that works for all messages at once. Its value depends on the width of the last rounding rule and on the allowed shifts.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The offset control costs a choice of pivot bin and has a separate error allowance. A choice that works on one grid need not be possible if the pivot is restricted to a smaller grid.
**Try it:** A toy dial uses ticks at 0, 1/4, 1/2, and 3/4. After other ticks add to 3/4 modulo 1, which legal pivot reaches 1/2 modulo 1? Answer: Choose 3/4 for the pivot. The resulting sum is 3/2, which reduces to 1/2 modulo 1.

### P43. Combining a coarse source of free digits with a pivot
**Where we are:** Section 11, manuscript lines 945-974.
**What the passage is doing:** This branch uses a coarse polynomial for free digits and a different polynomial for a pivot. Independent short entries add to the remaining error sum.
**In ordinary language:** One list supplies coarse bins with free digits. Another list provides a unit pivot with a less coarse reconstruction. The proof first checks a required collection of unit and double magnitudes. Once these are fixed, the pivot can be chosen from a small interval of residues. Its rounding error is small enough to keep the final offset in range.

Some short entries remain free after fixing the other variables. They add independent noise to the retained digits. The distribution of the resulting sum can be calculated by adding independent integer counts. The counting step identifies a usable value somewhere in the desired interval. The particular value can vary. The proof uses the smallest mass across the interval.

The arithmetic of an independent sum. Write the possible weights of one variable in a row and the weights of the other in a second row. For every pair, multiply weights and add them under the column for their sum. Repeat with each independent input. The exact calculation applies this idea to the free digits and the short variables. It keeps scaling and normalization explicit so that the final count still means a probability.

Weights for a product. Multiply two short lists as polynomials. Each entry of the answer collects products whose indices add to the chosen position, with a sign for wraparound. A single input may appear in many entries. So even if the input lists come from fresh coins, the resulting entries need not be independent. Fixing one list before working out the weighted sum leaves one weight on each entry of the other list. Those remaining draws can now be handled separately and their counts combined by addition.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The two lists must be distinct for this branch. The probability of choosing the required counts and the permitted pivot residues belongs in the product of charges. Keeping only the most likely noise value would fail to cover every translated candidate set.
**Try it:** Independent toy digits each take values −1, 0, 1 with equal weights. Count the mass of their sum at zero and at two. Answer: The sum zero has three pairs out of nine. The sum two has one pair out of nine. A mass floor over all candidates cannot use the larger mass unless every candidate attains it.

### P44. How the scalar design at the next length clears the target
**Where we are:** Section 11, manuscript lines 975-1008.
**What the passage is doing:** The proof covers every possible set of lost channels at the standard scalar widths. It uses a necessary error event independent of the sent message.
**In ordinary language:** An error requires a large remaining sum after the last-round error and one short term are removed by magnitude. The event of reaching that size does not use the message. It can cover the worst message for each key as well as any fixed one.

Sort draws by which channels are lost. For a given set, leave out some input positions in several ways. At least one retained sum is large enough because every term survives the same number of starts. Enough positions are removed to let the retained entries of the public product vary freely. The omitted short entries also have to complete the lost-channel equations. Bound their probability, then sum across sets, signs, starts, and output positions.

Why the omitted entries still matter. Removing entries from the sum does not remove the equations they have to satisfy. The retained list is simpler to bound, and the omitted list still must complete the specified vanishing channels. This creates a product of a tail bound and a completion bound. The proof pays for every allowed count of lost channels, including none and all. That coverage lets the result serve as an unconditional ceiling under the stated model.

What averaging guarantees. Suppose a set of numbers has average ten. They cannot all be strictly less than ten. The same observation works for lists containing negative numbers. In the window argument some retained sum must reach the average. The choice of window can depend on the draw. To turn this fact into a probability bound, list all possible starts first. Then add the chances for those fixed tests. Treating a chosen window as though we picked it before seeing the data could miss most of the successful draws.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** This is a ceiling on wrong-message probability at a named allocation. A sum over all events may count a draw more than once. Dividing by the overlap would need another argument.
**Try it:** A toy sum of four numbers equals 20. Four deletion patterns each keep three terms, and each term survives three patterns. What is the largest retained sum guaranteed to reach? Answer: At least 15. The average of the four retained sums equals three quarters of the full sum.

### P45. A complete list of shorter choices
**Where we are:** Section 11, manuscript lines 1009-1019.
**What the passage is doing:** Positive widths correspond to strictly increasing partial sums. That gives an exact count of allowed tuples and a check on coverage at each shorter budget.
**In ordinary language:** Write a total width as a stack of unit marks. Choosing a positive width for each of four lists is like making four successive cuts on that stack. The cut after the last list can occur at any position up to the budget. The positions of the four cuts strictly increase. One can recover the widths by taking the gaps between cuts.

The total number of ordered tuples through a given budget is thus the number of ways to choose these four distinct cut positions. The proof treats the first three positions symmetrically after the appropriate permutation of the short inputs and public matrix. That can save arithmetic. The total count still includes all permutations as distinct width tuples when their ordered widths differ.

What symmetry can save. Renaming the first three lists and their matching random inputs preserves the experiment. That gives identical probabilities for width tuples related by such a permutation. Changing which width is last does not share that argument. The last compressor takes a different input and serves a different purpose. Use only the permutations proved safe by the model.

Comparing columns. A log in base two tells how many doublings would take one to a given number. A negative log calls for halvings instead. When you scan across a row, mark the scalar lower endpoint and the lattice upper endpoint first. A clear gap in that order proves a strict comparison within the same model. Next check whether the desired target lies between the two marks. One code can beat the other while both pass a loose target or both miss a tighter one.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The count includes every tuple at or below the budget, including padded widths. It is a count of designs rather than a count of random draws from one design.
**Try it:** A toy scheme uses two positive widths with total at most four. List every allowed ordered pair. Answer: The pairs are (1,1), (1,2), (2,1), (1,3), (2,2), and (3,1). There are six pairs, equal to the number of ways to choose two different cuts among four slots.

### P46. Reading the smallest certified margin
**Where we are:** Section 11, manuscript lines 1020-1041.
**What the passage is doing:** The paper checks directed probability arithmetic with multiple implementations. It reports the smallest lower bound over the width census, together with a separate scalar upper bound at the next size.
**In ordinary language:** The fine comparison adds probability masses around a circle. The computation rounds down at each stage. That may lose some mass, but it never creates extra mass in a cell. It is safe to use the result as a floor before subtracting the other charges.

A width census reports the minimum of the proved lower bounds. If that minimum is above the target, every case exceeds the target. The case with the smallest proved floor can differ from the case with the smallest true error probability. The article also gives a separate bound that controls the loss from irregular inputs by restricting a centered variable. Agreement across such routes helps test the arithmetic and the size of the margin.

Evidence for a range. A directed calculation is valuable because it preserves inequality direction even for tiny numbers. A second calculation can start from the same mathematical law and combine the terms in a different order. If both prove the same threshold comparison, a simple rounding mistake is less likely. The model, decoder, and coverage claims still require their own checks.

Arithmetic near zero. Most decimal displays round to the nearest mark. That gives a readable number but can move an endpoint in an unsafe direction. Directed rounding means moving the lower endpoint down and the upper endpoint up whenever a step is inexact. This can be done even for very small chances. A second approach counts possible draws with integers and keeps all remainders as an allowance. Agreement between these methods tests the arithmetic. Both still need the same event and the same sign conventions.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** The printed lower margin is rounded down. Its strict inequality still needs exact arithmetic. The worst row of a lower-bound calculation does not identify the actual best allocation unless more is known about the exact probabilities.
**Try it:** There are three candidate floors, 0.019, 0.018, and 0.022. The target is 0.017. What is proved about all three cases, and which is most reliable? Answer: All three failure probabilities exceed the target. These floors alone do not order the true probabilities, so the most reliable case is unknown.

### P47. Repairing odd parity
**Where we are:** Section 12, manuscript lines 1042-1055.
**What the passage is doing:** The decoder searches two shifted grids. On each it takes a nearest choice per place, corrects parity if needed and compares total squared distances.
**In ordinary language:** Suppose each switch on a panel has two settings with a price. First pick the cheaper setting at each switch. The full pattern is allowed only when an even number of switches are on. If your choice fails that rule, change one switch at the smallest extra cost. More changes cannot improve the price since every individual extra cost is nonnegative. Do this again for the second alignment of the panel. Now compare the two legal winners. The paper uses integer arithmetic so that distances near a tie can be compared without a floating point guess.

Distance without a square root. To find the closest point, compare squared distances. The smaller of two nonnegative lengths also has the smaller square. Squared distance has a useful extra feature. It adds the costs from separate positions. A change in just one setting alters one term in that sum. This makes it cheap to compare all the ways to fix one bad parity check. When two choices give the same total, the choice among ties needs a rule shared by the analysis and implementation.

A nearest point selected by the program must meet the same distance rule used for the error analysis. Comparing squared distances provides the link.

A face as a distance test. A face is a flat part of the boundary between regions with different nearest grid points. Draw an arrow between two neighboring points. Measure the component of an error along that arrow. A sideways step changes both squared distances by the same amount, so it drops out of their difference. This makes a single weighted sum useful despite the number of places involved. The test keeps track of scale by doubling a short arrow. That convention changes the reported score and the cutoff together.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The nearest rounded codeword can give a different rule. A zero extra cost permits more than one best setting, so ties still need a policy.
**Try it:** An odd pattern has extra costs of nine, two, four and five. What is the cheapest legal repair? Answer: Pay two by changing the second setting. Any legal repair needs an odd number of changes and must pay at least the smallest extra cost.

### P48. What a compiled program can show
**Where we are:** Section 12, manuscript lines 1056-1064.
**What the passage is doing:** The paper distinguishes the rule on paper from the instructions a processor receives. It also separates correct recovery from a claim about resisting an attacker.
**In ordinary language:** A cook writes a recipe that says to prepare two bowls and pick one at the end. A helper might save work by first deciding which bowl will be wanted. Both versions serve the same dish. Their times can now depend on the choice in different ways. A compiler can make a similar change when turning source text into machine instructions. Inspecting a particular build therefore adds information. The inspection applies to the paths and machines covered by its assumptions. Another build can take a different route even with the same source text.

Three kinds of question. Does the program return the right value on the tested inputs? Do two inputs lead to the same kinds of branches and memory accesses? How much time does a complete call take? An answer to one question can leave the other two open. A fast program may choose different paths. A program with no detected path difference can still return the wrong result. Keep the label of the tested build with every observation. It identifies which version the evidence describes.

A build can also change how much work is done at each call. Look closely at where the measured operation starts and stops.

Costs inside a loop. There are two natural ways to time repeated work. Set up the machine once and then run the task many times. Or start each task by preparing its own working state and restore the original state after every run. The first choice spreads a fixed cost over the whole batch. The second charges it to each call. Both can be useful, but a speed claim needs to say which one supplied the timings and whether the surrounding application can use it.
**Evidence status:** Scope. Keep the conclusion within the stated evidence and assumptions.
**Do not accidentally conclude:** A clean inspection cannot rule out every leak. Correct decoding in an ideal trial does not set the cost of breaking a system.
**Try it:** A test covers three builds. A change in the compiler produces a fourth binary. How many of the four builds have direct evidence from the original inspection? Answer: Three. The fourth may behave the same way. The original list gives no observation of that binary.

### P49. Putting a name to the evidence
**Where we are:** Section 13, manuscript lines 1065-1133.
**What the passage is doing:** The discussion brings the scalar minimum and its tightest margin back to the common reliability target. It pairs each claim with its verification program, separates the direct supplementary archive from the earlier public kit, and keeps key-averaged scope explicit.
**In ordinary language:** Think of a scale that adds up sealed boxes. A correct sum tells you what all the labels add up to. It does not tell you whether every label matches its box. You also need a way to look inside. Here one check follows finite geometry. Another computes tail masses with controlled rounding. A third links those masses to the probability of a mistake. The question to ask at each step is what enters as an assumption. That question keeps a checked arithmetic sum from turning into a much larger claim by accident.

A claim with a premise. A proof can be completely correct about a statement that starts with a condition. For example, suppose every face event has a specified upper bound. Adding those bounds can then limit the chance of a wrong message. Checking the addition leaves the face events to be verified. Make two columns when reading a result like this. Put what the calculation takes in on the left. Put what comes out on the right. Look for the earlier argument that supplies each input.

The evidence list gives a useful way to separate two different claims about the same software. It also explains why timing data need their own interpretation.

Three kinds of question. Does the program return the right value on the tested inputs? Do two inputs lead to the same kinds of branches and memory accesses? How much time does a complete call take? An answer to one question can leave the other two open. A fast program may choose different paths. A program with no detected path difference can still return the wrong result. Keep the label of the tested build with every observation. It identifies which version the evidence describes.
**Evidence status:** Scope. Keep the conclusion within the stated evidence and assumptions.
**Do not accidentally conclude:** An exact sum cannot confirm the way data were drawn. Two programs can share a premise even when their arithmetic differs.
**Try it:** A proof verifies that six contributions below given limits add to less than the target. One contribution is later found to lack a bound. What survives? Answer: The conditional sum remains true. Its application waits on a valid bound for that contribution or a new route around it.

### P50. Why the nearest walls suffice
**Where we are:** Appendix A, manuscript lines 1134-1151.
**What the passage is doing:** The first appendix identifies the lattice in the chosen coordinates and explains why checking its shortest directions gives the needed test. These walls delimit the nearest region.
**In ordinary language:** Picture a tiled floor. Mark the center of a tile and ask where a point would be just as close to a rival center. The line halfway between the centers gives the answer. In more dimensions the line becomes a flat wall. To stay closest to the first center, stay on its side of every such wall. A grid has infinitely many rivals. Special structure in this lattice allows a finite list to do the job. The scale and order of coordinates matter when you turn this picture into an integer inequality.

Two reasons to group points. One grouping helps prove that a finite set of directions covers the walls of a cell. Another grouping tells which legal points carry the same byte. They are defined by different sets of allowed differences. Write down the difference between two candidate points and ask which rule it satisfies. A proof about the first grouping alone cannot identify a received byte. The second rule must be applied as well. Keeping these steps separate explains why a wall crossing can require a correction in a lower bound.

The geometry gives a test for a proposed winner. The decoder still needs a way to find that winner without trying the whole grid.

Distance without a square root. To find the closest point, compare squared distances. The smaller of two nonnegative lengths also has the smaller square. Squared distance has a useful extra feature. It adds the costs from separate positions. A change in just one setting alters one term in that sum. This makes it cheap to compare all the ways to fix one bad parity check. When two choices give the same total, the choice among ties needs a rule shared by the analysis and implementation.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** An arbitrary grid need not have the same list of walls. Equality on a wall gives equal distances and leaves the tie rule relevant.
**Try it:** Take centers at zero and ten on a line. A point lies at six. Which is nearer? Answer: Its distances are six and four, so ten wins. A point at five ties. This is the simplest instance of comparing a signed distance with the halfway mark.

### P51. One orbit with several noise laws
**Where we are:** Appendix B, manuscript lines 1152-1178.
**What the passage is doing:** An orbit is the set reachable by repeated allowed moves. The orbit in the appendix meets each product class but covers only part of the full list of faces.
**In ordinary language:** Color every opposite pair according to its class under the product rule. Now change the allowed moves to ones that respect the geometric form. Start from a single pair and mark everything you can reach. You see all the colors. That tells you the two groupings answer different questions. Counting the marked pairs of each color also checks that none were counted twice. A further test asks whether changing coordinates respects how the decoder groups points into messages. Even a turn that preserves the grid can fail this test.

Counting without guessing. An allowed move may take an object back to itself. Several moves may also lead to the same new object. Make a set of distinct outputs before you count them. For opposite pairs choose one way of writing each pair so the negative copy is never added again. Sorting that set by a second rule lets you see which groups it meets. The row total should match the size of the set, and no part can be larger than its entire group.

Try comparing the allowed moves with those that preserve a product of two lists. Crossing class boundaries then has a concrete meaning.

Which moves preserve a product. Make a change to the index used by a polynomial. To respect multiplication, apply that same change to both inputs. A further shift of the product can be made by shifting just one input. Shifting both would move the result twice. These rules give a concrete set of moves to try on a direction. For a probability argument you must still check the input weights. When a move reverses some signs, a draw with equal chances at opposite values can absorb those reversals.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Reaching every color is weaker than reaching every point. A path between two pairs supplies no comparison of their crossing chances by itself.
**Try it:** The marked counts are twelve, eight, four, eight, sixteen and eight. How many of the one hundred and twenty pairs are unmarked? Answer: The marked counts add to fifty six. Subtracting leaves sixty four pairs. Every color is represented in the marked part despite that gap.

### P52. What equal spread can hide
**Where we are:** Appendix C, manuscript lines 1179-1193.
**What the passage is doing:** The appendix compares moments of a single product before the last rounding. A moment here is the mean of a power of a random score. The fourth powers distinguish two directions.
**In ordinary language:** A tutor has two stacks of signed scores. The signs balance in each stack. She squares them and gets the same average. It would be tempting to reuse one stack to answer every question about the other. Now raise the scores to the fourth power. Large scores receive much more weight. The averages can separate. This proves the two full lists have different distributions. It still leaves open which stack puts more scores beyond a particular line. To answer that question the paper computes the relevant counts.

Why the fourth power helps. Squaring makes the two signs of a number contribute equally. Squaring again gives much more influence to scores far from zero. If all you know is the mean square, different lists can fit the evidence. A fourth power check may distinguish them. In the product calculation it picks up the way terms made from the same inputs combine. The check comes before the full noise sum is formed. For a claim about the final decoded word we still need the other terms and the right boundary.

Rows built from the same random inputs can have hidden links. A calculation using only one place at a time would miss their effect.

A joint check on several places. A sparse wall asks about a pair of places. A dense wall can involve the whole byte. To count how often a combination arises, keep the relevant places together as a single outcome. The proof compares the weight of each such outcome with the weight under a uniform draw. Once a common upper factor has been established, even a complicated set of outcomes can use that factor. The number of places sets the power of the factor in the final sum.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** Equal variance does not fix a tail. Different fourth moments of one product do not give a failure rate for the final code.
**Try it:** One draw gives either sign of one equally often. Another gives zero most of the time and either sign of two with total chance one quarter. What are the second and fourth moments? Answer: Both second moments are one. The fourth moments are one and four. The rare large value matters more after the second squaring.

### P53. A second route to an upper bound
**Where we are:** Appendix C, manuscript lines 1194-1213.
**What the passage is doing:** An exponential weight gives another way to limit rare large scores. The appendix also checks how a small bias in the last rounding step makes a sign pattern matter.
**In ordinary language:** Give a score twice the weight for each step it rises. Every score at or beyond a fixed height now contributes at least the weight at that height. Divide the mean weight by that minimum to get an upper bound on the chance of crossing. This idea lets the calculation work with one number per factor. For the signs, imagine a scale that reads a little high. Adding readings adds the bias. Subtracting equally many readings cancels that part. The balance of signs can therefore affect even a squared score.

A trace of bias. An error with nearly balanced endpoints can have a small nonzero mean. Pair every positive value with its negative. Equal counts cancel their contributions to the mean. A single extra occurrence at an endpoint leaves a contribution proportional to its distance from zero. In a signed sum of such draws, add the signed means before squaring the average. Averaging the squares is a different operation. It also includes the variation of the sum about its own mean.

A bias in the last draw and a difference in product moments are separate reasons for keeping the directional calculation. Look at their order.

Why the fourth power helps. Squaring makes the two signs of a number contribute equally. Squaring again gives much more influence to scores far from zero. If all you know is the mean square, different lists can fit the evidence. A fourth power check may distinguish them. In the product calculation it picks up the way terms made from the same inputs combine. The check comes before the full noise sum is formed. For a claim about the final decoded word we still need the other terms and the right boundary.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** The weighted bound can leave room above the true chance. A zero sum of signs cancels a common mean but need not cancel the random part.
**Try it:** Suppose the mean weight is four and every qualifying outcome weighs at least thirty two. How common can the outcome be? Answer: At most one in eight. More than that would already consume more than the total mean weight, even before counting the other outcomes.

### P54. When a crossing costs a byte
**Where we are:** Appendix D, manuscript lines 1214-1248.
**What the passage is doing:** The appendix groups bytes by the size of their shift along a dense direction. It subtracts a bound for reaching another copy of the sent word after a strict crossing.
**In ordinary language:** Mark a path along a row of colored tiles. Each color comes back at regular intervals. Leaving the starting tile guarantees a change of tile. A long jump might still land on the same color. Count definite departures first. To count color changes from below, remove a safe upper limit for such long jumps. Check each place for the size a return would need. Opposite shifts here share an estimate. The chosen signs balance and the final errors follow the stated independent law.

Bounding a return. To land on a distant copy of the starting label, the noise must travel far enough in at least one place. One can bound that event by adding safe tail estimates for the separate places. A bound for being too far to the right must also account for being too far to the left. Once both sides have been included, check the total against the chance of a sure exit. The difference is useful as a lower estimate only when the return charge is smaller.

The return charge covers a set of possible long jumps. Adding the separate chances for reaching a large distance avoids an assumption about joint jumps.

Counting a union. A union means at least one listed event occurs. On a particular draw give a mark for each event that takes place. If the union happens, the number of marks is at least one. Averaging over draws proves that adding the individual chances gives an upper bound. This argument needs no independence. If the same draw often triggers several events, the bound can be loose. For a lower limit it is safer to find a single event that already forces the outcome we care about.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A strict exit alone can overstate wrong messages. A symmetry argument for this direction need not hold for every dense choice.
**Try it:** The counts by shift size are one hundred and forty, one hundred and twelve and four. Are both signs still missing? Answer: No. These counts already sum to two hundred and fifty six. Doubling the two nonzero groups would overcount the bytes.

### P55. Where the missing probability goes
**Where we are:** Appendix E, manuscript lines 1249-1266.
**What the passage is doing:** One calculation rounds down a table of chances and records the missing mass. A second calculation uses arithmetic that rounds outwards to keep a true value between two endpoints.
**In ordinary language:** Imagine a jar of a thousand grains. Some go into labeled cups. You can see how many lie in the cups you care about. A few grains remain on the table. For a lower estimate, use only the grains in the chosen cups. For an upper estimate, allow every loose grain to belong to those cups. You have covered every way the loose grains could be assigned. This simple observation makes it possible to use short integer lists in place of much larger fractions. The check needs a trustworthy total for the jar.

Arithmetic near zero. Most decimal displays round to the nearest mark. That gives a readable number but can move an endpoint in an unsafe direction. Directed rounding means moving the lower endpoint down and the upper endpoint up whenever a step is inexact. This can be done even for very small chances. A second approach counts possible draws with integers and keeps all remainders as an allowance. Agreement between these methods tests the arithmetic. Both still need the same event and the same sign conventions.

Keeping an upper total safe is a second rounding problem. It comes after estimating the small probabilities and uses a separate choice of common unit.

Small units and safe rounding. Choose a single unit far smaller than the target. Divide every allowance by that unit. A fractional result can be rounded up to a whole number as long as the entry is an upper allowance. Doing this separately can add a few units beyond what you would get by rounding the total once. The small difference is expected. Check each column by adding the printed entries exactly, then restore the common unit. Two checks that round at different stages can both give valid ceilings.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Discarded mass is still part of the upper estimate. Renormalizing the cups could put extra mass in the wrong place for a lower estimate.
**Try it:** The retained counts total nine hundred and ninety of a thousand. Seven are in the tail. What interval encloses the true tail? Answer: At least seven and at most seventeen per thousand. The ten loose grains can all lie inside the tail or all outside it.

### P56. Counting sums around a circle
**Where we are:** Appendix E, manuscript lines 1267-1281.
**What the passage is doing:** The scalar calculation records outcome counts as coefficients of a polynomial. An independent calculation works around the circle from the start. They must agree after the shift is restored.
**In ordinary language:** Put a token at each possible integer score. Piles of tokens count ways of reaching the same value. Pair two lists and add the positions for each pair. Multiplying polynomials carries out this same count because powers add. To keep only nonnegative labels we can slide the row before multiplying. The total slide grows with the number of lists. Undo it before winding the row around a clock. A second method winds the row first and adds positions on the clock. The two results test the bookkeeping of that slide.

A clock for coefficients. A residue is the remainder after taking away as many full turns as needed to land in a chosen range. Two positions that differ by a whole turn have the same residue. A calculation on ordinary integers can visit many copies of a clock position. Add their counts before testing a decision rule defined on the clock. For a different test defined on the unwrapped score, keep the copies apart. This distinction separates the scalar residue test from a projection before reduction.

Two ways to produce a table can check one another. To see what the agreement proves, write down the inputs they have in common.

A claim with a premise. A proof can be completely correct about a statement that starts with a condition. For example, suppose every face event has a specified upper bound. Adding those bounds can then limit the chance of a wrong message. Checking the addition leaves the face events to be verified. Make two columns when reading a result like this. Put what the calculation takes in on the left. Put what comes out on the right. Look for the earlier argument that supplies each input.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A polynomial of counts need not have total mass one. A shift harmless on an infinite list can move a residue into the wrong error set.
**Try it:** Slide each of three rows right by two places. A final score is labeled eleven after addition. What was its old label on a clock of length seven? Answer: The slide was six. Subtracting six leaves five. Omitting the correction would put the score at four.

### P57. A different question about a lattice
**Where we are:** Appendix F, manuscript lines 1282-1314.
**What the passage is doing:** Gaussian smoothing asks how broad a bell shaped weight must be to suppress the contribution of nonzero points of a related grid. The table gives sufficient widths.
**In ordinary language:** Imagine laying a smooth sheet over a pattern of bumps. A wider blur makes the ridges harder to see. The precise test uses a second grid called the dual. Its points give whole numbers when paired with every original grid point. Put a weight on each nonzero point of this second grid. Far points get very little weight. Increasing the width parameter in the stated formula shrinks the weights further. The table checks that the whole sum falls below the chosen tolerance. This is a geometric test with a different purpose from counting errors.

Check which scale is fixed. Imagine stretching all distances on a grid by a common factor. If the unit on your ruler stays unchanged, a fixed numerical cutoff can now describe a different region. A second grid defined by integer pairings changes in the opposite direction. This is why the appendix states its scale before quoting a width. Always compare two values in the same convention. The table also names the tolerance used for each row. A stricter tolerance generally demands more smoothing.

Comparing widths in a common row also requires a common direction of inequality. Two sufficient widths need not order the actual least widths.

Keeping a ratio safe. A ratio compares two positive quantities by dividing the first by the second. One way to check the direction of a bound is to hold one quantity still. Increasing the top raises the ratio. Increasing the bottom lowers it. For a safe ceiling choose the largest allowed top and smallest allowed bottom. For a floor reverse both choices. This test needs a positive bottom. If a calculation only gives zero as a possible lower endpoint, division by that endpoint gives no finite ceiling.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A sufficient width need not be the least width. A small sum in this test cannot replace the measured direction law of the code.
**Try it:** A proposed width gives a nonzero sum below a chosen limit. Increase that width while leaving the grid unchanged. Can the sum exceed the limit? Answer: No. Every nonzero term decreases and all terms are positive. The same argument gives no such guarantee if the grid changes.

### P58. Timing one small piece
**Where we are:** Appendix G, manuscript lines 1315-1348.
**What the passage is doing:** The first timing table isolates the work of encoding and decoding a message. It compares ways of implementing the lattice rule on the measured platform.
**In ordinary language:** A baker wants to know how long it takes to shape one roll. Time just the shaping step and repeat it many times. If the baker washes a tool once per batch the average per roll differs from washing it each time. In the program one choice sets a processor mode around a loop. Another saves and restores the setting for every call. Those two ways of timing answer different questions. The table labels the one-item-at-a-time lattice program non-vector so it stays distinct from the one-bit scalar message rule.

Costs inside a loop. There are two natural ways to time repeated work. Set up the machine once and then run the task many times. Or start each task by preparing its own working state and restore the original state after every run. The first choice spreads a fixed cost over the whole batch. The second charges it to each call. Both can be useful, but a speed claim needs to say which one supplied the timings and whether the surrounding application can use it.

Each entry represents several runs. Before comparing two calls, decide what it means to summarize those runs and which variation the printed range records.

Reading a timing range. Sort a short list of observed times and take its middle value. That is the median for an odd number of observations. The lowest and highest values give the observed range. The range makes no promise about a future run. If a range of changes crosses zero, some trials may favor one version and some the other. The sign convention in the table tells you which is which. The middle trial need not look like an average work day.
**Evidence status:** Measured - dated observations. The timings concern the reported trials.
**Do not accidentally conclude:** A faster isolated call need not shorten the complete operation by the same fraction. The non-vector lattice program is different from the scalar message rule.
**Try it:** Suppose one decoder takes 1,200 nanoseconds and the other takes 100 nanoseconds. What speed ratio does this suggest? Answer: Divide 1,200 by 100 to get a factor of 12 for that small task alone. Neither number describes a full decapsulation call.

### P59. Timing the full operation
**Where we are:** Appendix G, manuscript lines 1349-1395.
**What the passage is doing:** The next tables time the full process of getting the shared result back. All variants of the same rank use the same reference in a given cycle.
**In ordinary language:** First compare the times within each run. Then sort the changes and take the middle one. The middle times of the two lists can come from different runs. Dividing them can give a different result. In the last row both lattice programs ran slower for full decapsulation than both the standard baseline and the wider lattice runs. This held in all five cycles. The extra time was at least 5,000 nanoseconds per call above the wider lattice runs. It was also at least 4,900 nanoseconds above the standard baseline. That exceeded the entire isolated decoder time of about 150 nanoseconds vector and 1,360 nanoseconds non-vector. Isolated decoder medians shifted by less than five nanoseconds, and full encapsulation ran faster in every cycle. The cause inside the compiled decapsulation binaries was not identified. A quick step by itself tells us little about the whole job. One test compares files of the same size. The clock test also changes the size.

Reading a timing range. Sort a short list of observed times and take its middle value. That is the median for an odd number of observations. The lowest and highest values give the observed range. The range makes no promise about a future run. If a range of changes crosses zero, some trials may favor one version and some the other. The sign convention in the table tells you which is which. The middle trial need not look like an average work day.

A full timing measurement answers a practical question about an implementation. It has a different scope from the numerical proof of a probability.

Three kinds of question. Does the program return the right value on the tested inputs? Do two inputs lead to the same kinds of branches and memory accesses? How much time does a complete call take? An answer to one question can leave the other two open. A fast program may choose different paths. A program with no detected path difference can still return the wrong result. Keep the label of the tested build with every observation. It identifies which version the evidence describes.
**Evidence status:** Measured - dated observations. The timings concern the reported trials.
**Do not accidentally conclude:** The timing baseline used the standard length. Both sides of the reliability test used the shorter length. A positive change in time means the work took longer.
**Try it:** Take paired times of ten and twenty, twenty and ten, then thirty and sixty. What is the median change? Answer: The changes are plus 100, minus 50, and plus 100 percent. Their median is plus one hundred. Both sets of times have median twenty, giving a different ratio.

### P60. Why a simple estimate stops early
**Where we are:** Appendix H, manuscript lines 1396-1423.
**What the passage is doing:** The elementary argument splits the public calculation into smaller arithmetic slots. A slot is a component where one can check whether all entries of a short vector vanish together.
**In ordinary language:** Imagine a bank of counters. For most input lists every counter gets a contribution that can range freely when the public table is chosen. A counter with all the relevant weights zero loses that freedom. The simple estimate treats every run with any such counter as if the whole message failed. That is safe for a ceiling. It can also be costly. Counting how often the counter is disabled says little about whether the remaining noise is enough to damage a byte. The main proof addresses this second question for the most expensive cases.

A regular input. Think of a calculation split into a set of smaller slots. A regular input leaves enough freedom in every slot for the public draw to spread over all possibilities in the required step. If all the needed weights vanish together at a slot, that argument fails there. It is the argument that needs repair. The receiver may still recover the message. The paper sorts the troublesome inputs by how many slots are affected so that it can use different estimates for different cases.

Splitting up the troublesome runs is effective only if no case falls through the split. The final part of the paper prices the largest group of zeros.

How the last ceiling enters. To bound the chance of at least three common zeros, consider all sets of three distinct slots. Put the slots in increasing order so that a reordering never produces a new test. A single bound that works for every such set can be multiplied by the number of sets. The argument still needs separate tests for exactly one and exactly two. Adding the charges for those cases and the ordinary case puts the last ceiling in the context of the full comparison.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** A missed target for a ceiling does not prove a design fails. A slot with zero weight need not force any particular bit to change.
**Try it:** A sensor loses a signal on one run in a hundred. The target is one failure per thousand. Can charging every loss as a failure prove the target? Answer: No. That charge alone is ten times the limit. It gives no minimum on actual failures.

### P61. Testing several zeros at once
**Where we are:** Appendix I, manuscript lines 1424-1440.
**What the passage is doing:** For three or more common zeros the proof can afford to charge the whole event. It needs a joint bound for polynomial evaluations, because they reuse the same coefficients.
**In ordinary language:** Think of three judges adding the same marks with different weights. Even if each sum rarely lands on zero, the three chances cannot simply be multiplied. The paper trades the test for zero for a sum of waves. A wave here is a repeating pattern of values. Across a full cycle, opposite phases can cancel. One constant term stays. The proof needs to control the other terms. An integer determinant, a signed measure of how a linear map scales volume, keeps a nonzero wave from having all its relevant weights too small.

A test made of waves. A full turn around a circle brings an arrow back to its starting direction. Equally spaced arrows around a full circle add to zero. If every arrow instead points in the same direction, their average keeps its full length. This gives a way to test whether a whole number is zero on a clock. Average the arrows for all repeated steps of that size. With a zero step all agree. With a nonzero step the visited directions cancel over a complete set of turns.

The evaluations share inputs. That makes a joint estimate essential. Compare this use of waves with a direct conditional count for two tests.

Paying for an intersection. An intersection means both tests succeed on the same draw. Start with one test and keep only the draws that pass it. On every retained outcome of the first stage, bound the chance of passing the second stage with the remaining randomness. Multiply that uniform bound by the chance of reaching the second stage. This works without assuming that the tests are independent. The key is that the second bound applies after fixing everything already used by the first test.
**Evidence status:** Analytic. This step uses a mathematical argument with the stated inputs.
**Do not accidentally conclude:** A zero at one point cannot be treated as a new independent draw at the next point. Ignoring the constant wave can erase real probability.
**Try it:** Two judges use identical weights on one fair bit. Each gets zero half the time. How often do both get zero? Answer: Half the time. Multiplying their chances would give a quarter and would be unsafe as an upper bound.

### P62. The last rare event
**Where we are:** Appendix I, manuscript lines 1441-1454.
**What the passage is doing:** The final step handles pairs of roots even when their fourth powers agree. A bound for triples then supplies the last integer in each column of the deterministic comparison.
**In ordinary language:** Pick three distinct slots from the full list. Bound the chance that all the required tests vanish there. Add that allowance over every possible triple. A sample with four bad slots appears several times. That is safe because this part of the argument needs an upper bound. The calculation uses separate estimates for two ways in which a pair of roots can be related. A simpler version keeps extra room. It gives a larger last charge but still fits the total. The small size of this charge only becomes useful when every other case has also been included.

How the last ceiling enters. To bound the chance of at least three common zeros, consider all sets of three distinct slots. Put the slots in increasing order so that a reordering never produces a new test. A single bound that works for every such set can be multiplied by the number of sets. The argument still needs separate tests for exactly one and exactly two. Adding the charges for those cases and the ordinary case puts the last ceiling in the context of the full comparison.

A finite sum of waves lies behind the pair and triple estimates. It explains why one term remains even when most of the other terms shrink.

A test made of waves. A full turn around a circle brings an arrow back to its starting direction. Equally spaced arrows around a full circle add to zero. If every arrow instead points in the same direction, their average keeps its full length. This gives a way to test whether a whole number is zero on a clock. Average the arrows for all repeated steps of that size. With a zero step all agree. With a nonzero step the visited directions cancel over a complete set of turns.
**Evidence status:** Modeled - locked assumptions. The bound depends on the experiment in the paper.
**Do not accidentally conclude:** Adding the two versions of this charge would double count it. A bound on triples alone does not cover a single bad slot.
**Try it:** How many triples can be chosen from four bad slots? Answer: Four. Leave out one different slot each time. A sum over triples counts that case four times. An upper bound allows this overlap and still covers every sample with at least three bad slots.

