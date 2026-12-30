---
title: Summing Squares
layout: post
comments: true
category: math
tags: recreational math
typora-root-url: ../

---

While puzzling over how to sum alternating squares from a problem out of [Monoid Nr. 168][1], I wondered if there was nice picture proof of the closed formula for the first $n$ squares.


$$
\begin{align}
S(n) &= 1^2 + 2^2 + 3^2 + \cdots + (n-1)^2 + n^2 \\
     &= \frac{n(n+1)(2n + 1)}{6} \\
\end{align}
$$


There is a visual way of counting the sum of the first $n$ natural numbers. Where one can think of the sum as a discrete area.



<!--more-->

## Visual Proof of $1 + \cdots + n = \binom{n+1}{2}$

The sum of the first $n$ natural numbers can be visualized as the sum of the upper (bzw. lower) triangular $n \times n$ table of ones. 


$$
\begin{matrix}
1 & 2 & 3 & \cdots & n-1 & n \\
\hline
1 & 1 & 1 & \cdots & 1 & 1 \\
  & 1 & 1 & \cdots & 1 & 1 \\
  &   & 1 & \cdots & 1 & 1 \\
  &   &   & \ddots & \vdots & \vdots \\   
  &   &   &        & 1 & 1 \\   
  &   &   &        &   & 1 \\
\end{matrix}
$$


Copying the array of ones and then flipping it so that the copy fits underneath the original, produces a $n \times (n+1)$ table of ones. Whose sum is $n(n+1)$.


$$
\left.
\,\smash[b]{\underbrace{
\!\begin{matrix}
1 & 1 & 1 & \cdots & 1 & 1 \\
\color{red}1 & 1 & 1 & \cdots & 1 & 1 \\
\color{red}1 & \color{red}1   & 1 & \cdots & 1 & 1 \\
\vdots  &  \color{red}1  &  \color{red}1  & \ddots & \vdots & \vdots \\   
\vdots  & \vdots  &   & \ddots       & 1 &  \vdots \\   
 \color{red}1 & \vdots & \vdots  &      & \ddots   & 1 \\
 \color{red}1 & \color{red}1  & \vdots & & & \color{red}1 \\  
\color{red}1 & \color{red}1 & \color{red}1 & \cdots & \color{red}1 & \color{red}1 \\
\end{matrix}\!
}_{n \text{ columns}}}\,\right\}{n+1\text{ rows}}
$$




Since the new table is exactly twice the size and sum of the original, $1 + \cdots + n = \binom{n+1}{2}$.



## Sum of Squares

Can something similar be done for the sum of squares? Represent each square $k^2$ as sum of $k$ with itself $k$ times. Then $S(n)$ can be thought of as the sum of the upper triangle of the $n \times  n$ table below.


$$
\begin{matrix}
1^2 & 2^2 & 3^2 & \cdots & (n-1)^2 & n^2 \\
\hline
1 & 2 & 3 & \cdots & n-1 & n \\
  & 2 & 3 & \cdots & n-1 & n \\
  &   & 3 & \cdots & n-1 & n \\
  &   &   & \ddots & \vdots & \vdots \\   
  &   &   &        & n-1 & n \\   
  &   &   &        &     & n \\
\end{matrix}
$$


Copying the table and adding it back to itself doesn't yield a formula, because summing squares isn't linear. Instead, I will show that $S(n)$ is a constant portion of the $n \times n$ table where each row is the sum of the first $n$ numbers.


$$
\begin{matrix}
1 & 2 & 3 & \cdots & n-1 & n \\
1 & 2 & 3 & \cdots & n-1 & n \\
\vdots &   & \ddots & \cdots & n-1 & n \\
\vdots &   &   & \ddots & \vdots & \vdots \\   
1 & 2 & 3 & \cdots & n-1 & n \\
1 & 2 & 3 & \cdots & n-1 & n \\
\end{matrix}
$$



Since all the rows are identical, the table sum is $n\binom{n+1}{2}$. Partition the table into the upper triangle, diagonal, and the lower triangle regions; the partition sums will be denoted $\color{blue}{UTP(n)}$, $\color{green}{D(n) = \binom{n+1}{2}}$, and $\color{orange}{LTP(n)}$, respectively.


