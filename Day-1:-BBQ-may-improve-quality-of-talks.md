2015-09-25T22:48:XX-05:00 [America/Chicago]

I arrive at the conference venue (the Peabody Opera House) almost exactly at 9 am, ram a breakfast burrito down my gullet, rinse my tonsils with coffee, and steal into the morning keynote a mere five minutes late. It turns out to be one of the better sessions of the day.

Thesis: keynote speeches are rarely any good. They too often feature either (a) a talented orator discoursing on a hopelessly vague or banal topic or else (b) an industry / academic luminary whose lambent name is meant to compensate for a wearisome prolixity or the lack of an interesting argument. Happily, this morning's speaker, Peter Alvero, is neither. He speaks (well) about his research on language-based approaches to distributed systems programming.

He starts on familiar ground: traditional distributed programming is too hard. (Fact: you can substitute some other word for "distributed" in the previous sentence and derive the starting point of someone else's conference speech. We tolerate this because it's true for nearly any meaningful substitution. Programming anything is too hard, assuming you care about correctness. Nevertheless, distributed programming is *even harder*. It has all sorts of novel ways to fail.)

Alvero doesn't remain on familiar ground for long, because the next thing you know he saying something like, "So wouldn't it be great if we could program our distributed systems in SQL?" The audience displays remarkable grace at this point by not exploding. Well, we'd all read the abstract, so we knew this was coming, and, anyhow, he doesn't *really* want to program distributed systems in SQL. He wants to use a language that shares an important property with SQL (and with query languages, in general): that the meaning of a query *is* its outcome. He wants what all people who say "such-and-such programming is too hard" want: to make it easier to reason about our programs. Usually, "making it easier to reason about our programs" is code for "using this nifty new type system." In Alvero's case, however, it means "using a logic language capable of recursion and augmented with a notion of time." (Okay, recursion and time don't make reasoning easier; they just make it possible to write the kinds of programs he's interested in.)

Alvero gives a series of examples in a language called Dedalus, which is exactly that; it's datalog extended with an explicit notion of time. Let's say you want a counter with mutable state. In Dedalus you'd say something like the following (only with a much terser syntax):
- let's say the counter for "hostname" is 0
- if, at time T, the counter for H is X, and we have a request to increment the counter for H, then at time T+1, the counter for H is X+1
- if, at time T, the counter for H is X, and we *don't* have a request to increment the counter for H, then at time T+1, the counter for H is X

That last rule would be bizarre in the context of an imperative language, but in a temporal logic language it's necessary. That a fact holds at time T says nothing about whether it holds at T+1, unless the rules tell you so.

The great thing about using a logic language is that, after you write your program as a collection of rules and facts, you can automatically generate all possible outcomes, which is especially nice when you have the kinds of failure modes that come with distributed programming. The bad thing about using a logic language augmented with time is that you immediately have an infinite number of outcomes for any program you're likely to write, and, worse, each outcome itself can be infinitely large. We'd like to be able to enumerate only those outcomes that differ in *interesting* ways ("unique ultimate outcomes"), but we need to give up negation in our language to make that possible. This seems to be the direction Alvero's group has taken with their language Bloom, which has a number of concrete implementations as EDSLs. One of them, Bud, is embedded in Ruby, so it should be natural for MYHers to try out.

