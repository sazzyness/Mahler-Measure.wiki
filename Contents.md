

### FindL5RecipPolys
> An application of Algorithm 2 of Chapter 5.2 in SageMath.
> This algorithm finds length 5 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL5RecipPolys)

### FindL6RecipPolys
> An application of Algorithm 5 of Chapter 5.2 in SageMath.
> This algorithm finds length 6 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL6RecipPolys)

### FindL7RecipPolys
> An application of Algorithm 3 of Chapter 5.2 - which is defined for generic length - adapted specifically for length 7 and applied in SageMath.
> This algorithm finds length 7 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL7RecipPolys)

### FindL8RecipPolys
> An application of Algorithm 3 of Chapter 5.2 - which is defined for generic length - adapted specifically for length 8 and applied in SageMath.
> This algorithm finds length 8 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL8RecipPolys)

### FindL9RecipPolys
> An application of Algorithm 3 of Chapter 5.2 - which is defined for generic length - adapted specifically for length 9 and applied in SageMath.
> This algorithm finds length 9 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL9RecipPolys)

### FindL10RecipPolys
> An application of Algorithm 3 of Chapter 5.2 - which is defined for generic length - adapted specifically for length 10 and applied in SageMath.
> This algorithm finds length 10 reciprocal polynomials which share an irreducible factor with a given polynomial p.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindL10RecipPolys)

### FindShortRecipPolys
> An application of Algorithm 3 of Chapter 5.2 in SageMath.
> This code takes a polynomial and a desired length as inputs. It returns reciprocal multiples of the desired length which share an irreducible factor with the given polynomial.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/FindShortRecipPolys)

### findshortrecipmultiples
> While following the same theory as Algorithm 3 of Chapter 5.2, the method this code uses is slightly different. It is built on the idea of backtracking, where we start at the lowest branch and work backwards from there. This helps to use fewer nested loops, making the code faster.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/5d0e8e2fddf7c37acfd88092aef5c8abdeae87b0/findshortrecipmultiples)

> The following is a visual example of the 'state' matrix in the code:

<p align="center">
<img width="554" height="457" alt="Screenshot 2025-07-23 135220" src="https://github.com/user-attachments/assets/7b0dc9f3-0de2-4b19-ba80-3d70ba3b64f6" />
</p>

> For a desired length L, we have floor(L/2) 'i' in consideration. For example, for lengths 6 and 7, we have 3 'i', i.e., d1, d2, d3, e1, e2, and e3. 
> The 'state' matrix is a 2i x 2 matrix. The rows alternate between d_i and e_i, where, for i>1, d_i ranges between 0 and a maximum value, determined using the theory in Chapter 4.2. For i=1, d_1 starts from 1. e_i is always either -1 or 1. The first column is the current d_i's and e_i's under consideration, while the second column is their maximum values.

### FindAll5
> An application of Algorithm 6 in Chapter 6.2 in SageMath.
> This finds all length 5, monic, reciprocal, primitive, non-cyclotomic polynomials with house within a desired range. 
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/0bb9cfe5a7ee7268f8525bd9b03abecbac3b53f2/FindAll5)

### FindAllL6Polys
> An application of the algorithm described in Chapter 7 in SageMath.
> This code finds all length 6, monic, reciprocal, primitive, non-cyclotomic polynomials with house within a desired a range and Mahler measure below some upper bound.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/0bb9cfe5a7ee7268f8525bd9b03abecbac3b53f2/FindAllL6Polys)

### FindAllL7Polys
> An application of the algorithm escribed in Chapter 8 in SageMath.
> This code finds all length 7, monic, reciprocal, primitve, non-cyclotomic polynomials with house within a desired range and Mahler measure below some upper bound.
> Found [here](https://github.com/sazzyness/Mahler-Measure/blob/0bb9cfe5a7ee7268f8525bd9b03abecbac3b53f2/FindAllL7Polys)