$$
\begin{matrix}
\color{green}\underline1 & \color{blue}2 & \color{blue}3 & \cdots & \cdots& \color{blue}n-1 & \color{blue}n \\
\color{orange}1 & \color{green}\underline2 & \color{blue}3 & \cdots & \cdots & \color{blue}n-1 & \color{blue}n \\
\color{orange}1 & \color{orange}2 & \color{green}\underline3 & \cdots & \cdots & \color{blue}n-1 & \color{blue}n \\
\vdots  &   & \color{orange}3 & \ddots & \cdots & \vdots & \vdots \\
\vdots  &   & \vdots & \ddots & \color{green}\underline{n-2} & \color{blue} n-1 & \color{blue}n \\   
\vdots  &   & \color{orange}3 & \cdots & \color{orange}n-2 & \color{green}\underline{n-1} & \color{blue}n \\   
\color{orange}1 & \color{orange}2 & \color{orange}3 & \cdots & \cdots & \color{orange}n-1 & \color{green}\underline{n} \\  
\end{matrix}
$$


Now in terms of this partitioned table, the sum of squares is $S(n) = n\binom{n+1}{2} - LTP(n)$. Deleting the diagonal $D(n)$ from the previous table yields yet another table. It has $n-1$ identical rows, each the sum of the first $n$ numbers.


$$
\left.
\,\smash[b]{\underbrace{
\begin{matrix}
\color{orange}1 & \color{blue}2 & \color{blue}3 & \cdots & \cdots & \color{blue}n-1 & \color{blue}n \\
\color{orange}1 & \color{orange}2 & \color{blue}3 & \cdots & \cdots & \color{blue}n-1 & \color{blue}n \\
\vdots  &   & \color{orange}3 & \ddots & \cdots & \vdots & \vdots \\
\vdots  &   & \vdots & \ddots & \color{blue} n-2 & \color{blue} n-1 & \color{blue}n \\   
\vdots  &   & \color{orange}3 & \cdots & \color{orange}n-2 & \color{blue} n-1 & \color{blue}n \\   
\color{orange}1 & \color{orange}2 & \color{orange}3 & \cdots & \cdots & \color{orange}n-1 & \color{blue}n \\  
\end{matrix}
}_{n \text{ columns}}}
\right\}{n-1\text{ rows}}
$$




Summarizing, both partitioned tables give the following useful relationships.


$$
\begin{array}{rl}
UTP(n) + LTP(n) =& (n-1)\binom{n+1}{2}\\
S(n) =& n\binom{n+1}{2} - LTP(n)\\
\end{array}
$$


The lower triangle partition sum is


$$
\begin{align}
LTP(n) &= 1 + \binom{3}{2} + \cdots +  \binom{n-1}{2} +  \binom{n}{2} \\
       &= \sum^{n-1}_{i = 1}  \binom{i+1}{2} \\
\end{align}
$$



The upper triangle partition sum is


$$
\begin{align}
UTP(n) &= 2 + 2(3) + \cdots + (n-2)(n-1) +  (n-1)(n) \\
      &=  \sum^{n-1}_{i = 1} i(i+1) \\
      &= 2\sum^{n-1}_{i = 1} \binom{i+1}{2} \\
      &= 2 \times LTP(n)
\end{align}
$$


Substituting $UTP = 2 \times LTP$ into the equation from earlier produces a closed formula for $LTP$.


$$
\begin{gather}
UTP(n) + LTP(n) = 3 \times LTP(n) = (n-1) \binom{n+1}{2}  \Longrightarrow \\
\bf{LTP(n) = \frac{n-1}{3}\binom{n+1}{2}}\\
\end{gather}
$$


**Remark**: The formula for $LTP$ is interesting in its own right, because it represents the discrete volume of the tetrahedron defined by all the lattice points $\{ (x,y,z) \in \mathbb{Z}^3 \}$ in the non-negative octant, bounded by the plane $x + y + z = n - 1$.

