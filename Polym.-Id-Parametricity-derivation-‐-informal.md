Informal notes on how to conceptually arrive at the proof term for parametricity of the polymorphic identity function.

```

(A -> B)^P = { f: A -> B | forall (a:A): A^P(a) => B^P(f(a)) }

(A x B)^P = { (a,b): A x B | A^P(a) /\ B^P(b) }

((x:A) x B_x) = { (a,b), a:A, b:B_a | A^P(a) /\ (B_a)^P(b) }

(El l)^P = { a: El l | l^P(a) }

U^P = { l: U | ex. f: El l -> U }

Span T = (ex. (x:T): T^P(x))

DSpan ((u:A).B) (a_2: Span A) =
  (a_2: Span A) /\ (ex. (x:B_(π1(a_2))): (B^P)[u |-> π1(a_2), u^P |-> π2(a_2)](x))

Let T1 := DSpan ((x:((y:U) x El y)).El π1(x)) (a_2: Span ((y:U) x El y)) =
  (a_2: Span ((y:U) x El y)) /\
  (ex. (z: El π1(π1(a_2))): (π1(x)^P)[x |-> π1(a_2), x^P |-> π2(a_2)](z) ) = <-- here we need a definition for π1(x)^P
  (a_2: Span ((y:U) x El y)) /\
  (ex. (z: El π1(π1(a_2))): (π1(x^P))[x |-> π1(a_2), x^P |-> π2(a_2)](z) ) =
  (a_2: Span ((y:U) x El y)) /\
  (ex. (z: El π1(π1(a_2))): (π1(π2(a_2)))(z) )

We need a term t: T1 with:

π1(π2(t)) = f(π1(π1(t))) (= f(π1(a_2)))   (1)

Let π2(π1(a_2)) = a: A, π1(π1(a_2)) = c A, π1(π2(a_2)) = P. Then:

(ex. (z: El π1(π1(a_2))): (π1(π2(a_2)))(z) ) =
(ex. (z: A): (π1(π2(a_2)))(z) ) =
(ex. (z: A): P(z))

By property (1) we have:

P(f(π1(a_2))) = P(f((c A, a)))

This is the desired statement.

Property (1) is encoded as follows:

t = apd (x. f $ x) a_2

Reason: kd a_2 t = (f $ x)[x |-> π1(a_2)] = f(π1(a_2))

What is left is to encode properties in a_2. We first compute its type:

Span ((y:U) x El y) =
  (ex. (z:T): ((y:U) x El y)^P(z)) =
  (ex. ((a, b): U x El a): U^P(a) /\ (El a)^P(b)) =
  (ex. ((a, b): U x El a): (ex. f: El a -> U) /\ a^P(b))

It is: a_2 = (?1, ?2) and k (?1, ?2) = (k ?1, kd ?1 ?2)

It needs to be: El (k ?1) = A

This holds for: ?1 = unspan A ?T x.?t

---

Term so far: t = apd (x. f $ x) (unspan A ?T x.?t, ?2)

---

Further, it needs to be: kd ?1 ?2 = kd (unspan A ?T x.?t) ?2 = a

It is: kd (unspan A ?T x.?t) ?2 = ?t[x |-> ?2]

Thus we need: ?t[x |-> ?2] = a, and it must be:

x: ?T |- ?t: A

Since

(ex. ((a, b): U x El a): (ex. f: El a -> U) /\ a^P(b)) =
(ex. (l: U, f: El l -> U): (ex. (a: El a): a^P(b)))

we have: ?2 = (a, p)

It follows that: ?t[x |-> (a, p)] = a, so ?t = π1(x) and ?T = ((x:A) x P(x))

---

Term: t = apd (x. f $ x) (unspan A ((x:A) x P(x)) x.π1(x), (a, p))

---

```