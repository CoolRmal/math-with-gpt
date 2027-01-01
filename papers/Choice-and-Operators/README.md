# Choice and bounded linear operators

Research drafts developed with ChatGPT, December 2026 – January 2027. The arguments have not been peer reviewed. All implications use ZF as the base theory. The consistency arguments are proposed constructions, not claims of priority.

## Two equivalences

### 1. No Vitali selector and automatic continuity

$$
\mathsf{ZF}+\mathsf{NV}\vdash \mathsf{HT}\iff\mathsf{HAT}.
$$

**NV** says that no subset of the reals meets each rational translation class in exactly one point. **HT** says every everywhere-defined symmetric linear operator on every Hilbert space is bounded. **HAT** says every everywhere-defined linear map between any two Hilbert spaces is bounded.

**Known result.** [Larson and Zapletal, Lemma 0.1 (ZF version)](https://paulblarson.github.io/automorphisms_revised_ZF.pdf) give the sequential obstruction via an E₀-selector.

**Argument in this note.** We give a direct factorial-digit variant for rational translations. The Hilbert-space step extracts a sequence witnessing unboundedness from global HT using partial choice and top eigenspaces. Neither countable choice nor dependent choice is assumed.

[Proof (PDF)](NV-HT.pdf) · [TeX](NV-HT.tex)

### 2. The Baire property and uniform boundedness

$$
\mathsf{ZF}+\mathsf{BP}\vdash \mathsf{UBP}\iff\mathsf{CC}.
$$

**BP** says every subset of Cantor space has the Baire property. **UBP** is the uniform boundedness principle for arbitrary families of bounded linear maps from a Banach space into a normed space. **CC** is countable choice for arbitrary nonempty sets.

**Known results.** [Fellhauer, §3.3](https://doi.org/10.4115/jla.2017.9.1) derives weak choice principles from UBP. The interval partition lemma is due to Jalali-Naini and [Talagrand](https://doi.org/10.4064/sm-67-1-13-43).

**Argument in this note.** We define an ideal of positions where earlier enumerations determine a rule for the next enumeration. Counting branching levels then forces exponential growth, contradicting the polynomial bound from either restricted operator test. This also explains why the [earlier separation in bare ZF](../Countable-Choice-UBP.pdf) cannot hold under determinacy.

[Proof (PDF)](BP-UBP.pdf) · [TeX](BP-UBP.tex)

## Related results

| Note | Main question |
| --- | --- |
| [Hellinger–Toeplitz without uniform boundedness](HT-UBP.pdf) · [TeX](HT-UBP.tex) | Why does HT capture the sequence version of UBP between Hilbert spaces, yet allow failure for arbitrary families? See §7 for the equivalence in ZF. |
| [HT and the cofinality of Θ](HT-Theta.pdf) · [TeX](HT-Theta.tex) | Under AD, what does HT on the single space indexed by all sets of reals say about the cofinality of Θ? |
| [The independence of Hellinger–Toeplitz under determinacy](AD-HT.pdf) · [TeX](AD-HT.tex) | Can two models of AD + $\mathsf{DC}_{\mathbb R}$ have the same sets of reals and disagree on HT? A positive diagonal operator witnesses failure on a space whose standard basis is also a Hamel basis. |
| [Determinacy and countable multiple choice](AD-CMC-HT.pdf) · [TeX](AD-CMC-HT.tex) | Can countable multiple choice hold while HT fails, even under AD? |
| [Determinacy and HT without uniform boundedness](AD-HT-UBP.pdf) · [TeX](AD-HT-UBP.tex) | Can all Hilbert-to-Hilbert linear maps be bounded while an everywhere-defined map into a Banach space is unbounded? |

The last three notes assume the consistency of ZF + AD. Countable multiple choice fails in the diagonal example in `AD-HT`. The construction in `AD-CMC-HT` retains it by using projections on pairs. None of these constructions separates dependent choice from countable choice.

## Stable finiteness without tracial states

[Two proofs and the Hilbert space corollary (PDF)](BFK-Cohen-finite.pdf) · [TeX](BFK-Cohen-finite.tex)

The note addresses [Blackadar, Farah and Karagila, Questions 11.0.1 and 11.0.2](https://arxiv.org/pdf/2304.09602#page=49). Relative to ZF, there is an infinite Cohen-finite set X on whose power set every finitely additive probability is concentrated on a finite set.

- Sections 1–2 give a direct symmetric extension with X a set of Cohen reals.
- Section 3 uses the permutation model of [Brunner, Howard and Rubin (1997), Lemmas 1 and 3 and Theorem 4](https://doi.org/10.4064/fm-154-2-97-121). A two-colouring argument gives a finite-level Jech–Sochor transfer to ZF. In this construction even the power set of X is Dedekind-finite.
- Section 4 proves the operator-algebra consequence of BFK Proposition 8.4.4 for either witness. The following algebra is stably finite and has no tracial states, while its vector states separate points.

$$
\mathcal B(\ell^2(X)).
$$
