2015-09-27T09:31:XX-05:00 [America/Chicago]

Keynote: Matthias Felleisen

26 January 1995: conception of Racket

- some languages have propaganda lines
- Racket's is: "Racket is a programming-language programming language"
- Why would we want *more* languages? (Aren't there more than enough already?)
  * ex. corporate officers sitting in a board room, talking different languages (even if they're all embedded in English)
- Racket is meant to be the common substrate underlying the particular languages we devise to solve specific problems
- How do you connect these languages
  * someone says "hygienic macros!"
  * ... then Matthias screams at you
- Macros are not the answer
  * or, they're only a small part of it
- How to safely communicate values between different languages while maintaining their integrity?
  * well, we don't have an answer for this; it's ongoing research.

- Racket is a "full-spectrum programming language"
  * [this brings to mind antibiotics; is a programming language a means of countering disease?]
- contracts, which can be hardened to types
- but also, soon, the combination will be available (contracts in typed racket)
- future: temporal contracts
- future: dependent types

- Racket internalizes its programming environment (IDE, tools, etc.)
  * use racket to link modules
  * use racket to compose OO classes
  * [later] can't *really* internalize everything, but we push towards that and back off when we realize it's a mistake

- Racket needs a design feedback loop
  * meaning: "Racket needs victims"
  * "There's nothing better than having middle school kids hacking on your software. There is no more painful experience."

- "Bug reports prove that you exist. Dan wants to exist. Please send him bug reports."