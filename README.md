# An almost-all version of Problem 21 on Sárközy’s list

**Yuchen Ding and Honghu Liu** · [ResearchGate](https://www.researchgate.net/publication/419268773_An_almost-all_version_of_Problem_21_on_Sarkozy's_list)

Let $s(\mathcal A,m)$ count the ordered pairs $(a,b)\in\mathcal A^2$ with $ab=m$. Let $F(n)$ be the largest $k$ for which some set $\mathcal A$ of positive integers makes
$s(\mathcal A,n+1),\ldots,s(\mathcal A,n+k)$ pairwise distinct.

In [Problem 21 of his 2001 list](https://doi.org/10.1023/A:1015236305093), Sárközy asked for an estimate of $\max_{n\le N}F(n)$. We determine the order of $F(n)$ for almost all $n$.

## Main results

Write $L=\log X$, $T=\log\log X$ and $H=\sqrt{LT}$.

**Theorem 1.1.** For all but $O(X(T/L)^{3/2})$ integers $n\in[X,2X]$, we have

$$
F(n)\asymp H.
$$

**Theorem 1.2.** There is an absolute constant $c>0$ such that, for all but $O(XT^6/L^2)$ integers $n\in[X,2X]$, the following holds simultaneously for every integer $1\le h\le cH$.

$$
F(n)\ge h \quad\Longleftrightarrow\quad (n,n+h]\text{ contains at most two primes}.
$$

For any prime $p$, the only possible values of $s(\mathcal A,p)$ are $0$ and $2$. Three primes therefore force a repetition. Theorem 1.2 shows that, in this range, they are the only obstruction for almost all starting points.
