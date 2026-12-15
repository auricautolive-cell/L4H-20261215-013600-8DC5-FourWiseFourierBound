# A Fourier bound for the minimum degree of a four-wise union family

## Original statement

For a four-wise union downset of size $m$ on $n\ge1$ points, the minimum degree is at most $m(1-\sqrt{m/2^{n-1}})/2$.

## Source or original work

Peter Frankl and Jian Wang establish this result or give its application in the fixed edition.

## Definitions and assumptions

The ground set is the labeled finite set of the indicated size. A family consists of distinct subsets. Degrees count family members containing the point. Choices of members allow repetition.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The Minimum Degree of Four-wise Union Families

https://arxiv.org/pdf/2612.09658v1

File SHA-256: 8ea0b08f718add929d01346db26b05f2f97e18e9dbec32cada4c351dac46649c

Section 3, Lemma 3.1, pages 4 and 5

Lemma 3.1 . Let $\mathcal{F}\subseteq 2^{[n]}$ be a $4$ -wise union complex. Then $\delta(\mathcal{F})\leq\frac{|\mathcal{F}|}{2}\left(1-\sqrt{\frac{|\mathcal{F}|}{2^{n-1}}}\right).$
