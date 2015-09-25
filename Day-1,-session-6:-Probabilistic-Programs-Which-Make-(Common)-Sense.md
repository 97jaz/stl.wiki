2015-09-25T14:30:XX-05:00 [America/Chicago]

- Speaker: "I'm in the Computer Assisted Programming Group [at MIT], and what we do is work to take your job away."
- The subway platform: someone starts running down the stairs to the platform, and everyone after them starts to hurry as well. When you get to the platform, there's no train there.
- Inverse planning: what can you learn about the world by observing a reasonable agent making their way toward a goal?
- How to build systems that have common sense? Answer: probability.
- Speaker gives a list of examples; notes that they're all mundane, extremely simple; and then points out how much knowledge they actually require. "If there's a fire on the bridge, Data should run to get there faster."
- How to do this:
  * plausibility of a statement is a real number
  * plausibilities should vary qualitatively with the assessment of plausibility
  * consistency
- What you end up with is probability
  * "Probability is nothing but common sense reduced to calculation" (Laplace)
- Two dimensions
  * representation of a distribution
  * what kind of inference queries?
- Simulating the world by random sampling and checking the results against our observations
- Problem: the probability of our observations matching our guesses is vanishingly small
- Use Bayesian tricks to get around this. We gain efficiency but we end up equating randomness with uncertainty (and something else...?)
- Speaker takes a purely functional approach instead
- Some neat examples follow in a language (or is it a Julia library?) called Sigma
- "Random variables" are actually functions from omega (which is "the universe") to some feature's outcome (I think)
- Uses a constraint solver and "plays a game" with it.
  * Split the space in half and ask the solver (the oracle), repeatedly (kind of like a binary search)
- Sigma actually weakens the problem you give it to make it tractable
- Cons: not so efficient, and language is more restricted
- deep style: mlg.eng.cam.ac.uk/lloyd/blog-2015-09-01-neural-art.html
- giving up explainability to gain predictability
- idea: neural networks as a programming language
  * language with only dot product and non-linearity
  * languages have composition and modularity; neural networks? not so much.
  * so can we combine these? (don't know)
- conclusions:
  * common sense is conditional inference in a variety of ways
  * probabilistic programing is the exact same thing
  * what's the future of PL? more declarative & better representations
- Very interesting and quite over my head
