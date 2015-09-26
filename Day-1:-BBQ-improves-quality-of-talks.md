2015-09-25T22:48:XX-05:00 [America/Chicago]

I arrived at the conference venue (the Peabody Opera House) almost exactly at 9 am, rammed a breakfast burrito down my gullet, rinsed my tonsils with coffee, and stole into the morning keynote a mere five minutes late. It turned out to be one of the better sessions of the day.

Thesis: keynote speeches are rarely any good. They too often feature either (a) a talented orator discoursing on a hopelessly vague or banal topic or else (b) an industry / academic luminary whose lambent name is meant to compensate for a wearisome prolixity or the lack of an interesting argument. Happily, this morning's speaker, Peter Alvero, was neither. He spoke (well) about his research on language-based approaches to distributed systems programming.

He starts on familiar ground: traditional distributed programming is too hard. (Fact: you can substitute some other word for "distributed" in the previous sentence and derive the starting point of someone else's conference speech. We tolerate this because it's true for nearly any meaningful substitution. Programming anything is too hard, assuming you care about correctness. Nevertheless, distributed programming is *even harder*. It has all sorts of novel ways to fail.)

Alvero doesn't remain on familiar ground for long, because the next thing you know he saying something like, "So wouldn't it be great if we could program our distributed systems in SQL?" The audience displays remarkable grace at this point by not exploding. Well, we'd all read the abstract, so we knew this was coming, and, anyhow, he doesn't *really* want to program distributed systems in SQL. He wants to use a language that shares an important property with SQL (and with query languages, in general): that the meaning of a query *is* its outcome. He wants what all people who say "such-and-such programming is too hard" want: to make it easier to reason about our programs. Usually, "making it easier to reason about our programs" is code for "using this nifty new type system." In Alvero's case, however, it means "using a logic language capable of recursion and augmented with a notion of time." (Okay, recursion and time don't make reasoning easier; they just make it possible to write the kinds of programs he's interested in.)

Alvero gives a series of examples in a language called Dedalus, which is exactly that; it's datalog extended with an explicit notion of time. Let's say you want a counter with mutable state. In Dedalus you'd say something like the following (only with a much terser syntax):
- let's say the counter for "hostname" is 0
- if, at time T, the counter for H is X, and we have a request to increment the counter for H, then at time T+1, the counter for H is X+1
- if, at time T, the counter for H is X, and we *don't* have a request to increment the counter for H, then at time T+1, the counter for H is X

That last rule would be bizarre in the context of an imperative language, but in a temporal logic language it's necessary. That a fact holds at time T says nothing about whether it holds at T+1, unless the rules tell you so.

The great thing about using a logic language is that, after you write your program as a collection of rules and facts, you can automatically generate all possible outcomes, which is especially nice when you have the kinds of failure modes that come with distributed programming. The bad thing about using a logic language augmented with time is that you immediately have an infinite number of outcomes for any program you're likely to write, and, worse, each outcome itself can be infinitely large. We'd like to be able to enumerate only those outcomes that differ in *interesting* ways ("unique ultimate outcomes"), but we need to give up negation in our language to make that possible. This seems to be the direction Alvero's group has taken with their language Bloom, which has a number of concrete implementations as EDSLs. One of them, Bud, is embedded in Ruby, so it should be natural for MYHers to try out.

[Peter Alvero's home page](http://www.cs.berkeley.edu/~palvaro/)
[Dedalus: Datalog in Time and Space](http://www.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-173.html)
[The Bloom Language](http://www.bloom-lang.net/)

---

I stayed in the main theater for a talk on chemical computing. Carin Meier, unlike Peter Alvero, is not talking about her own research. She discovered this model of computing (which seems to date back to the mid '80s) after experiencing a moment of epiphany that somehow evokes both Archimedes and Keanu Reeves at the same time. She was outside, mowing her lawn, and she hit her head. The world resolved into little colored dots whirling all around her, and she said, "Whoa! The grass is computing. The trees are computing. Which they are." But instead of joining the Church of Wolfram ("It's cellular automata all the way down!™"), she found this research on chemical computing.

The idea is to model computation as molecules floating around and occasionally colliding, in which case they may (or may not) react. Let's say you want to compute the maximum of a set of numbers. Make them all molecules and throw them into a soup along with some copies of a function F. If a number n collides with a copy of F, you get the combination `(F, n)`. If that combination collides with another number m, then, if n > m, the whole thing "hatches" into two separate molecules: F and n. Other collisions don't cause reactions. Then you just keep running this until you reach a stable state. At that point, there should only be one free number variable left, and it should be the maximum.

Yes, we can compute the maximum of a set of numbers a whole lot faster than that. The attractive property of this model of computation is that it doesn't force any artificial sequential computation on us. (Computing the maximum of a set of numbers doesn't require us to look at the numbers in any particular order, so why should our algorithm depend on one?) Meier also presents a few other, slightly more involved, examples and suggests that chemical computing could be an elegant way to represent concurrent systems, especially ones that need to be fault-tolerant. It's intriguing if not quite convincing.

Interesting fact: Meier's *nom de guerre* is "gigasquid," from which we can conclude that she is worth either one billion or 1,073,741,824 David Larabees (depending on whether we're using decimal or binary magnitudes). Her blog is called "Squid's Blog," from which we can conclude that she and David are required to duel.

[Meier's slides](https://github.com/gigasquid/StrangeLoop2015)
[Principles of Chemical Programming](http://pop-art.inrialpes.fr/~fradet/PDFs/RULE04.pdf)
---

Again, I stayed in the main theater, this time for Phil Wadler's talk, "Propositions As Types." I probably shouldn't have gone to this one. Don't get me wrong -- it was excellent, but it was also intended as a kind of introduction to the mathematically elegant side of programming languages, the kind of thing that I've been stumbling my way through for years. As a result, this talk didn't contain much that I didn't already know.

Wadler's talk serves two purposes: it's a historical introduction to the Curry-Howard isomorphism and and exhortation to use programming languages 