- [Peter Alvero's home page](http://www.cs.berkeley.edu/~palvaro/)
- [Dedalus: Datalog in Time and Space](http://www.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-173.html)
- [The Bloom Language](http://www.bloom-lang.net/)

---

I remain in the main theater for a talk on chemical computing. Carin Meier, unlike Peter Alvero, is not talking about her own research. She discovered this model of computing (which seems to date back to the mid '80s) after experiencing a moment of epiphany that somehow evokes both Archimedes and Keanu Reeves at the same time. She was outside, mowing her lawn, and she hit her head. The world resolved into little colored dots whirling all around her, and she said, "Whoa! The grass is computing. The trees are computing. Which they are." But instead of joining the Church of Wolfram ("It's cellular automata all the way down!™"), she found this research on chemical computing.

The idea is to model computation as molecules floating around and occasionally colliding, in which case they may (or may not) react. Let's say you want to compute the maximum of a set of numbers. Make them all molecules and throw them into a soup along with some copies of a function F. If a number n collides with a copy of F, you get the combination `(F, n)`. If that combination collides with another number m, then, if n > m, the whole thing "hatches" into two separate molecules: F and n. Other collisions don't cause reactions. Then you just keep running this until you reach a stable state. At that point, there should only be one free number variable left, and it should be the maximum.

Yes, we can compute the maximum of a set of numbers a whole lot faster than that. The attractive property of this model of computation is that it doesn't force any artificial sequential computation on us. (Computing the maximum of a set of numbers doesn't require us to look at the numbers in any particular order, so why should our algorithm depend on one?) Meier also presents a few other, slightly more involved, examples and suggests that chemical computing could be an elegant way to represent concurrent systems, especially ones that need to be fault-tolerant. It's intriguing if not quite convincing.

Interesting fact: Meier's *nom de guerre* is "gigasquid," from which we can conclude that she is worth either one billion or 1,073,741,824 David Larabees (depending on whether we're using decimal or binary magnitudes). Her blog is called "Squid's Blog," from which we can conclude that she and David are required to duel.

- [Meier's slides](https://github.com/gigasquid/StrangeLoop2015)
- [Principles of Chemical Programming](http://pop-art.inrialpes.fr/~fradet/PDFs/RULE04.pdf)

---

Again, I stay in the main theater, this time for Phil Wadler's talk, "Propositions As Types." I probably shouldn't have gone to this one. It's excellent, but it's also intended as a kind of introduction to the mathematically elegant side of programming languages, the kind of thing that I've been stumbling my way through for years. As a result, this talk doesn't contain much that I didn't already know.

Wadler's talk serves two purposes: it's a historical introduction to the Curry-Howard isomorphism and an exhortation (to the audience) to use programming languages that are (as he puts it) *discovered*, rather than *invented*. He introduces this distinction near the start of his talk when he describes the three (not-so) competing definitions of effective computability offered in the '30s by Church, Gödel, and Turing. (At this point, I write in my notes: "HE'S COPYING MY TALK!") To recapitulate: Church defines computability in terms of lambda-definability. Gödel calls this "thoroughly unsatisfactory." He defines computability in terms of general recursive functions. Church proves the two formulations equivalent. Gödel starts to dislike his own formulation (because he apparently *really* dislikes Church's). Turing defines computability in terms of machines with a certain structure. Gödel likes this a lot. Turing also proves that his formulation is equivalent to Church's (and, thus, also to Gödel's). Gödel finally accepts Church's (and his own) formulation.

Three logicians / mathematicians all came up with different definitions of computability, and all turned out to be equivalent. Wadler takes this as a kind of evidence for the claim that mathematics is discovered, not invented. And the definition of computability is hardly the only occurrence of this sort of coincidence. Church's untyped lambda calculus is another form of Gentzen's natural deduction; Girard and Reynolds both discovered System F; Hindley and Milner both discovered the same type system (which now bears their names); modal logic finds expression in types as a theory of monads. These are all instances of the Curry-Howard isomorphism:
- logical propositions correspond to types
- proofs correspond to programs
- simplification of proofs corresponds to the evaluation of a program

As Wadler puts it: "Curry-Howard is a double-barreled name that predicts there will be other double-barreled names. Every good idea will be discovered twice: once by a logician and again by a computer scientist." Most of us, Wadler notes, use programming languages that were invented, not discovered -- *and it shows*. He shows an image from the movie "Independence Day," when Jeff Goldblum defeats the alien threat by uploading a virus to their network. Zooming in on the image, he decides that the virus is written in C (or rather a variant of C that only uses open parentheses). Of course, this would never run on an alien computer system, but if Goldblum had written his virus in the lambda calculus...

- [Propositions as Types](http://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf) (paper)

---

Boxed lunches are passed around the lobby, but I'm not staying in the Opera House for lunch. I haven't seen anything of St. Louis yet, and I finally have an hour (and ten minutes!) to explore. Naturally I head directly for the Gateway Arch, since it's visible from the venue.

Across the street from the Opera House, people have been setting up booths and grandstands all morning. There are a bunch of trucks with low trailers, and they're all advertising barbecue. Unfortunately, this barbecue festival [!!] doesn't appear to be open yet, so I keep walking toward the Arch. And, well, it's the Arch. You've probably seen it, in photographs if not in person. It's tall, it's graceful, it's the largest stainless steel structure in the world (according to a helpful sign). It also stands in the middle of what appears at first to be a medium-scale strip-mining operation. The terrain is fenced in, torn up, and covered in construction equipment and field offices. A sign announces the "FUTURE of the GATEWAY," which, at the moment comes across as a bit dystopian, but I assume that once they finish terraforming this lunar landscape it'll make a hell of a park.

You might also know that the Arch is on the bank of the Mississippi. (I'll admit it here. I had this vague idea that the Arch actually spans the Mississippi. It does not, but it would be pretty neat if it did, right?) I'd never seen the Mississippi before, and my mental image of it comes straight out of Twain: steamboats, Huck and Jim, all that. In other words, my mental image is nearly two centuries out of date and completely fictional. It's a river, spanned by rusty bridges, with an odd little casino sitting on the far bank. I take a photo and head back toward the Opera House.

On the way, I stop at a taco truck. I order a steak burrito. I'm informed that they're out of steak and they're also out of burritos. I get a chicken tostada instead.

---

I arrive at the next session predictably late. It's a talk (and a live-coding demo) of a new JS framework called Aurelia. I've heard it mentioned before. It's designed with ES6 features in mind, and I'm curious how it compares to Angular and Ember. What I get out of it is that it essentially is Angular, just cleaned up (for example, data binding is one-way by default but can be made two-way) and using ES6. And that's when I leave. (Yes, I arrived late and left early. I am a terrible person.)

I catch the tail-end of the Typed Clojure talk. Since Typed Clojure is based directly on Typed Racket, I don't expect to learn anything new, and I do not, though that's probably because I arrive during the Q+A period.

- [Aurelia](http://aurelia.io/)

---

The next talk is on ideology (specifically, the kind of ideologies that affect programmers), and I'm beginning to distinguish between different kinds of talks at Strange Loop. There are talks by experts on their own research or software (e.g., Alvero and Wadler) and talks by non-experts (e.g., Meier and the author of this talk, Gary Bernhardt) on topics that interest them. I put myself squarely in the camp of the interested non-experts. I'm a dilettante. But when I'm at a conference, I want to hear from the experts, mainly because I want to hear from people who know more than I do. And that's the problem with this talk.

Bernhardt gives a few examples of statements that, he claims, have an ideological basis, but he spends most of his time on one particular ideological conflict: the one between types and tests as means of ensuring software correctness. And here he says exactly what you'd expect, so long as you understand the difference between universal and existence proofs and the expressive limits of various type systems.

---

And then there are the expert talks that are largely over my head like Zenna Tavares's session on probabilistic programming. Here's what I can say: Tavares and his colleagues at MIT are working on an approach to probabilistic programming that differs from existing languages in that space. But since I don't know much about probability and statistics, and I don't know what the existing languages are doing, I'm unable to offer any cogent thoughts here. I can say I was impressed by the examples, and I'd like to know more.

- [Sigma.jl](http://sigmajl.readthedocs.org/en/latest/)

---

I also don't have much to say about the next session I attend, which is on a caching framework called Pelikan that the speaker, Yao Yue, wrote for Twitter. This one isn't over my head, and it's a fine talk, but it doesn't inspire many words. The skinny: Twitter uses a bunch of different caches, and it would be very nice if they had a uniform configuration language, predictable (and zero-overhead) logging, and a few other features. So, Yue wrote a framework and then actually ported several existing cache servers, including twemcache (Twitter's form of memcached) to this new framework.

---

I skip the evening keynote. I probably shouldn't, but I'm too tired at this point, and I *really* crave BBQ.

Now, you might think I'd just go *across the street* to where a bonafide *BBQ festival* is in progress, but I've done *research*, and I know that there's a place a mere forty-minute walk from my hotel that has long lines every day -- and in a city that's been hemorrhaging humans since the 1950s, this is fairly astounding. The restaurant is called Pappy's Smokehouse, and the lines live up to the hype.

*Ooh, is that a burn? Is Jon saying that the food doesn't live up to the hype?* Nah, not really. The food's good; it really is. But I have this gastric memory (wow, that sounds disgusting) of my time in Atlanta and the sublime perfection of Fat Matt's ribs. In all likelihood, they weren't that good. Nostalgia's a bastard. Anyhow, I don't get a change to sample Pappy's ribs. By the time I get to the front of the line, they're out of:
- ribs
- brisket
- burnt ends
- spicy sausage
- turkey [?!]

I order a pulled pork sandwich with baked beans and applesauce, and it's good. Worth the line? ...

---

Strange loop has this thing called an "unsession." It's a talk that doesn't make the main schedule, but the conference organizers find a place and a time for it regardless. The time is nighttime, and I'm not sure if I can endure more talks. But here's the thing: some of the unsessions sound *really* interesting, so instead of walking back to my hotel, I walk to the hotel where the unsessions are held.

I arrive (again) predictably late for a talk on the history of the concept of "type" in mathematical logic and computer science. The room is overfull. No joke, there are people sitting on the floor. There are people kneeling in front of people who are standing, so as not to block the latter's view. The talk is excellent. I have no idea why it wasn't a normal session. The speaker, Tomas Petricek, gives a history of types from Bertrand Russell to Alonzo Church to the present day (including the notion of dynamic types), invoking iconoclastic figures from the philosophy of science (viz., Feyerabend and Lakatos) to argue that we shouldn't try to enforce some normative definition of the term but let different conceptions of types butt up against one another. This is the only talk of the weekend that prompts me to approach the speaker afterwards and thank him. (I lie. I thanked Philip Wadler at RacketCon, but that's later.)

- [Against the definition of type](http://tomasp.net/blog/2015/against-types/)
- [What can programming language research learn from the philosophy of science?](http://tomasp.net/blog/2014/philosophy-pl/)

Immediately after this talk, there's another in the same crowded room. It's on the CAP theorem, and it's also superb. This speaker distinguishes the CAP "theorem" of Brewer (which is not a theorem in any rigorous sense) from the actual theorem of Gilbert and Lynch and exposes a number of bizarre assumptions required by the latter's formalization. He points out that if we don't accept these assumptions, the proof doesn't work, and he recommends alternative (and more true-to-life) ways to think about consistency, availability, and partition tolerance.

[A Critique of the CAP Theorem](http://arxiv.org/abs/1509.05393)

Earlier in this journal, I suggested that Pappy's BBQ may not have been the transcendent gustatory experience I was hoping for, but after these talks, I need to consider seriously whether they were actually as good as I think, or if they were improved by having recently eaten some damned fine BBQ.