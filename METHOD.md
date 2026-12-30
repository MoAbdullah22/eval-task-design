# Method: how these tasks are built

An evaluation task is a small, honest experiment. You take a real repository, describe a change a
maintainer would plausibly accept, and write the tests that decide whether the change is right. If
the task is well built, a competent engineer who reads the statement and knows the codebase can get
there, and the ones who do not get there fail for a reason you can name. If it is badly built, the
solver is guessing, and the score measures luck.

This document is the reasoning behind the problems in this repository. It is written generically
on purpose: the rules are about task design, not about these particular problems, and they hold for
any repository, any language and any solver.

## 1. What a task is made of

Four artifacts, and they have to agree with each other:

- **A repository at a pinned commit.** Pinned, because a task that changes underneath its own tests is
  not a task. The container is pinned for the same reason: the measurement should not depend on which
  version of a toolchain happened to be installed.
- **A statement.** Plain prose, the length of a long issue, written in the repo's own vocabulary. It
  says what must be true when the change is done.
- **A test patch.** The executable half of the same statement. Every test is a sentence of the
  statement made mechanical.
- **A container.** The environment the tests run in, so that "it passes" means the same thing on two
  machines.

The statement and the tests are one artifact in two halves. A statement without tests is an essay; a
test without a sentence behind it is a trap. If you change one, you change the other in the same
commit, or you have published a lie.

No solution ships with these problems. A published solution turns a task into a tutorial: the reader
follows the reference instead of thinking. The interesting part of task design is the reasoning, and
that is in this document.

## 2. Start from the repository, not from an idea

The order matters. An idea that arrives first gets fitted to the codebase afterwards, and it shows:
the task stops being something the repo would accept and becomes a puzzle wearing the repo's clothes.

So the first pass is reading, and it has four outputs.

**The pipeline.** What does this codebase actually do, end to end, in the order data moves through
it. Not the module list. The path a value takes from input to output, and every place it changes
shape on the way.

**The entanglement zones.** The values that many places read and few places own: an identifier, a
flag that changes the meaning of everything downstream, a structure that is copied in three modules
with slightly different rules. These are where a change becomes expensive, and therefore where a task
becomes interesting.

**The conventions.** How tests are written and named here, how errors are raised, whether results are
returned or passed through a mutable object, whether the public surface is generated or hand written.
A statement that ignores the house style reads as foreign, and a solver who follows the house style
gets punished for it.

**What is already there.** Search for the feature under its own name and under three synonyms. A task
whose answer is one search away from an existing implementation measures retrieval. A task whose
nearest neighbour is a half-finished abstraction in the same module measures engineering.

The change you pick should be one the project would plausibly merge: same vocabulary, same layer,
same level of ambition. That constraint sounds limiting and is not. Almost every real feature request
in a healthy repository is exactly this.

## 3. Difficulty lives in the work, not in the wording

There are two ways to make a task hard. You can make the reader work out what you meant, or you can
make the reader work out how to do it. The first is cheap, and it is a defect. The second is the
whole craft.

A task is hard for the right reason when a competent engineer, having understood the statement
completely, still has to think. The difficulty is then in the shape of the problem: a property that
holds over the whole document rather than in one function, a contract that cuts against the idiom the
codebase already uses, a seam where two locally correct pieces meet and disagree, or a rule that is
obvious on the simple case and wrong on the composite one.

Four sources, roughly in order of how much they are worth:

**A global property.** Correctness is a fixed point, or an invariant over the whole input, so no
local patch converges. The solver can write something that passes the first three examples and be
structurally unable to pass the fourth, because the fourth needs the whole thing to be computed
again in a different order. This is the strongest source, because it cannot be papered over.

**A contract that fights the codebase.** The natural home for a piece of state is the repo's own
convenience container, and that container quietly refuses the value the contract requires. Or the
obvious generalization of an existing function is right for every case except the one the statement
names. The work is real, the wrong answer is what good instinct produces, and the failure message
comes from a file the solver never opened.

**A seam between two subsystems.** Each side is correct on its own and the pair is wrong, because one
of them normalizes something the other assumed was raw. These tasks are valuable and easy to
mis-write: the seam has to be visible from the statement, or it is a coin flip rather than a problem.

