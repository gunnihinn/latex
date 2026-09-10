# Algrebraic hyperbolicity

Let's play a little with Mickail's old approach to algebraic hyperbolicity.
He was working on proving that if \( X \) is a projective surface with \( K_X = 0 \) then \( X \) is not algebraically hyperbolic.
We actually know this is true:
Such an \( X \) is either an abelian variety or a K3 surface; the abelian variety is not algebraically hyperbolic since it is a torus that maps nontrivially to itself via the identity map, and the K3 surface contains a rational curve.
But let's try to do it his way anyway.

We want to produce a sequence of curves \( C_n \) on \( X \) such that
\[
2 g(C_n) - 2 < \frac1n \int_{C_n} \omega
\]
where \( p_a(C) \) is the arithmetic genus and \( \omega \) is some Hodge metric on \( X \).

