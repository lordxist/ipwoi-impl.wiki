Not directly related to the internal parametricity implementation attempt — but some of the "Internal parametricity, without an interval" authors work on H.O.T.T. and the paper's system is a "baby version" of H.O.T.T.
So I'm putting this note here until I find a better place for it and/or complete it.


References:
* HoTT book (https://homotopytypetheory.org/book/), 6.2
* H.O.T.T.: https://www.cmu.edu/dietrich/philosophy/hott/slides/shulman-2022-05-05.pdf
  * also: https://www.cmu.edu/dietrich/philosophy/hott/slides/shulman-2022-04-28.pdf

As usual, we write telescopes and substitutions as simple lists, i.e. omitting nesting the initial $\epsilon$ and $()$, writing e.g. $(x : A, y : B)$, $(\alpha, \beta)$ instead of $((\epsilon, x : A), y : B)$, $(((), \alpha), \beta)$.

## "Naïve" definition of $S^1$

Constructors and eliminator for $S^1$:

$\mathsf{base} : S^1$

$\mathsf{loop} : \mathsf{Id}_{S^1}(\mathsf{base}, \mathsf{base})$

$\mathsf{elim}_{S^1} : $

$\prod_{(P : S^1 \to \mathcal{U})} \prod_{(b : P\ \mathsf{base})} \prod_{(\ell : \mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). P x} (b, b))}$

$\prod_{(x : S^1)} P x$

Computation rules (induction principle):

$\mathsf{elim}_{S^1} P\ b\ \ell\ \mathsf{base} \equiv b$

$\mathsf{elim}^\mathsf{comp}_{S^1} : \prod_{(P : S^1 \to \mathcal{U})} \prod_{(b : P\ \mathsf{base})} \prod_{(\ell : \mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). P x} (b, b))} \prod_{(x : S^1)} \mathsf{Id}_{\mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). P x} (b, b)}(\mathsf{ap}_{(x : S^1). \mathsf{elim}_{S^1} P b \ell x}((\mathsf{loop})), \ell)$

Lemma 6.2.5 from the HoTT book restated:

_For any $A : \mathcal{U}$ and $a : A$, $p : \mathsf{Id}_A(a, a)$: There is a function $f : S^1 \to A$ with $f\ \mathsf{base} \equiv a$ and $\mathsf{Id}_{\mathsf{Id}_A(a, a)}(\mathsf{ap}_{(x : S^1). f x}((\mathsf{loop})), p)$._

Before redeveloping the proof, we need to check the type of the first argument of $\mathsf{Id}_{\mathsf{Id}_A(a, a)}(...)$: It is $\mathsf{ap}_{(x : A). f x}((\mathsf{loop})) : \mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). A}(f\ \mathsf{base}, f\ \mathsf{base})$. Assuming that we can prove $f\ \mathsf{base} \equiv a$ and since $x$ does not appear in $A$, we have: $\mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). A}(f\ \mathsf{base}, f\ \mathsf{base}) \equiv \mathsf{Id}_A(a, a)$, as needed.

Now we redevelop the proof.

_Proof._ Set $f :\equiv \mathsf{elim}_{S^1} (\lambda y. A)\ a\ p$. From this we immediately get the desired result by the computation rules. We only need to demonstrate that this typechecks, which is all straightforward; we only note that in particular $\mathsf{Id}^{(\mathsf{loop})}_{(x : S^1). (\lambda y. A) x} (a, a) \equiv \mathsf{Id}_A(a, a)$, by the fact that $(\lambda y. A)\ x \equiv A$, and $x$ does not appear in $A$. $\square$

Note that this is a direct specialization of the induction principle, without any additional computation needed, other than in the HoTT book. Of course, the reason for this is the machinery present in the HOTT $\mathsf{Id}$ type setup, which directly accounts for dependent paths.

## Definitional computation rules

Following the HoTT book, the computation rule for the induction principle $\mathsf{loop}$ is not definitional, but internal to the system as an instance of $\mathsf{Id}$. But in HOTT, $\mathsf{ap}$ is a primitive, so it is necessary to give it definitional computation rules on all terms that we add, i.e. in our case the terms $\mathsf{elim}_{S^1}$, $\mathsf{base}$, and $\mathsf{loop}$. We try to do this in a way that fits the approach of HOTT for other type formers and the identities derived in the HoTT book. Once we have these "HOTT system"-computation rules specified, we can then look at what this means for our "$S^1$-specific" (induction principle) computation rules.

$\mathsf{ap}_{(x : S^1). \mathsf{elim}_{S^1} P b \ell x}((\mathsf{loop})) \equiv \ell$

`$\mathsf{ap}_{(x : S^1). \mathsf{elim}_{S^1} P b \ell x}((\mathsf{loop})) \equiv \ell$`

`$\mathsf{Id}^\rho_{\Delta. S^1}(s, t) \equiv ...$`
