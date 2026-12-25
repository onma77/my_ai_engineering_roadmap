
1. Introduction

I studied complex numbers and their importance in AI, signal processing and Fourier transforms.

A complex number has two components:

z=a+bi,\quad i^2=-1

* = Real part.
* = Imaginary part.

2. Complex Arithmetic

I learned four basic operations:

* Addition: Add real and imaginary parts separately.
* Multiplication: Multiply and simplify using .
* Conjugate: Change the sign of the imaginary part.
* Division: Multiply by the denominator’s conjugate.

Example:

(3+2i)(1+4i)=-5+14i

3. Complex Plane and Polar Form

Complex numbers can be represented as points on a 2D plane, with real and imaginary axes.

Polar form represents a complex number using magnitude and angle:

z=r(\cos\theta+i\sin\theta)

It makes multiplication and rotation easier.

4. Euler’s Formula

e^{i\theta}=\cos\theta+i\sin\theta

I learned that complex exponentials represent rotations around a unit circle.

5. Applications in AI

* DFT: Breaks signals into different frequency components.
* Signal Processing: Represents waves and oscillations.
* Transformers: Sinusoidal positional encoding uses sine and cosine.
* RoPE: Uses complex rotations to encode relative token positions.

6. Python Implementation

I explored Python’s built-in complex number support using j, alongside cmath and NumPy.

z = 3 + 2j
w = 1 + 4j
print(z + w)
print(z * w)
print(abs(z))

7. Key Takeaways

* Complex multiplication represents rotation and scaling.
* Euler’s formula connects exponentials with trigonometry.
* Roots of unity are important in DFT.
* Complex numbers are useful in signal processing and transformer architectures.

What I need to practise: Complex arithmetic, polar conversion, rotations and implementing DFT in Python.
