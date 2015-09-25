2015-09-25T13:42:XX-05:00 [America/Chicago]

- Speaker starts with the claim "I'm not a *real* programmer," which he thinks is behind a lot of other claims people make, like "I write tests, so I don't need types."
- Known knowns: we can't determine if this program halts
- Known unknowns: does P=NP?
- Unknown unknowns: ???
- Ideology (unknown knowns)

- Types and tests
  * Claim: "Python needs tests, because there's no type checker."
  * Claim: "I write tests anyway, so I don't need a type checker."
  * So, either types & tests are equivalent, or both of these people are wrong.

  * The dynamic programmer's perspective
    - "What will happen if I pass in `null`? The ever-present question..."
    - What happens if I pass in negatives, dates, etc.
    - Obvious conclusion, examples don't prove anything about categories of behavior.
  * The static (ML, Haskell) programmer's perspective
    -  Well, we *can't* pass in dates, null, etc.
    - But what about negative numbers or numbers > 1?
      *  [Of course, some type systems can check this. ML cannot.]

- "Python needs tests..." => "Correctness comes exclusively from categories" ("which would be true, if you had an arbitrarily powerful type system")
- "I write tests anyway" => "Correctness comes exclusively fom examples"
- Speaker: "I think these are real beliefs. If you doubt that, read Hacker News for a few weeks."

- 2015 Claim: "But I need NULL!" => "NULL is the only way to represent absence."
- 2010 Claim: "FP is slow!" => "No faster immutable datatypes exist."
- 2000 Claim: "GC is impractical!" => "No better GC algorithms exist."

- A lot of these claims -- the ones that boil down to "this example proves the rule" -- are easily disputed
- But ones like "Correctness comes exclusively from categories / examples" is a lot more difficult, as is "I am not a real programmer."
- Hacker News: where you can always see ideology at work
- Not that all ideology is bad, just that it's powerful, so when it is bad, it can be very bad

- Speaker recommends film "Pervert's Guide to Ideology"
- Dan Grossman's course CSE 341 (first half)
- Speaker is working on an introductory book: destroyallsoftware.com/book
