# Counting representations by two fourth powers and two squares with denominator five

## Original statement

For each nonnegative integer $n$, let $r(n)$ count the ordered quadruples $(a,b,c,d)$ of nonnegative integers satisfying
$$n=a^4+b^2+\frac{c^4+d^2}{5}.$$

For $0\le n\le100$ the counts in order are as follows.

$(r(0),\ldots,r(9))=(1,3,4,3,3,6,7,3,1,4)$  
$(r(10),\ldots,r(19))=(5,4,2,3,8,5,3,9,10,6)$  
$(r(20),\ldots,r(29))=(7,11,10,3,2,6,8,9,3,9)$  
$(r(30),\ldots,r(39))=(16,5,4,11,9,7,9,9,12,7)$  
$(r(40),\ldots,r(49))=(2,8,11,7,2,11,14,4,3,10)$  
$(r(50),\ldots,r(59))=(10,9,8,9,21,9,3,9,5,7)$  
$(r(60),\ldots,r(69))=(4,10,17,8,3,15,15,9,9,16)$  
$(r(70),\ldots,r(79))=(20,5,3,5,7,11,3,11,18,4)$  
$(r(80),\ldots,r(89))=(6,22,18,11,14,15,19,10,2,9)$  
$(r(90),\ldots,r(99))=(16,10,3,9,16,11,7,19,16,13)$  
$r(100)=12$

## Source or original work

Zhi-Wei Sun gave the table and the first conjecture. JeremyDevs formalized the counting rule. ordinarybob established scaling, and Cameron-Lyons and k-karthik-pai gave bounds in finite ranges. Smaran Reddy Damugatla reports a computational check of existence.

## Definitions and assumptions

Division is exact, so $5\mid c^4+d^2$. Zero is allowed in every position. The notation $r(n)$ denotes the source count $a(n)$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Sun on fourth powers and squares with eight choices of coefficients

https://raw.githubusercontent.com/oeis/oeisdata/1e1949b90910bdfb004d00629912506087e5a27a/seq/A349/A349945.seq

Paper 6b2d9a0fa3bf4a321ae90902 / 5 / root

SHA-256: 384478bd168926d9a833eb78ca683ab83e657e1ecd972c2504263f66e59cb9cc

Zhi-Wei Sun, OEIS A349945, revision thirty-five, lines two through five, counts for indices zero through one hundred with offset on line nineteen.

%S A349945 1,3,4,3,3,6,7,3,1,4,5,4,2,3,8,5,3,9,10,6,7,11,10,3,2,6,8,9,3,9,16,5,
%T A349945 4,11,9,7,9,9,12,7,2,8,11,7,2,11,14,4,3,10,10,9,8,9,21,9,3,9,5,7,4,10,
%U A349945 17,8,3,15,15,9,9,16,20,5,3,5,7,11,3,11,18,4,6,22,18,11,14,15,19,10,2,9,16,10,3,9,16,11,7,19,16,13,12
%N A349945 Number of ways to write n as a^4 + b^2 + (c^4 + d^2)/5 with a,b,c,d nonnegative integers.
