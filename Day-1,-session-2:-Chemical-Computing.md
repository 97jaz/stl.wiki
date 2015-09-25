2015-09-25T10:10:00-05:00 [America/Chicago]

- "This presentation is rated G, but there will be short, intensive bursts of LISP code."
- The speaker is:
  * cutting her lawn
  * wearing a big hat
  * getting hit on the head
- Her vision resolves into tiny dots, and she says "Whoa! The grass is computing!"
- I think this is how she (and Keanu) says "Eureka!"
- We're not actually going to be computing with chemicals in this talk; we're going to be simulating chemistry (I think)
- Detour: a brief introduction to Clojure
- Example: computing primes
  * Common definitions of `is-prime?`, `gen-primes`
  * Uncommon definitions: prime reaction (single-step, try to divide one argument by the other, return quotient and divisor)
  * So, we're generating the prime factorization, I guess?
  * Called "gamma chemical computation"
- Second example: computing max by allowing pairs of numbers to collide and having the larger transform the smaller into a clone of itself
- Higher-order chemical programming:
  * Back to primes: what if you have the prime reaction *function* floating around, along with some numbers
  * When the function collides with a number, you (kind of) partially apply the function.
  * When the partially-applied function collides with another number, you perform the computation, yes, but you also "hatch" the saturated function application into the function itself and each of its results. In other words, the reaction takes place, and it releases "molecules"
- Processing is entirely concurrent, not sequential
- Claim: chemical programming can solve the dining philosopher problem more easily than traditional sequential programming
  * "If a thinking phil. molecule has two forks available and runs into an 'eat' molecule, it turns into an eating phil. molecule."
- Ex. mail system
  * Molecules: mailboxes, messages, network, servers
  * Membranes: inert molecules that separate molecules in the solution (limit what they can react with)
  * Properties: self-organizing, self-healing (if you add a "crash" molecule and "fix" molecules)
- Summary
  * Simple and elegant rules
  * Eliminates *incidental* sequentiality (I take it that essential sequentiality is provided by the reaction rules and membranes)
  * Robust systems via simple behaviors
  * "Nature knows what it is doing" (which, of course, is entirely false)
  * github: gigasquid/chemical-computing

