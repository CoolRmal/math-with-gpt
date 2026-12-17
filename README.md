# Math with GPT

I’m [Yongxi (Aaron) Lin](https://coolrmal.github.io/). This is a collection of mathematical results and proofs I’ve explored by prompting GPT. I choose the questions, ask follow-ups, and use GPT to develop arguments and draft the notes.

## Papers

### [Exotic Smooth Structures on the Real Line Without Countable Choice](papers/Exotic-Lines.pdf)

*Set theory and differential geometry · 4 pages · Draft*

Can the usual real line carry two smooth structures that are not diffeomorphic? In ZFC, signed arc length gives a global coordinate and rules this out. What happens without countable choice?

The note encodes binary sequences in local charts. A continuous Riemannian metric would recover each sequence up to finitely many errors, enough to produce a choice function. In a symmetric model of ZF, this construction yields a family of smooth lines indexed by subsets of the natural numbers. Two lines in the family are diffeomorphic exactly when their index sets differ at finitely many places.

### [A Hilbert Space That Cannot Embed into Any ℓ²(I)](papers/Hilbert-Embedding-ZF.pdf)

*Set theory and functional analysis · 3 pages · Draft*

If a Hilbert space has no orthonormal basis, can it at least sit inside one that does? Blackadar, Farah and Karagila ask this in [§6.4.1](https://arxiv.org/abs/2304.09602).

In ZF with dependent choice, if every set of reals has the Baire property, there is a Hilbert space that admits no continuous injection into any c₀(I), hence none into any ℓ²(I). The proof uses a discontinuous character of a dense subgroup of the real line and a Baire category argument.

## Feedback

These notes may contain errors or rediscover known results. If you spot a gap or know a relevant reference, please [open an issue](https://github.com/CoolRmal/math-with-gpt/issues/new) with the paper title and the relevant page or theorem.
