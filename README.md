# A note on Problem 21 of Sárközy’s list

**Yuchen Ding and Honghu Liu**

[Read the paper (PDF, 22 pages)](Ding-Liu-Sarkozy21.pdf) · [ResearchGate](https://www.researchgate.net/publication/419268773_An_almost-all_version_of_Problem_21_on_Sarkozy's_list)

For a set $\mathcal A$ of positive integers, let $s(\mathcal A,m)$ count the ordered pairs $(a,b)\in\mathcal A^2$ with $ab=m$. Let $F(n)$ be the largest $k$ for which there exists a single set $\mathcal A$ such that $s(\mathcal A,n+1),\ldots,s(\mathcal A,n+k)$ are pairwise distinct.

In [Problem 21 of his 2001 list](https://doi.org/10.1023/A:1015236305093), Sárközy asked for an estimate of $K(N)=\max_{1\le n\le N}F(n)$. The restriction $n\le N$ applies to the starting point. The set $\mathcal A$ may depend on $n$.

## Bounds for the maximum

Write $\log_2 x=\log\log x$ and $\log_3 x=\log\log\log x$.

**Theorem 1.1.** As $N\to\infty$, we have

$$
(1-o(1))\frac{\log N\log_3 N}{(\log_2 N)^2}
\le K(N)\ll
\frac{\sqrt{\log_2 N}}{(\log N)^{1/(2\sqrt{2})}}
\exp\left(\sqrt{(\log 2)\log N}\right).
$$

For every fixed $0<c<1$, at least $N^{1-o(1)}$ integers $n\in[N/2,N]$ satisfy $F(n)\ge c\log N\log_3 N/(\log_2 N)^2$. The order of $K(N)$ remains open.

## Almost all starting points

Put $L=\log X$, $T=\log_2 X$ and $H=\sqrt{LT}$.

**Theorem 1.2.** For all but $O(X(T/L)^{3/2})$ integers $n\in[X,2X]$, we have $F(n)\asymp H$.

**Theorem 1.3.** There is an absolute constant $c>0$ such that, for all but $O(XT^6/L^2)$ integers $n\in[X,2X]$, the following equivalence holds simultaneously for every integer $1\le h\le cH$.

$$
F(n)\ge h \quad\Longleftrightarrow\quad \pi(n+h)-\pi(n)\le 2.
$$

For a prime $p$, the only possible values of $s(\mathcal A,p)$ are $0$ and $2$. Three primes therefore force a repetition. Theorem 1.3 shows that in this range they are the only obstruction for almost all starting points.

## Related problems of Erdős

**Proposition 1.1 · [Problem 452](https://www.erdosproblems.com/452).** For all sufficiently large $x$, the interval $[x,2x]$ contains at least

$$
\left(\frac{1}{2\log 2}-o(1)\right)\frac{\log x\log_3 x}{(\log_2 x)^2}
$$

consecutive integers $m$ with $\omega(m)>\log_2 m$, where $\omega(m)$ counts distinct prime factors.

**Proposition 7.1 · [Problem 945](https://www.erdosproblems.com/945).** When $\mathcal A=\mathbb N$, we have $s(\mathcal A,m)=\tau(m)$. Let $D(x)$ be the greatest length of a run of consecutive positive integers not exceeding $x$ with pairwise distinct divisor counts. We prove that

$$
\left(\frac{2\pi^2}{3}-o(1)\right)\frac{\log x}{(\log_2 x)^3\log_3 x}
\le D(x)\le
\exp\left(\left((2\pi^2+o(1))\frac{\log x}{\log_2 x}\right)^{1/3}\right).
$$

The upper bound for $D(x)$ uses the distinctness of the divisor counts and does not give an upper bound for $K(N)$.
