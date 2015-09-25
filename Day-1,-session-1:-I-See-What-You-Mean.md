2015-09-25T09:22:XX-05:00 [America/Chicago]

# Keynote: I See What You Mean

- Query languages as DSLs for building distributed systems.
- Using model-theoretic semantics (instead of operational semantics) to guarantee the correctness of the program.
- Rather than starting with programs and determining possible outcomes, what if we wanted to do the reverse (e.g., to debug a program)?
- Speaker seems to be advocating datalog for (more) general programming. Or specifically distributed systems, because they're the ones that have too many possible (bad) outcomes for us to anticipate otherwise.
  * Ah, actually, speaker became frustrated with datalog, because it couldn't do everything he wanted.
  * Dedalus (his replacement for datalog): time is explicit, so that we can model message sends
  * When you add temporal operators to datalog (and get dedalus), you wind up with infinitely many, infinitely large models
  * So we need a way to generate *interestingly different* outcomes
  * Problem is that determining confluence of outcomes in undecidable
  * The negation-free fragment of dedalus (by the CALM theorem) is deterministic and confluent
- Languages based on dedauls: bloom, blazes, eve (programming environment for non-programmers)