**A cross-product cell.** Two independent variations, where each works alone and the combination does
not. Cheap to design, useful as a second wall, and a poor lead. A task built on cross-products alone
reads as a checklist.

What none of these is: breadth. A hundred tests that exercise one rule measure one thing, and a
hundred rules that each work independently make a task that is long rather than hard. Length is the
easiest thing to add and the least valuable.

## 4. One trap, one axis

A trap is a place where a careful, well-read engineer does the natural thing and is wrong.

Each trap needs four things, and if any of them is missing it is not a trap, it is a bug in your
task:

1. **One mechanism.** You can say in a sentence why the wrong answer is attractive.
2. **One wrong instinct.** The mistake is what an experienced person does, not what a careless one
   does. If only a beginner falls in, you have written a spelling test.
3. **One sentence in the statement that makes the right answer findable.** Not the answer. The
   information that makes the answer derivable by someone who reads carefully.
4. **One test that fires only on it.** Not a family of tests that fire together. One, so that a
   failure tells you which instinct was wrong.

And the traps have to sit on separate axes. This is the part that is easy to get wrong and expensive
to discover late.

Two traps on the same axis are one wall with two names. If both fail together, a solver's run tells
you that they did not get there, which you already knew, and tells you nothing about which piece was
missing. Worse, they interact: fixing the first exposes the second, so a solver who repairs one and
reruns sees a new failure and concludes they broke something that was working. The result is a task
where the failure signal is noise.

Two traps on different axes behave completely differently. Each one has its own failure signature,
they can be solved in either order, and a partial solution is legible: you can see which of the two
the solver found. That legibility is the whole value of a test suite. It is also what makes a task
fair, because the solver who fails can be told, truthfully, what they missed.

The practical rule: for every trap you write down, write down the axis, and if two share an axis,
delete one. The temptation to keep both is strong, because both are good traps. Keep the better one.

## 5. The statement

The statement is where most tasks are won or lost, and it is the part that looks easiest.

**State obligations, not mechanisms.** "Every comment survives a format pass" is an obligation. "Walk
the gaps between AST spans and consume each exactly once" is the reference implementation. The second
sentence is a gift, and it is also a lie, because a different implementation can satisfy the first
and not the second.

**Pin the call shape of everything new.** Names, argument order, arity, return type, and the shape of
the return value, down to whether a collection comes back as a list, a tuple, or an object with
fields. Error types too. This is not hand holding; it is removing a lottery. A solver who builds the
right thing behind the wrong signature has done the work and scored zero, and nothing in the result
distinguishes them from a solver who did nothing.

**Give every noun an extent.** "The attributes" is not a specification. "The attributes that describe
the image relative to the detector, which are these four" is. Naming a family by its purpose is fine
as long as the purpose decides membership; naming it by a word that could mean three families is how
a test ends up asserting something the statement never covered.

**Put the exception in the same sentence as the rule.** A rule in one paragraph and its exception
three paragraphs later is a rule nobody reads correctly. "Every record is discarded, unless the
record is the last one in its block" is one sentence and cannot be half-read. Written the other way
round, it becomes the most common source of unfair tests: the test checks the exception, the reader
remembers the rule.

**State the end state, not the procedure.** "The record is gone and the indices are consistent" leaves
the solver free to choose a strategy. "Delete the rows, then re-index, then compact" is your
implementation and it forbids a better one.

**Say what is unconstrained.** If two answers are both acceptable, say so, or the tests will pin one
of them and the other, equally correct, will fail. This is the cheapest fairness insurance there is
and it is almost never written.

**Order anything that returns a collection**, or say explicitly that the order is not part of the
contract. Silence here produces tests that fail on a correct implementation because a dictionary
iterated differently.

**Keep it under a page and a half, in prose.** No headings, no bullet lists, no tables. A maintainer
writing a careful issue does not format it like a specification, and the formatting invites the
reader to skim the parts you most need them to read.

## 6. What the statement must not contain

**Examples that name the trap.** An example is a demonstration, and a demonstration of the exact
syntactic form the trap lives in disarms it. You can state the rule and keep the example, or state
the rule and delete the example, but not both. If the rule is unclear without the example, the rule
is unclear.

