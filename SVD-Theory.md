Caveat: this page assumes a familiarity with basic linear algebra like matrix operations, etc. 

## Singular Value Decomposition
The singular value decomposition (SVD) is the factorisation of a matrix _A_ into the product of three matrices _A_ = _U__D__V_.transpose(). _D_ is a diagonal matrix and the columns of _U_ and _V_ are orthonormal, which means they are all of unit length and orthogonal. The values of _D_ are called the **singular values**, and columns of _V_ are the **left singular vectors**, and the columns of _U_ are the **right singular vectors**. This can be done for any matrix, and is a useful technique for finding the 'inverse' of a matrix that is non-invertible - called the **pseudoinverse**. But I digress. Let's focus on the singular values and vectors. What are these?

The best intuitive explanation I've heard, [among](https://math.stackexchange.com/questions/261801/how-can-you-explain-the-singular-value-decomposition-to-non-specialists?newreg=52481771fb694059b59df83f1745448a) [many](https://www.quora.com/What-is-an-intuitive-explanation-of-singular-value-decomposition-SVD), is that the left singular vectors are **contributions** to the matrix _A_, with some vectors contributing 'more' than others. The [opening chapter of this book](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf), and in particular section 1.1, gives a good explanation of this, and I'll try my best to present that in my own words. 

## Right Singular Vectors
Let's define the **singular vectors** of a _n_ x _d_ matrix _A_. Let's say we are computing _A_**v** for some vector **v**, and for simplicity let's say **v** is of length 1 - that is, |**v**| = 1. If we want it to be more, we multiply by a scalar, but that doesn't affect the following. If we consider _A_ as a collection of row vectors **a_i**, which for the purposes of this matrix multiplication it kind of is, then we get 
_A_**v** = **a_i** . **v**
over all i, in vector notation. We know that the length of the projection of **a_i** onto **v** is |**a_i** . **v**|. We want to find the vector **v** that maximises the projection of all **a_i** onto **v** - that is, the vector that retains the biggest contribution, in other words, of _A_. So then the _first singular vector_, or greatest or biggest or whatever, is 
**v1** = argmax|_A_**v**|
over all |**v**| = 1. The first singular value of _A_ is the scalar for this contribution, _s1_ = |_A_**v1**|.  
This can also be described as the best fit line to all the row vectors of _A_, that minimises the sum of squared distances of the points that are the row vectors of _A_ to the line **v**. You can think of this as "given only one vector, how do we best fit to _A_?"

The next singular vector and value carry the same definition with the extra constraint that **v2** is orthogonal to **v1**, and so on - the next after that must be orthogonal to both, etc. You can see that as we add more vectors, we can fit to _A_ closer and closer. This has an upper bound - we don't need more vectors than _A_ has dimensions, but often it can be done with fewer, if _A_ is not square. Indeed, [Theorem 1.1](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf) (found on page 5) essentially says that if _A_ is _n_ x _d_ and has _r_ singular vectors (where _A_ is rank _r_ - that is, has _r_ linearly independent columns vectors and the dimension of the image is _r_), then for 1 <= _k_ <= _r_, the _k_-dimensional subspace spanned by the top _k_ singular vectors is the best-fit _k_ dimensional subspace for _A_. 

## Left Singular Vectors
So we've defined the right singular vectors, and the singular values (which have no left or right), above. What about left singular vectors? Well, [page six](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf) defines the left singular vectors for us. Let's first note that every vector **v** can be written as a linear combination of **v1**, **v2**, ..., **v_r** and a vector perpendicular to all the **v_i** (why only this many? Because _A_ is rank _r_). We can create a similar set by multiplying by _A_: _A_**v1**, _A_**v2**, ..., _A_**v_r**. We normalise them to unit length and get 
**u_i** = (1/_si_) * _A_**v_i**

These vectors **u_r** are the **left singular vectors** of _A_. It's worth calling out that all the left singular vectors are orthogonal. Why are they important? Why are we defining them thing way? Let's now get to the crux of this all, the Singular Value Decomposition Theorem. 

## SVD Theorem
The Singular Value Decomposition Theorem, [theorem 1.5 on page 8](https://www.cs.cmu.edu/~venkatg/teaching/CStheory-infoage/book-chapter-4.pdf) plus accompanying proof, simply states that if a _n_ x _d_ matrix _A_ with right singular vectors **v1**, **v2**, ..., **v_r**, left singular vectors **u_i** as defined above, and corresponding singular values _s1_, _s2_, ..., _sr_, then _A_ = sum from 1 to _r_ of _si_**u_i** **v_i**.transpose().

That's not elegantly written there, but note that _r_ vectors **x_i** and **y_i** being multiplied like so, **x_i** **y_i**.transpose(), amounts to the matrix multiplication _X_ _Y_ where the rows of _X_ are the **x_i** and ditto for _Y_. Therefore, we have that _A_ = _U_ _S_ _V_.transpose(), where _U_'s rows are **u_i**, _V_'s rows are **v_i**, and _S_ is a diagonal matrix with elements _si_. 

This is what the singular value decomposition of a matrix is. When spelled out like this, it may just seem like a weird mathematical trick, or bit of notation. So what? We got some vectors out. But knowing that these are "the most contributing vectors", or that a matrix can be split into two orthonormal matrices and a diagonal matrix, is immensely helpful. 

## Uses
One notable use that I called out above is computing the 'inverse', or pseudoinverse, of a matrix. Not all matrices are invertible. But you might need the matrix _A'_ such that _A_ _A'_ = _I_, and _A_ can't be traditionally inverted. Bring on SVD! Since each of _U_ and _V_ are orthonormal, they can be inverted. Easy. And as for _S_, well, what we do here is that for all nonzero elements on the diagonal, we invert these, and leave all zero elements as zero. This may seem like cheating to get around regular inversion, and it sort of is, but it works. 

Another example I called out in the [home page of the wiki](https://github.com/dmckinnon/SVD_Compression/wiki) - if you have a large matrix of values or correlations, like customers to purchases, and you want to know only the 50 most meaningful transactions. Use the 50 biggest singular values and vectors. Drastically reduces your matrix size. 
Then there's what I implemented here: [Image compression](https://github.com/dmckinnon/SVD_Compression/wiki/Image-compression).