Finally, substituting the formula for $LTP$ into the equation for $S(n)$ produces the familiar closed formula for the sum for squares.


$$
\begin{align}
S(n) &=  n\binom{n+1}{2} - LTP(n) \\
     &= n\binom{n+1}{2}  - \frac{n-1}{3}\binom{n+1}{2}\\
     &= \frac{2n +1}{3} \binom{n+1}{2}\\
     &= \bf{\frac{n(n+1)(2n + 1)}{6}} \\
\end{align}
$$



While my derivation of the closed formula of $S(n)$ isn't visual in the same way as the proof of $\sum_{i < n+1} i = \binom{n+1}{2}$, discrete volumes were explicitly manipulated. Specifically, the upper and lower triangular partitions are discrete volumes in the positive octant of $\mathbb{Z}^3$.



### Data Driven Ansatz

While developing the proof in the previous section, I experimented with regressing the formula. Recall the $n \times n$ table from earlier.



$$
\begin{matrix}
1 & 2 & 3 & \cdots & n-1 & n \\
1 & 2 & 3 & \cdots & n-1 & n \\
\vdots &   & \ddots & \cdots & n-1 & n \\
\vdots &   &   & \ddots & \vdots & \vdots \\   
1 & 2 & 3 & \cdots & n-1 & n \\
1 & 2 & 3 & \cdots & n-1 & n \\
\end{matrix}
$$


From before, we know the table sum, $n\binom{n+1}{2}$, is a cubic polynomial in $n$ and it bounds $S(n)$. So, we can try to fit a third degree polynomial to $S(n)$. Suppose $S(n) = an^3 + bn^2 + cn +d$. Sampling $S(n)$ at $n=1,2,3,4$ generates a system of equations to solve.



$$
\begin{array}{rrl}
1 &= S(1) &= a + b + c + d \\
5 &= S(2) &= 8a + 4b + 2c + d \\
14 &= S(3) &= 27a + 9b + 3c + d \\
30 &= S(4) &= 64a + 16b + 4c + d \\
\end{array}
$$


Rewrite as a matrix equation.



$$
\underbrace{
\begin{bmatrix}
1 & 1 & 1 & 1\\
8 & 4 & 2 & 1\\
27 & 9 & 3 & 1\\
64 & 16 & 4 & 1\\
\end{bmatrix}}_{A}
\begin{bmatrix}
a \\
b \\
c \\
d \\
\end{bmatrix}
=
\begin{bmatrix}
1 \\
5 \\
14 \\
30 \\
\end{bmatrix}
$$


Solve for the coefficients by multiplying the equation by the pseudoinverse, $(A^TA)^{-1}A^T$.



$$
\begin{bmatrix}
a \\
b \\
c \\
d \\
\end{bmatrix}
=
(A^TA)^{-1}A^T
\begin{bmatrix}
1 \\
5 \\
14 \\
30 \\
\end{bmatrix}
$$


I calculated the coefficients of the cubic model using the following python script.

```python
from numpy import matrix
from numpy.linalg import inv

A = matrix([[1,1,1,1],[8,4,2,1],[27,9,3,1],[64,16,4,1]])
v = matrix([[1],[5],[14],[30]])
w = inv(A.transpose() * A)*A.transpose()*v

# the coefficients of the cubic model
In [1]: w.transpose()
Out[1]: matrix([[1/3, 1/2, 1/6, 0]])
```

Substituting the computed coefficients into the cubic model of $S(n)$ yields the same closed formula derived earlier.



$$
\begin{align}
S(n) &= \frac{1}{3}n^3 + \frac{1}{2}n^2 + \frac{1}{6}n \\
     &= \frac{2n^3 + 3n^2+n}{6} \\
     &= \frac{n(2n^2 + 3n + 1)}{6} \\
     &= \frac{n(2n + 1)(n + 1)}{6}
\end{align}
$$



At this point the regressed formula for $S(n)$ is a proposal. However, we know the formula is true for all $n$ by induction, or the previous section.



[1]: https://monoid.mathematik.uni-mainz.de/category/aktuelles-schuljahr/