**Adjectives that point.** "Careful", "subtle", "note that", "be sure to". Each one is an arrow
pointing at the hard part. The reader should find it by reading, not by following the arrows.

**Numbers you invented.** A tolerance, a cap, a multiplier, a limit. Either the number is part of the
contract and belongs in the statement with its reason, or nothing should need it.

**Anything about how the task is judged.** How many tests there are, what score it should get,
which part is considered hard. The solver is solving a problem in a codebase, not taking your exam.

**Hints about your own implementation.** The data structure you chose, the order you compute things
in, the helper you added. Every one of those is a constraint on the solver that the statement never
justified.

## 7. Why an unstated constant makes a test unfair

This deserves its own section because it is the most common defect in evaluation tasks and the one
most often mistaken for difficulty.

An unstated constant is any value a test requires that the statement does not give and that no
reading of the codebase can produce. It comes in three shapes.

**A magic number.** A tolerance, a cap, a step count, a multiplier. The test asserts a result that is
only reachable with the number the author had in mind. A solver who understood the problem perfectly
and chose a different reasonable number fails, and the failure looks identical to not understanding
the problem.

**A representation.** A tuple where the test wants an object, a list where it wants a generator, a
string where it wants an enum. Nothing about the problem says which, and the test decides.

**A strategy.** A subdivision count, an iteration order, a cache, a specific helper. The test asserts
on the shape of the computation rather than its result.

All three have the same effect: the test stops measuring the work and starts measuring whether the
solver guessed the author's mind. And the failure is silent, because a wrong guess and a wrong
implementation produce the same red.

The fix is never a smaller number. Three moves, in order of preference:

1. **Remove the need for the constant.** Assert a relation instead of a value. If the correct answer
   is orders of magnitude away from the wrong one, an epsilon that only excludes float noise is not a
   constant at all. If the property is "the count does not grow with the input", assert that, not a
   bound.
2. **State the constant.** If the contract genuinely needs a number, put the number in the statement
   and say why it is that number. Then it is part of the problem.
3. **Delete the test and accept the lost coverage.** Sometimes the coverage was never real.

And a related lesson that costs people weeks: an under-specified claim has no finite set of
alternatives you can rule out one at a time. If a reviewer says "but a competent engineer could also
read this as X", and you exclude X by name, the next review will find Y. Two rounds of that is the
signal that the sentence is the problem, not the alternatives. Rewrite the sentence to make the
answer derivable, or disclose the construction and accept that the task is easier.

The mirror image is just as common and less discussed: a statement that promises a constraint no test
checks. That is not unfair to the solver, but it is dishonest, and it teaches whoever reads the task
to satisfy sentences that nothing measures. If you write a sentence, test it. If you cannot test it,
it was not a requirement, it was atmosphere.

## 8. Tests that measure behaviour, not implementation

A test is a sentence made mechanical. Four questions per test, all four answered before it ships:

1. **Which sentence justifies it?** If you cannot point at the words in the statement, the test is
   asserting something you never asked for. That is the definition of an unfair test.
2. **Which wrong implementation does it kill?** If you cannot name one, the test measures nothing.
3. **Which correct implementation could it fail?** If you can name one, it is unfair, whatever it
   kills.
4. **Does it pass without the feature?** If it does, it is not testing the feature.

A few rules that follow from those questions.

**Assert the outcome, never the strategy.** "The result is these intervals" is behaviour. "The
result was built by merging adjacent intervals in this order" is implementation, and it is your
implementation.

**Never assert exact floating point equality** unless the values are exactly representable and the
computation is exact. Assert a tolerance, or better, a relation that holds regardless of the last
bit.

**One rule, one test, plus a near miss.** A test that only checks the easy side of a rule cannot tell
"understood" from "guessed". For every rule, add the case that is one step away from the case the
solver will try first: the boundary, the empty input, the composite form, the second of two similar
names.

**Determinism is part of the test, not the environment.** No wall clock, no network, no random
without a seed, no dependence on the iteration order of an unordered container, no absolute paths, no
dependence on core count. A test that depends on any of those will eventually disagree with itself,
and a suite that disagrees with itself cannot measure anything.

