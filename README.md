# Two constrained partition products agree from eight onward

[Original question / 原题](https://oeis.org/A319055)

For a partition of n into positive integer parts, let P(n) be its maximum product under the condition that the gcd of the parts is 1. Let Q(n) be the maximum product when instead the nonzero multiplicities of the distinct part sizes have gcd 1. Gus Wiseman observed in September 2018 that P and Q appear to agree after n=7. [A319055](https://oeis.org/A319055) · [A319054](https://oeis.org/A319054)

**Theorem.** For n≥7, the common value of P(n) and Q(n) is

    n=3m:     8·3^(m−2)
    n=3m+1:   4·3^(m−1)
    n=3m+2:   2·3^m.

For reference the unrestricted maximum G(n) is found as follows. Merge a part 1 with another part, and replace any s≥5 by 3 and s−3 to increase the product. A part 4 can be split into 2 and 2 without changing it. Three 2s can be replaced by two 3s for a gain of 9/8. Thus G has respectively zero, two, or one parts 2 when n is 0,1,2 modulo 3, with all remaining parts 3.

For n=3m+1 take a single 4 and m−1 threes, and for n=3m+2 take a single 2 and m threes. In the stated range both constructions have coprime parts and a multiplicity 1, and attain G(n).

Now let n=3m≥9. The unconstrained optimizer consists only of threes and violates both conditions. We show that any other partition has product at most (8/9)G(n). If it contains a part s≥5, replacing it by 3 and s−3 multiplies its product by 3(s−3)/s≥6/5>9/8. If there is a 1 and all parts are at most 4, merging it with another part multiplies the product by at least 5/4. Otherwise split each 4 into two 2s. Unless all parts were 3, there are a positive multiple of three parts 2, because n is divisible by 3. Replace three of them by two threes, gaining 9/8. In each case the improved product is at most G(n).

The partition 4+2+3+⋯+3, with m−2 threes, has gcd of parts 1 and multiplicities including 1. Its product is exactly 8·3^(m−2), proving both maxima. The threshold is sharp because P(6)=6 and Q(6)=8, while P(7)=Q(7)=12. This elementary proof supplies the exact formula for Wiseman's observation. AI-assisted note for independent review.
