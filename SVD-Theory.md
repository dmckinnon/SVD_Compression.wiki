Caveat: this page assumes a familiarity with basic linear algebra like matrix operations, etc. 

## SVD
The singular value decomposition is the factorisation of a matrix _A_ into the product of three matrices _A_ = _U__D__V_.transpose(). _D_ is a diagonal matrix, and the columns of _U_ and _V_ are orthonormal, which means they are all of unit length, and orthogonal. The values of _D_ are called the **singular values**, and columns of _V_ are the **left singular vectors**, and the columns of _U_ are the **right singular vectors**. This can be done for any matrix, and is a useful technique for finding the 'inverse' of a matrix that is non-invertible - called the **pseudoinverse**. But I digress. Let's focus on the singular values and vectors. What are these?

The best intuitive explanation I've heard, [among](https://math.stackexchange.com/questions/261801/how-can-you-explain-the-singular-value-decomposition-to-non-specialists?newreg=52481771fb694059b59df83f1745448a) [many](https://www.quora.com/What-is-an-intuitive-explanation-of-singular-value-decomposition-SVD), is that the left singular vectors are **contributions** to the matrix _A_, with some vectors contributing 'more' than others. The [opening chapter of this book](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf), and in particular section 1.1, gives a good explanation of this, and I'll try my best to present that in my own words. 

## Right Singular Vectors
Let's define the **singular vectors** of a _n_ x _d_ matrix _A_. Let's say we are computing _A_**v** for some vector **v**, and for simplicity let's say **v** is of length 1 - that is, |**v**| = 1. If we want it to be more, we multiply by a scalar, but that doesn't affect the following. If we consider _A_ as a collection of row vectors **a_i**, which for the purposes of this matrix multiplication it kind of is, then we get 
_A_**v** = **a_i** . **v**
over all i, in vector notation. We know that the length of the projection of **a_i** onto **v** is |**a_i** . **v**|. We want to find the vector **v** that maximises the projection of all **a_i** onto **v** - that is, the vector that retains the biggest contribution, in other words, of _A_. So then the _first singular vector_, or greatest or biggest or whatever, is 
**v1** = argmax|_A_**v**|
over all |**v**| = 1. The first singular value of _A_ is the scalar for this contribution, _s1_ = |_A_**v1**|.  
This can also be described as the best fit line to all the row vectors of _A_, that minimises the sum of squared siatances of the points that are the row vectors of _A_ to the line **v**. You can think of this as "given only one vector, how do we best fit to _A_?"

The next singular vector and value carry the same definition with the extra constraint that **v2** is orthogonal to **v1**, and so on - the next after that must be orthogonal to both, etc etc. You can see that as we add more vectors, we can fit to _A_ closer and closer. This has an upper bound - we don't need more vectors than _A_ has dimensions, but often it can be done with fewer, if _A_ is not square. Indeed, [Theorem 1.1](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf) (found on page 5) essentially says that if _A_ is _n_ x _d_ and has _r_ singular vectors (where _A_ is rank _r_ - that is, has _r_ linearly independent columns vectors and the dimension of the image is _r_), then for 1 <= _k_ <= _r_, the _k_-dimensional subspace spanned by the top _k_ singular vectors is the best-fit _k_ dimensional subspace for _A_. 

## Left Singular Vectors
So we've defined the right singular vectors, and the singular values (which have no left or right), above. What about left singular vectors? Well, this same source 
