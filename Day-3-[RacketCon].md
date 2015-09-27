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

---

A #lang for All Seasons
(Ben Greenman)

- "Adapting to all circumstances"
- Greenman will be demonstrating iPoe (interactive poetry editor)
- 2000: recounts his love affair with MS Word in third grade
- 2010: MS Word fails him, doesn't know what to do with a poem

- What would an MS Word for poetry look like?
  * sure, he wants a UI that looks like MS Word and a DB backend, but what does the middle look like?
  * tries to model poems in Java, but objects didn't really help him
- 2015: Racket
  * a DSL with a type system for poems

---

Bithoven
(Jay McCarthy)

- Uses the enumerate library to generate songs

- Simulator for a Ricoh RP2A03
- NES Chamber Orchestra: an implementation of music theory
  * tones = frequencies
  * notes: 2^{-n}, 0 <= n <= 4
  * metronome: note * bpm
  * scale = listof (tone, octave)
  * scale kind = tone -> scale
  * mode = scale rotation
  * chord (triad) = tones 2 2 0
  * song = listof parts
  * part = listof measures
  * measure = listof pulses
  * pulse = note, atone x3, drum, em?
  * atone = scale-idx, d-octave
  * instrument = frames atone em? -> wave

instrument DSL based on ADSR

Bithoven: based on data/enumerate

---

Rocking with Racket
(Marc Burns)

- music software, allowing collaboration, web-based
- search
- music editing
- payment

Why Racket?
- Considered JS, C++, Python
- Right level of abstraction, clear code

- A number of approaches
- some gnarly macros
- built an ORM, was way too general
- built an ad-hoc object system, which obscured the data
- bunch of problems with web, connecting nginx to the racket web server

"Okay, we have a prototype. Now, maybe we should delete all our code and start over."

- Uses typed classes, which is a new feature of typed racket
- A *little* bit of untyped code imposed an enormous performance penalty at the contract boundary

---