**Every test must be able to fail.** A test that passes on the unmodified repository is not a test of
the change. A test whose assertion is vacuous (comparing a value to itself, asserting that a list is
a list) is worse than no test, because it counts.

**For anything numerical or geometric, use an independent oracle.** Brute force, an alternative
derivation, a property that must hold. A second copy of your own arithmetic agrees with your own
mistakes.

**Keep the mapping.** Every test traces to a sentence, and every sentence has at least one test. Walk
it in both directions before shipping: sentences with no test are atmosphere, tests with no sentence
are traps. This walk is the single highest yield review there is, and it is mechanical, which means
it can be done on a bad day.

## 9. Proving the suite before anyone solves it

Four checks, in this order, before the task is worth measuring.

**The base fails.** Apply the tests to the unmodified repository and confirm every new test fails.
Any test that passes is measuring something that already exists.

**The reference passes.** Write the solution, run the suite, confirm all of it passes. If a test
fails here, the test is wrong until proven otherwise. The reference is not the authority on the
contract; the statement is, and the reference is your best attempt at it. When they disagree, one of
them is a bug, and it is usually the reference.

**Mutations.** Break the reference one rule at a time, in the way a solver plausibly would, and
confirm the specific test fires. A mutation that survives is a test that measures nothing. This is
how you find the tests that only look like tests.

Mutation results are insurance against false passes, and they are not a measure of difficulty. A
suite can kill every mutation you wrote and still be trivial, because mutations are your own defects
and solvers make different ones. Do not read a mutation score as a prediction.

**Replay.** Keep the attempts you have seen. When the statement or the suite changes, replay them
against the new version and read the delta. A number that moves because the text changed is a
measurement of the text, not of the task. And a replay against an older statement measures an older
task, which is the most common way a good prediction turns out wrong.

## 10. Reading a result honestly

Once real attempts exist, the number is the least interesting thing about them.

**Small samples are noise.** At a true rate of one in ten, five failures in a row happens more than
half the time. A batch of five cannot distinguish a hard task from an impossible one. Either run
enough attempts that the interval means something, or state the interval.

**Separate the lanes.** A strong solver passing and a weak solver failing is the expected shape of a
hard task. A strong solver failing everywhere is either a wall you did not intend or a defect in the
suite. A weak solver passing everywhere means the task is easy, whatever the design said.

**Audit every pass.** A pass is a claim, and claims get checked: did the solver edit a test, delete an
assertion, mock the thing under test, or leave a stale build artifact that made the suite grade the
wrong binary. A false pass is more damaging than a false failure, because it is invisible.

**Run the same patch twice.** If the suite disagrees with itself, the number means nothing. This is
cheap, and it is the only way to find the nondeterminism you did not know you had.

**Read the near misses, not the verdict.** A run that fails one test out of ninety tells you more
than nine runs that fail forty. The near miss is where the design is legible: it shows you exactly
which sentence the solver read differently, and that is the sentence to fix.

**When the band is wrong, ask which half.** Too easy: find what the convergent design structurally
cannot do, rather than adding more rules. If every solver builds the same architecture and that
architecture is sufficient, no number of extra tests will help. Too hard: find the sentence that is
missing, or the wall that no reachable path leads to. A task nobody can solve and a task that is
unfair look identical from the outside, and the difference is one sentence.

## 11. The gate list

Before a task is published, every line is true.

- The change is one the repository would plausibly accept, in its own vocabulary and at its own layer.
- The statement is prose, under a page and a half, with no headings, and no examples that name a trap.
- Every new API has its call shape pinned: name, arity, arguments, return shape, error type.
- Every noun in the statement has an extent, and every rule carries its exception in the same sentence.
- Every test traces to a sentence, and every sentence has a test.
- Every test fails on the base repository.
- The reference passes every test.
- Every mutation of the reference is caught by the test that was written for it.
- No test asserts a constant, a representation or a strategy the statement does not give.
- No test depends on the clock, the network, randomness, iteration order, absolute paths or core count.
- Two runs of the same patch agree.
- The container builds from the pinned commit and the suite runs inside it.
- Nothing in the published artifacts names a private path, an internal note, a grading rule or a
  number about how the task performed.
