![Plotter Screenshot](http://i.imgur.com/SyPTmI5.png)

# What is this?
This tool allows you to visualize, in real-time, in a browser, how complex functions distort the complex plane, like in [the Conformal Pictures Wikipedia entry](https://en.wikipedia.org/wiki/Conformal_pictures).

The rendered image is created by evaluating the user-supplied function and then using the results of that function to look up a color in an image which is infinitely tiled over the [Complex Plane](https://en.wikipedia.org/wiki/Complex_plane). By changing the expression in the input field, you can visualize how various functions distort the plane.

It's important to note that When rendering with these infinitely-tiled images, _the mapping that is rendered is actually the inverse of the function given_. This is because it is prohibitively expensive to compute images of the function itself. (In fact, we are rendering a kind of "_pull-back_".) Specifically, when rendering a pixel in the image, the location of that pixel in the complex plane is passed to your function, which produces a complex value. That transformed value specifies a location in the original image. This procedure is fast, but plots the inverse of the function given. So, if you want to plot e.g. log(z), then you should instead put in e^z.

# Available Functions and Variables
There are a large number of functions and variables at your disposal.

* **Basic arithmetic operators** -- "+ - * /" for combining various complex numbers
* **Various Remainder methods** -- "modf, moda, modb" for computing remainder from complex division.
* **Functions** -- "sin, cos, tan, ctg, log, ^" for computing sinus and cosine, along with complex power and logarithms
* **More functions** -- "conj, re, im, floor, ceil" to compute complex conjugate or taking real or imaginary parts of complex expression, or rounding complex numbers.
* **Constants** -- "<a,b>" for defining a complex number (a,b) from two real-values.
* **Pre-Defined Constants** -- "pi, e, a, b" for using common constants. a and b will take on the value of the real and complex part of the point in the complex plane.
* **Iteration function** -- "iter" to replace all occurencies of z with the same function specific number of times.
* **"Animated" Parameters** -- "t" can be used in place of a real value to provide some animation to your plot. It slowly oscillates between -1 and 1, "q" is slowly increases from 0 to 1000 ten wraps back to 0 and repeats process.

## Neat Examples

* [Quadratic and Inverse Functions](http://brandonpelfrey.github.io/complex-function-plot/?expression=el4yIC0gMS96ICsgKDIrdCkqeg==)
* [Logarithmic Function and Complex-Valued Powers](http://brandonpelfrey.github.io/complex-function-plot/?expression=bG9nKCgyK3QpKnopLWVeeg==)
* [Rotations By Multiplying Powers of i](http://brandonpelfrey.github.io/complex-function-plot/?expression=eippXigxK3Qp)
* [Complex-Valued Trigonometric Functions](http://brandonpelfrey.github.io/complex-function-plot/?expression=Y29zKHordCkgLSBzaW4odCsxK3peMik=)

# How does it work?
This tool runs in real-time thanks to a few other libraries.

1. Expressions given by the user are parsed using the [PEG.js](http://pegjs.org/) library along with a grammar written specifically for this plotter that encapsulates complex-valued arithmetic and functions. The grammar is fed to PEG.js which produces a parser, and that parser is then used to transform mathematical expressions into a WebGL-compatible snippet of code. The generated code is placed into a WebGL shader template and compiled to give a new rendering based on the expression supplied by the user. All of this happens ~instantly, even on a phone.
2. [THREE.js](http://threejs.org/) is used to set up the full-window Quad, manage GLSL uniforms, shader compilation, etc. (Basically all the boilerplate display logic).
3. jQuery is used for some very minor setup logic (could be easily removed...)