---
title: "Unit 3: Differentiation: Composite, Implicit, and Inverse Differentiation"
description: "AP Calculus notes on chain rule, implicit differentiation, inverse functions, logarithmic differentiation, and inverse trig derivatives."
sidebar:
  order: 3
---

## Chain rule

<div class="theorem-box">

**Theorem (Chain Rule).** If $$y = f(g(x))$$, then

$$
\frac{dy}{dx} = f'(g(x))g'(x).
$$

</div>

The outside derivative is evaluated at the inside function, and then multiplied by the derivative of the inside function.

<div class="theorem-box">

**Proof (Chain rule).** Let $$u=g(x)$$ and $$y=f(u)$$. A small change in $$x$$ creates a small change in $$u$$, and that creates a small change in $$y$$. The ratio can be split as

$$
\frac{\Delta y}{\Delta x}
=
\frac{\Delta y}{\Delta u}\cdot\frac{\Delta u}{\Delta x}.
$$

As $$\Delta x\to0$$, the intermediate change $$\Delta u\to0$$ for a differentiable inside function. The two ratios approach $$f'(u)$$ and $$g'(x)$$, so

$$
\frac{dy}{dx}=f'(g(x))g'(x).
$$

</div>

The chain rule is about layered change. If $$x$$ changes, then the inside function $$g(x)$$ changes first. That change then causes the outside function $$f(g(x))$$ to change.

Symbolically,

$$
\frac{dy}{dx}
=
\frac{dy}{du}\cdot\frac{du}{dx}.
$$

The notation makes the chain rule look like canceling fractions. That is a useful way to remember it, but derivatives are limits of ratios, so algebra with derivative notation still needs a rule that justifies it.

AP problems often hide the chain rule inside:

- powers of expressions,
- trig functions with nontrivial angles,
- exponentials with nontrivial exponents,
- logarithms of expressions,
- inverse trig functions with expressions inside.

Whenever you differentiate an outside function, pause and ask what the inside function is.

<div class="theorem-box">

**Example.** Differentiate $$y=(3x^2+1)^5$$.

The outside function is a fifth power and the inside function is $$3x^2+1$$. Differentiate the outside power, keeping the inside unchanged, then multiply by the derivative of the inside:

$$
\frac{dy}{dx}=5(3x^2+1)^4\cdot\frac{d}{dx}(3x^2+1).
$$

Since $$\frac{d}{dx}(3x^2+1)=6x$$,

$$
\frac{dy}{dx}=5(3x^2+1)^4(6x)=30x(3x^2+1)^4.
$$

</div>

Note that the chain rule should be used for all layers of a function. For example, if you have a function $$f(g(h(x)))$$, the derivative is equal to:

$$
\frac{d}{dx} f(g(h(x))) = f'(g(h(x)))g'(h(x))h'(x).
$$

This is correct because each layer contributes its own derivative factor, starting from the outside layer and moving inward.

### General chain rule

For a composition with any number of layers,

$$
F(x)=f_1(f_2(\cdots f_n(x)\cdots)),
$$

differentiate each layer once, from the outside toward the inside:

$$
F'(x)
=
f_1'(f_2(\cdots f_n(x)\cdots))
f_2'(f_3(\cdots f_n(x)\cdots))
\cdots
f_n'(x).
$$

Every derivative factor is evaluated at the expression immediately inside its layer. The process stops only when the derivative reaches $$x$$.

:::strategy
1. Mark the layers before differentiating.
2. Differentiate the outside layer while copying everything inside it unchanged.
3. Move inward one layer and multiply by its derivative.
4. Repeat until the innermost expression has been differentiated.
5. Apply product or quotient rules to the larger structure when the composition is only one factor of the function.
:::

<div class="theorem-box">

**Example.** Differentiate

$$
y=e^{\sin((3x^2-1)^4)}.
$$

There are four changing layers: the exponential, sine, fourth power, and quadratic. Differentiate them in that order:

$$
\frac{dy}{dx}
=
e^{\sin((3x^2-1)^4)}
\cos((3x^2-1)^4)
\cdot4(3x^2-1)^3
\cdot6x.
$$

Therefore,

$$
\frac{dy}{dx}
=
24x(3x^2-1)^3
\cos((3x^2-1)^4)
e^{\sin((3x^2-1)^4)}.
$$

</div>

<div class="theorem-box">

**Example.** Let

$$
F(x)=\frac{(x^2+1)e^{(x-1)^2}}{x+1}.
$$

Find the equation of the tangent line to $$F$$ at $$x=2$$.

The numerator is a product containing a composite exponential. Let

$$
N(x)=(x^2+1)e^{(x-1)^2}.
$$

Use the product and chain rules:

$$
N'(x)
=
2xe^{(x-1)^2}
+(x^2+1)e^{(x-1)^2}\cdot2(x-1).
$$

Now apply the quotient rule:

$$
F'(x)
=
\frac{N'(x)(x+1)-N(x)}{(x+1)^2}.
$$

At $$x=2$$,

$$
N(2)=5e
\qquad\text{and}\qquad
N'(2)=4e+10e=14e.
$$

Thus

$$
F(2)=\frac{5e}{3}
$$

and

$$
F'(2)
=
\frac{(14e)(3)-5e}{9}
=
\frac{37e}{9}.
$$

The tangent line is

$$
y-\frac{5e}{3}
=
\frac{37e}{9}(x-2).
$$

</div>

---

## Implicit differentiation

Implicit equations describe a relationship rather than a solved function, meaning that the $$x$$s and $$y$$s of the equation are not fully separated. To take $$\frac{dy}{dx}$$ of such function we can use implicit differentiation.

:::tip
When differentiating with respect to $$x$$, attach $$dy/dx$$ when the term you are differentiating includes $$y$$. Another way to think about it is that you are differentiating using $$\frac{d}{dx}$$, so any term with $$y$$ will have to add a $$y$$ to the fraction, meaning it will have to include a $$\frac{dy}{dx}$$ (or $$y'$$) term.

- $$\frac{d}{dx}(y^2)=2y\frac{dy}{dx}$$
- $$\frac{d}{dx}(\sin y)=\cos y\frac{dy}{dx}$$
- $$\frac{d}{dx}(xy)=x\frac{dy}{dx}+y$$

Terms involving only $$x$$, such as $$x^2$$ or $$\sin x$$, do not get an extra $$dy/dx$$. The derivative rules (you can treat everything in $$x$$ as one function and everything in $$y$$ as another function) still apply even during implicit differentiation.
:::

After differentiating, collect every term containing $$dy/dx$$ on one side. Factor out $$dy/dx$$ only after all product and chain rules have been expanded. The remaining coefficient determines the slope. If that coefficient is zero while the other side is nonzero, the curve may have a vertical tangent rather than an ordinary finite slope.

<div class="theorem-box">

**Example.** Find the slope of the tangent line of the circle $$x^2+y^2=25$$ at the point $$(3,4)$$.

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{tikzpicture}
\begin{axis}[
  axis lines=middle, axis equal image,
  xmin=-5.5, xmax=5.5, ymin=-5.5, ymax=5.5,
  xtick={-5,0,3,5}, ytick={-5,0,4,5},
  grid=both, grid style={gray!18},
  width=8cm, height=8cm,
  xlabel=$x$, ylabel=$y$,
]
\addplot[blue, very thick, samples=240, domain=0:360] ({5*cos(x)},{5*sin(x)});
\addplot[orange!85!black, thick, domain=-1:5.3] {-0.75*(x-3)+4};
\addplot[gray!70, dashed] coordinates {(0,0) (3,4)};
\addplot[only marks, mark=*, mark size=1.8pt, blue] coordinates {(3,4)};
\node[blue, anchor=south west] at (axis cs:3,4) {$(3,4)$};
\node[orange!85!black, anchor=south east] at (axis cs:1.1,5.4) {tangent slope $-\frac{x}{y}$};
\end{axis}
\end{tikzpicture}
```

Differentiate both sides with respect to $$x$$, remembering that $$y$$ depends on $$x$$:

$$
2x+2y\frac{dy}{dx}=0.
$$

Solve for $$\frac{dy}{dx}$$:

$$
\frac{dy}{dx}=-\frac{x}{y}.
$$

Now substitute the point $$(3,4)$$:

$$
\frac{dy}{dx}\Big|_{(3,4)}=-\frac{3}{4}.
$$

So the tangent line at $$(3,4)$$ has slope $$-\frac34$$.

</div>

<div class="theorem-box">

**Example.** The curve

$$
x^2y+\sin(xy)=x+\sin1
$$

passes through $$(1,1)$$. Find the equation of its tangent line at that point.

Differentiate both sides with respect to $$x$$. The term $$x^2y$$ needs the product rule, while $$\sin(xy)$$ needs both the chain rule and another product rule:

$$
2xy+x^2\frac{dy}{dx}
+\cos(xy)\left(x\frac{dy}{dx}+y\right)
=1.
$$

Collect the derivative terms:

$$
\left(x^2+x\cos(xy)\right)\frac{dy}{dx}
=
1-2xy-y\cos(xy).
$$

Therefore,

$$
\frac{dy}{dx}
=
\frac{1-2xy-y\cos(xy)}{x^2+x\cos(xy)}.
$$

At $$(1,1)$$,

$$
\frac{dy}{dx}
=
\frac{-1-\cos1}{1+\cos1}
=-1.
$$

The tangent line is

$$
y-1=-(x-1),
$$

or

$$
y=-x+2.
$$

</div>

---

## Derivatives of inverse functions

<div class="theorem-box">

**Theorem (Inverse Function Derivative).** If $$f$$ is differentiable and invertible with $$f'(a) \ne 0$$, then

$$
(f^{-1})'(b) = \frac{1}{f'(a)}
$$

where $$b = f(a)$$.

Equivalent formula:

$$
(f^{-1})'(x) = \frac{1}{f'(f^{-1}(x))}.
$$

</div>

The derivative of an inverse is a reciprocal slope, but the reciprocal is taken at the matching point on the original function. If $$f(a)=b$$, then the point $$(a,b)$$ on $$f$$ becomes $$(b,a)$$ on $$f^{-1}$$. The slope $$f'(a)$$ belongs to the original point, while $$(f^{-1})'(b)$$ belongs to the reflected point.

The condition $$f'(a)\ne0$$ matters. A horizontal tangent on $$f$$ reflects to a vertical tangent on its inverse, so the inverse does not have a finite derivative there.

<div class="theorem-box">

**Proof (Inverse Function Derivative).** If $$y=f(x)$$ and $$x=f^{-1}(y)$$, then composing the functions gives

$$
f(f^{-1}(x))=x.
$$

Differentiate both sides:

$$
f'(f^{-1}(x))(f^{-1})'(x)=1.
$$

Solving for the inverse derivative gives

$$
(f^{-1})'(x)=\frac{1}{f'(f^{-1}(x))}.
$$

</div>

<div class="theorem-box">

**Example.** Let $$f(x)=x^3+x$$. Given that $$f(1)=2$$, find $$(f^{-1})'(2)$$.

Here $$a=1$$ and $$b=2$$, since $$f(1)=1^3+1=2$$. First compute the derivative of $$f$$:

$$
f'(x)=3x^2+1.
$$

Evaluate it at $$a=1$$:

$$
f'(1)=3(1)^2+1=4.
$$

By the inverse function rule,

$$
(f^{-1})'(2)=\frac{1}{f'(1)}=\frac{1}{4}.
$$

</div>

<div class="theorem-box">

**Example.** Suppose $$f(2)=5$$ and $$f'(2)=-3$$. Define

$$
g(x)=f^{-1}(x^2+1).
$$

Find the equation of the tangent line to $$g$$ at $$x=2$$.

First find the point on $$g$$:

$$
g(2)=f^{-1}(5)=2.
$$

Differentiate the composite inverse function:

$$
g'(x)
=
(f^{-1})'(x^2+1)\cdot2x
=
\frac{2x}{f'(f^{-1}(x^2+1))}.
$$

At $$x=2$$,

$$
g'(2)
=
\frac4{f'(f^{-1}(5))}
=
\frac4{f'(2)}
=
-\frac43.
$$

Using the point $$(2,2)$$, the tangent line is

$$
y-2=-\frac43(x-2).
$$

</div>

### Derivatives of inverse trig functions

Using the newly learned inverse function formula, we can find the formulas for all of the inverse trig functions.

$$
\frac{d}{dx}(\arcsin x) = \frac{1}{\sqrt{1-x^2}}
$$

$$
\frac{d}{dx}(\arccos x) = -\frac{1}{\sqrt{1-x^2}}
$$

$$
\frac{d}{dx}(\arctan x) = \frac{1}{1+x^2}
$$

$$
\frac{d}{dx}(\operatorname{arcsec} x) = \frac{1}{\lvert x\rvert\sqrt{x^2-1}}
$$

$$
\frac{d}{dx}(\operatorname{arccsc} x) = -\frac{1}{\lvert x\rvert\sqrt{x^2-1}}
$$

$$
\frac{d}{dx}(\operatorname{arccot} x) = -\frac{1}{1+x^2}
$$

For AP work, $$\arcsin$$, $$\arccos$$, and $$\arctan$$ are the most common inverse trig functions. All six formulas follow from the inverse-function derivative formula; one proof is shown below.

The listed formulas give the derivative of the inverse trig function itself. If its input is another function $$u(x)$$, the chain rule adds a factor of $$u'(x)$$. For example,

$$
\frac{d}{dx}\arcsin(u)
=
\frac{u'}{\sqrt{1-u^2}},
$$

and

$$
\frac{d}{dx}\arctan(u)
=
\frac{u'}{1+u^2}.
$$

Domain restrictions still matter after differentiating. The derivative of $$\arcsin x$$ becomes unbounded at $$x=\pm1$$, and the absolute value in the arcsec and arccsc formulas cannot be dropped without knowing the sign of the input. An example proof for $$\arcsin x$$ is shown below.

<div class="theorem-box">

**Proof (Derivative of $$\arcsin x$$).** 

**Method 1 (Implicit Differentiation).** Let $$y=\arcsin x.$$

This means

$$
\sin y=x,
\qquad -\frac{\pi}{2}\le y\le \frac{\pi}{2}.
$$

Differentiate implicitly with respect to $$x$$:

$$
\cos y\frac{dy}{dx}=1.
$$

So

$$
\frac{dy}{dx}=\frac{1}{\cos y}.
$$

Since $$\sin y=x$$ and $$y$$ is in the principal range of arcsine, $$\cos y\ge0$$. Using $$\sin^2 y+\cos^2 y=1$$,

$$
\cos y=\sqrt{1-\sin^2 y}=\sqrt{1-x^2}.
$$

Therefore

$$
\frac{d}{dx}\arcsin x=\frac{1}{\sqrt{1-x^2}}.
$$

**Method 2 (Inverse Function Formula).** Let $$f(y)=\sin y$$, so $$f^{-1}(x)=\arcsin x$$. The inverse derivative formula gives

$$
(f^{-1})'(x)=\frac{1}{f'(f^{-1}(x))}.
$$

Since $$f'(y)=\cos y$$,

$$
\frac{d}{dx}\arcsin x
=
\frac{1}{\cos(\arcsin x)}.
$$

If $$\theta=\arcsin x$$, then $$\sin\theta=x$$ and $$\theta$$ is in the principal range where $$\cos\theta\ge0$$. Therefore

$$
\cos(\arcsin x)=\sqrt{1-x^2},
$$

so

$$
\frac{d}{dx}\arcsin x=\frac{1}{\sqrt{1-x^2}}.
$$

</div>

<div class="theorem-box">

**Example.** Differentiate $$y=\arctan(x^2)$$.

Use the chain-rule form with inside function $$u=x^2$$, so $$u'=2x$$:

$$
\frac{dy}{dx}=\frac{u'}{1+u^2}=\frac{2x}{1+(x^2)^2}.
$$

Simplifying the square gives

$$
\frac{dy}{dx}=\frac{2x}{1+x^4}.
$$

</div>

<div class="theorem-box">

**Example.** Differentiate and simplify

$$
y=\arcsin\left(\frac{x}{\sqrt{1+x^2}}\right).
$$

Let

$$
u=\frac{x}{\sqrt{1+x^2}}
=
x(1+x^2)^{-1/2}.
$$

Differentiate $$u$$ using the product and chain rules:

$$
u'
=
(1+x^2)^{-1/2}
-x^2(1+x^2)^{-3/2}
=
\frac1{(1+x^2)^{3/2}}.
$$

Also,

$$
1-u^2
=
1-\frac{x^2}{1+x^2}
=
\frac1{1+x^2}.
$$

Since $$1+x^2>0$$,

$$
\sqrt{1-u^2}=\frac1{\sqrt{1+x^2}}.
$$

Apply the chain-rule form of the arcsine derivative:

$$
\frac{dy}{dx}
=
\frac{u'}{\sqrt{1-u^2}}
=
\frac{1/(1+x^2)^{3/2}}{1/\sqrt{1+x^2}}
=
\frac1{1+x^2}.
$$

</div>

---

## Logarithmic differentiation

Logarithmic differentiation is useful when a function has products, quotients, powers, or variables in both the base and exponent. The idea is to take the natural logarithm of both sides, use log laws to simplify, and then differentiate implicitly.

For example, if

$$
y=(x^2+1)^3\sqrt{x-4},
$$

then taking logs gives

$$
\ln y=3\ln(x^2+1)+\frac12\ln(x-4).
$$

Differentiate both sides:

$$
\frac{1}{y}\frac{dy}{dx}
=3\cdot\frac{2x}{x^2+1}+\frac12\cdot\frac{1}{x-4}.
$$

Then multiply by $$y$$:

$$
\frac{dy}{dx}
=(x^2+1)^3\sqrt{x-4}
\left(\frac{6x}{x^2+1}+\frac{1}{2(x-4)}\right).
$$

:::warning
Logarithmic differentiation does not remove the chain rule. It reorganizes the expression so the chain rule is easier to apply.
:::

Logarithmic differentiation is a strategy, not a new derivative rule. It works because logarithms turn complicated multiplication, division, and powers into simpler operations:

$$
\ln(ab)=\ln a+\ln b,
$$

$$
\ln\left(\frac{a}{b}\right)=\ln a-\ln b,
$$

$$
\ln(a^r)=r\ln a.
$$

This is especially helpful when a function has many factors or when a variable appears in both the base and the exponent.

For a variable power $$u(x)^{v(x)}$$ with $$u(x)>0$$, logarithmic differentiation turns the exponent into a factor:

$$
\ln y=v(x)\ln(u(x)).
$$

Differentiating gives

$$
\frac{y'}{y}
=
v'(x)\ln(u(x))
+v(x)\frac{u'(x)}{u(x)}.
$$

This contains both the derivative of the exponent and the derivative of the base. Treating $$v(x)$$ as a constant would miss the first term, and treating $$u(x)$$ as a constant would miss the second term.

After differentiating, remember that differentiating $$\ln y$$ gives

$$
\frac{1}{y}\frac{dy}{dx},
$$

so the final derivative usually comes from multiplying by $$y$$, where you resubstitute the original function (if $$y=f(x)$$).

<div class="theorem-box">

**Example.** Use logarithmic differentiation to find $$\frac{dy}{dx}$$ for $$y=x^x$$ (with $$x>0$$).

The variable appears in both the base and the exponent, so take the natural logarithm of both sides:

$$
\ln y=\ln\left(x^x\right)=x\ln x.
$$

Differentiate both sides with respect to $$x$$. The left side uses the chain rule, and the right side uses the product rule:

$$
\frac{1}{y}\frac{dy}{dx}=\ln x+x\cdot\frac{1}{x}=\ln x+1.
$$

Multiply both sides by $$y$$ and substitute $$y=x^x$$:

$$
\frac{dy}{dx}=x^x(\ln x+1).
$$

</div>

<div class="theorem-box">

**Example.** Use logarithmic differentiation to find $$dy/dx$$ for

$$
y=\frac{(x^2+1)^{\sin x}}{x^3\sqrt{x-1}},
\qquad x>1.
$$

Take the natural logarithm and expand using log laws:

$$
\ln y
=
\sin x\ln(x^2+1)
-3\ln x
-\frac12\ln(x-1).
$$

Differentiate both sides. The first term requires the product rule:

$$
\frac1y\frac{dy}{dx}
=
\cos x\ln(x^2+1)
+\frac{2x\sin x}{x^2+1}
-\frac3x
-\frac1{2(x-1)}.
$$

Multiply by $$y$$ and substitute the original expression:

$$
\frac{dy}{dx}
=
\frac{(x^2+1)^{\sin x}}{x^3\sqrt{x-1}}
\left(
\cos x\ln(x^2+1)
+\frac{2x\sin x}{x^2+1}
-\frac3x
-\frac1{2(x-1)}
\right).
$$

</div>

<div class="theorem-box">

**Example.** Let $$r$$ be any real number and let $$y=x^r.$$ Prove the power rule (ignore domain restrictions).

Apply $$\ln$$ to both sides:

$$
\ln y=r\ln x.
$$

Differentiate implicitly:

$$
\frac1y\frac{dy}{dx}=\frac rx.
$$

Multiply by $$y=x^r$$:

$$
\frac{dy}{dx}
=
x^r\frac rx
=
rx^{r-1}.
$$

Thus the power rule

$$
\frac{d}{dx}(x^r)=rx^{r-1}
$$

holds for every real $$r$$ on $$x>0$$. Integer powers extend to every real input where the expression is defined, while rational powers may require additional domain restrictions.

</div>

---

## Higher derivatives

The second derivative $$f''(x)$$ measures the rate of change of the first derivative.

The second derivative has many useful interpretations:

- concavity (whether a graph is opening up or down) in pure math
- acceleration when $$f$$ is position or angular frequency when $$f$$ is potential in physics

You may also see $$f^{(n)}(x)$$ for the $$n$$th derivative. Basically, higher order derivatives just means take the derivative of a function $$n$$ times.

### Alternate notation for higher-order derivatives

Higher derivatives have several common notations. If $$y=f(x)$$, then:

| Order | Prime notation | Leibniz notation | Function notation |
|---|---|---|---|
| First | $$y'$$ | $$\frac{dy}{dx}$$ | $$f'(x)$$ |
| Second | $$y''$$ | $$\frac{d^2y}{dx^2}$$ | $$f''(x)$$ |
| Third | $$y'''$$ | $$\frac{d^3y}{dx^3}$$ | $$f'''(x)$$ |
| $$n$$th | $$y^{(n)}$$ | $$\frac{d^ny}{dx^n}$$ | $$f^{(n)}(x)$$ |

The notation $$\frac{d^2y}{dx^2}$$ means "differentiate $$y$$ with respect to $$x$$ twice." It does not mean a fraction where $$dx$$ is squared in the usual algebraic sense.

Higher-derivative problems are usually pattern problems rather than endurance problems. Depending on the function, the useful structure may be a repeating derivative cycle, a generalized product rule, or another round of implicit differentiation.

For a product, the $$n$$th derivative can be organized with the generalized product rule:

$$
\frac{d^n}{dx^n}[u(x)v(x)]
=
\sum_{k=0}^{n}\binom{n}{k}u^{(k)}(x)v^{(n-k)}(x).
$$

This is also called Leibniz's rule. It is especially efficient when one factor becomes zero after only a few derivatives.

<div class="theorem-box">

**Example.** Let $$f(x)=\sin(3x)$$. Find $$f^{(2025)}(0)$$ without listing all $$2025$$ derivatives.

Each differentiation contributes a factor of $$3$$ and advances sine by one quarter-cycle:

$$
f^{(n)}(x)
=
3^n\sin\left(3x+\frac{n\pi}{2}\right).
$$

Since

$$
2025=4(506)+1,
$$

the derivative has the same trig position as the first derivative. Therefore,

$$
f^{(2025)}(0)
=
3^{2025}\sin\left(\frac{2025\pi}{2}\right)
=
3^{2025}.
$$

</div>

<div class="theorem-box">

**Example.** Let $$f(x)=x^2e^x$$. Find $$f^{(12)}(0)$$ without differentiating twelve times one line at a time.

In Leibniz's rule, derivatives of $$x^2$$ vanish after the second derivative. Only three terms remain:

$$
f^{(n)}(x)
=
\binom n0x^2e^x
+\binom n1(2x)e^x
+\binom n2(2)e^x.
$$

Since every derivative of $$e^x$$ is still $$e^x$$,

$$
f^{(n)}(x)
=
e^x\left[x^2+2nx+n(n-1)\right].
$$

At $$x=0$$,

$$
f^{(n)}(0)=n(n-1).
$$

Thus

$$
f^{(12)}(0)=12(11)=132.
$$

</div>

<div class="theorem-box">

**Example.** The curve

$$
x^2+xy+y^2=7
$$

passes through $$(1,2)$$. Find $$d^2y/dx^2$$ at that point.

Differentiate once:

$$
2x+x\frac{dy}{dx}+y+2y\frac{dy}{dx}=0.
$$

Solve for the first derivative:

$$
\frac{dy}{dx}
=
-\frac{2x+y}{x+2y}.
$$

At $$(1,2)$$,

$$
\frac{dy}{dx}=-\frac45.
$$

Differentiate the equation

$$
2x+xy'+y+2yy'=0
$$

again:

$$
2+2y'+x y''+2(y')^2+2y y''=0.
$$

Collect the second-derivative terms:

$$
(x+2y)y''
=
-2-2y'-2(y')^2.
$$

Substitute $$x=1$$, $$y=2$$, and $$y'=-4/5$$:

$$
y''
=
\frac{-2+8/5-32/25}{5}
=
-\frac{42}{125}.
$$

</div>

---

## Tips for the exam

This unit is about recognizing when the derivative is hidden inside another relationship.

- Chain rule problems hide a changing input inside an outer function.
- Implicit differentiation hides $$y$$ as a function of $$x$$.
- Inverse-function problems hide the slope relationship between a function and its inverse.
- Related rates hide time dependence inside geometry or context.

:::checklist
1. Identify the outer and inner functions before applying the chain rule.
2. In implicit equations, attach $$dy/dx$$ to every differentiated $$y$$ term.
3. In inverse-function questions, match the input/output pair correctly: if $$f(a)=b$$, then $$(f^{-1})'(b)=1/f'(a)$$.
4. In related rates, do not substitute variable values until after differentiating with respect to time.
:::

:::exam{topic="Composite and implicit derivatives"}
AP often mixes rules. A single derivative might require product rule, chain rule, and implicit differentiation in the same line, so write intermediate steps clearly enough that the structure is visible.
:::

Before moving on, make sure you can explain which rule is being used at each step. On AP-style questions, the hardest part is often choosing the rule order, not doing the algebra afterward.

---

:::equations

| Idea | Equation and conditions |
| --- | --- |
| Chain rule | $$\dfrac{d}{dx}f(g(x))=f'(g(x))g'(x)$$ |
| Three-layer chain | $$\dfrac{d}{dx}f(g(h(x)))=f'(g(h(x)))g'(h(x))h'(x)$$ |
| Implicit power | $$\dfrac{d}{dx}(y^n)=ny^{n-1}\dfrac{dy}{dx}$$ |
| Implicit product | $$\dfrac{d}{dx}(xy)=y+x\dfrac{dy}{dx}$$ |
| Inverse-function derivative | $$(f^{-1})'(x)=\dfrac{1}{f'(f^{-1}(x))},\quad f'(f^{-1}(x))\ne0$$ |
| Arcsine derivative | $$\dfrac{d}{dx}\arcsin u=\dfrac{u'}{\sqrt{1-u^2}},\quad \lvert u\rvert<1$$ |
| Arccosine derivative | $$\dfrac{d}{dx}\arccos u=-\dfrac{u'}{\sqrt{1-u^2}},\quad \lvert u\rvert<1$$ |
| Arctangent derivative | $$\dfrac{d}{dx}\arctan u=\dfrac{u'}{1+u^2}$$ |
| Arcsecant derivative | $$\dfrac{d}{dx}\operatorname{arcsec}u=\dfrac{u'}{\lvert u\rvert\sqrt{u^2-1}},\quad \lvert u\rvert>1$$ |
| Arccosecant derivative | $$\dfrac{d}{dx}\operatorname{arccsc}u=-\dfrac{u'}{\lvert u\rvert\sqrt{u^2-1}},\quad \lvert u\rvert>1$$ |
| Arccotangent derivative | $$\dfrac{d}{dx}\operatorname{arccot}u=-\dfrac{u'}{1+u^2}$$ |
| Variable power | $$\dfrac{d}{dx}[u(x)^{v(x)}]=u^v\left(v'\ln u+v\dfrac{u'}u\right),\quad u>0$$ |
| Real-exponent power rule | $$\dfrac{d}{dx}(x^r)=rx^{r-1},\quad r\in\mathbb R,\ x>0$$ |
| Higher derivatives | $$f^{(n)}(x)=\dfrac{d^nf}{dx^n}$$ |
| Generalized product rule | $$\dfrac{d^n}{dx^n}(uv)=\displaystyle\sum_{k=0}^{n}\binom nk u^{(k)}v^{(n-k)}$$ |
:::

## Practice

::::problem
1. A differentiable function $$f\colon\mathbb R\to\mathbb R$$ has the following values:

   | $$x$$ | $$f(x)$$ | $$f'(x)$$ |
   | --- | --- | --- |
   | $$-1$$ | $$3$$ | $$5$$ |
   | $$1$$ | $$2$$ | $$-2$$ |
   | $$2$$ | $$-1$$ | $$4$$ |

   If $$H(x)=f(f(f(x)))$$, find $$H'(1)$$.

:::solution
The three layers contribute three derivative factors:

$$
H'(x)=f'(f(f(x)))f'(f(x))f'(x).
$$

Follow the inputs through the table before substituting derivative values. Since $$f(1)=2$$ and $$f(f(1))=f(2)=-1$$,

$$
H'(1)=f'(-1)f'(2)f'(1)=5(4)(-2).
$$

Therefore,

$$
\boxed{H'(1)=-40.}
$$

:::
::::

::::problem
2. Find the equation of the tangent line at $$(0,1)$$ to the curve

   $$
   e^{xy}+xy^2+y^3=2.
   $$

:::solution
Differentiate implicitly, applying the product rule inside the exponential and to $$xy^2$$:

$$
e^{xy}(y+xy')+y^2+2xyy'+3y^2y'=0.
$$

At $$(0,1)$$ this becomes

$$
1+1+3y'=0,
\qquad y'=-\frac23.
$$

Using the point $$(0,1)$$, the tangent line is

$$
\boxed{y=1-\frac23x.}
$$

:::
::::

::::problem
3. The curve

   $$
   y^2+xy-2x^2=x^3
   $$

   has more than one twice-differentiable branch through the origin. Find every possible tangent line there.

:::solution
Differentiate once:

$$
2yy'+y+xy'-4x=3x^2.
$$

Substituting the origin gives only $$0=0$$, so this equation does not determine the slope. Differentiate again before substituting:

$$
2(y')^2+2yy''+2y'+xy''-4=6x.
$$

Let $$m=y'(0)$$. At the origin,

$$
2m^2+2m-4=0,
\qquad (m+2)(m-1)=0.
$$

Both slopes actually occur. The two smooth branches near $$0$$ are

$$
y=\frac{x}{2}\left(-1\pm\sqrt{9+4x}\right),
$$

whose derivatives at $$0$$ are $$1$$ and $$-2$$. Thus the tangent lines are

$$
\boxed{y=x\quad\text{and}\quad y=-2x.}
$$

:::
::::

::::problem
4. Let $$g=f^{-1}$$, where

   $$
   f(x)=x+\ln x,
   \qquad x>0.
   $$

   Find $$g'(2+\ln2)$$ exactly.

:::solution
Match the inverse input to an output of $$f$$:

$$
f(2)=2+\ln2,
\qquad g(2+\ln2)=2.
$$

Since $$f'(x)=1+1/x>0$$ on $$x>0$$, the inverse derivative formula applies. Therefore,

$$
g'(2+\ln2)=\frac{1}{f'(2)}=\frac{1}{1+1/2}.
$$

Thus

$$
\boxed{g'(2+\ln2)=\frac23.}
$$

:::
::::

::::problem
5. A twice-continuously-differentiable function $$f$$ has a local inverse $$g$$ near $$f(1)=3$$ and satisfies

   $$
   f'(1)=2,
   \qquad f''(1)=-4.
   $$

   If $$H(x)=g(3+\ln x)$$ for $$x$$ near $$1$$, find $$H''(1)$$.

:::solution
Because $$g(3)=1$$, the first inverse derivative is

$$
g'(3)=\frac{1}{f'(1)}=\frac12.
$$

To obtain the second derivative, differentiate $$f(g(u))=u$$ twice:

$$
f'(g(u))g'(u)=1,
$$

$$
f''(g(u))[g'(u)]^2+f'(g(u))g''(u)=0.
$$

At $$u=3$$,

$$
-4\left(\frac12\right)^2+2g''(3)=0,
\qquad g''(3)=\frac12.
$$

Now differentiate the composite function twice:

$$
H'(x)=\frac{g'(3+\ln x)}x,
\qquad
H''(x)=\frac{g''(3+\ln x)-g'(3+\ln x)}{x^2}.
$$

Consequently,

$$
\boxed{H''(1)=\frac12-\frac12=0.}
$$

:::
::::

::::problem
6. Using the principal inverse secant, let

   $$
   F(x)=\operatorname{arcsec}\left(-x^2-2\right).
   $$

   Find $$F'(1)$$ exactly.

:::solution
Let $$u=-x^2-2$$. The input always satisfies $$u\le-2$$, so the inverse-secant derivative is defined. Keep the absolute value in its denominator:

$$
F'(x)=\frac{-2x}{\lvert-x^2-2\rvert\sqrt{(-x^2-2)^2-1}}.
$$

At $$x=1$$, the inside function is $$-3$$, but its absolute value is $$3$$. Hence

$$
F'(1)=\frac{-2}{3\sqrt8}.
$$

Simplifying gives

$$
\boxed{F'(1)=-\frac{\sqrt2}{6}.}
$$

:::
::::

::::problem
7. Let

   $$
   F(x)=\arcsin\left(\frac{2x}{1+x^2}\right),
   $$

   where $$\arcsin$$ takes values in $$[-\pi/2,\pi/2]$$. Determine every real input at which $$F$$ is not differentiable.

:::solution
The input of arcsine is defined and lies in $$[-1,1]$$ for every real $$x$$, since

$$
1-\left(\frac{2x}{1+x^2}\right)^2
=\frac{(1-x^2)^2}{(1+x^2)^2}\ge0.
$$

Away from $$x=\pm1$$, the input lies strictly between $$-1$$ and $$1$$, so the composition is differentiable. The endpoints need a separate check; a zero denominator in the derivative formula alone is not enough to settle them.

Set $$\theta=2\arctan x$$. Then $$-\pi<\theta<\pi$$ and

$$
\sin\theta=\frac{2x}{1+x^2}.
$$

Folding $$\theta$$ into the principal range of arcsine gives

$$
F(x)=
\begin{cases}
-\pi-2\arctan x,&x<-1,\\
2\arctan x,&-1\le x\le1,\\
\pi-2\arctan x,&x>1.
\end{cases}
$$

These expressions agree at the joining points, but their slopes do not:

$$
F'_-(-1)=-1,\qquad F'_+(-1)=1,
$$

$$
F'_-(1)=1,\qquad F'_+(1)=-1.
$$

Therefore the only nondifferentiable inputs are

$$
\boxed{x=-1\quad\text{and}\quad x=1.}
$$

:::
::::

::::problem
8. For

   $$
   y(x)=(1+x^2)^{\arctan x},
   $$

   find $$y'(1)$$ exactly.

:::solution
The base $$1+x^2$$ is positive, so take logarithms:

$$
\ln y=(\arctan x)\ln(1+x^2).
$$

Differentiate using the product and chain rules:

$$
\frac{y'}y
=\frac{\ln(1+x^2)}{1+x^2}
+\frac{2x\arctan x}{1+x^2}.
$$

At $$x=1$$, $$y(1)=2^{\pi/4}$$. Therefore,

$$
\boxed{y'(1)=2^{\pi/4}\left(\frac{\ln2}{2}+\frac\pi4\right).}
$$

:::
::::

::::problem
9. A differentiable positive function $$y(x)$$ satisfies

    $$
    x^{y(x)}=[y(x)]^x
    $$

    near $$x=2$$, with $$y(2)=4$$. Find $$y'(2)$$ exactly.

:::solution
Both bases are positive near the given point, so logarithms turn the two variable powers into products:

$$
y\ln x=x\ln y.
$$

Differentiate implicitly:

$$
y'\ln x+\frac yx=\ln y+\frac xy y'.
$$

Collect the terms containing $$y'$$:

$$
\left(\ln x-\frac xy\right)y'=\ln y-\frac yx.
$$

At $$(2,4)$$ the coefficient of $$y'$$ is $$\ln2-1/2\ne0$$, giving

$$
\boxed{y'(2)=\frac{\ln4-2}{\ln2-1/2}
=\frac{4(\ln2-1)}{2\ln2-1}.}
$$

:::
::::

::::problem
10. Let

    $$
    f(x)=\sin x\sin(2x).
    $$

    Find $$f^{(2026)}(0)$$ exactly.

:::solution
Use the product-to-sum identity before differentiating:

$$
f(x)=\frac12\left(\cos x-\cos(3x)\right).
$$

The derivative cycle gives

$$
\frac{d^n}{dx^n}\cos(kx)
=k^n\cos\left(kx+\frac{n\pi}{2}\right).
$$

Since $$2026=4(506)+2$$, the cosine factor at $$x=0$$ is $$-1$$. Thus

$$
f^{(2026)}(0)=\frac12\left(-1+3^{2026}\right).
$$

Therefore,

$$
\boxed{f^{(2026)}(0)=\frac{3^{2026}-1}{2}.}
$$

:::
::::

::::problem
11. A positive function $$f$$ is three times differentiable near $$0$$ and satisfies

    $$
    f(x)+\ln(f(x))=1+x+x^2,
    \qquad f(0)=1.
    $$

    Find $$f'''(0)$$ exactly.

:::solution
Differentiate the implicit equation using the chain rule:

$$
f'+\frac{f'}f=1+2x,
\qquad
\left(1+\frac1f\right)f'=1+2x.
$$

At $$x=0$$, $$f(0)=1$$, so

$$
2f'(0)=1,
\qquad f'(0)=\frac12.
$$

Differentiate again, remembering that $$1/f$$ also depends on $$x$$:

$$
\left(1+\frac1f\right)f''-\frac{(f')^2}{f^2}=2.
$$

Substituting the known values at $$0$$ gives

$$
2f''(0)-\frac14=2,
\qquad f''(0)=\frac98.
$$

For the third derivative, apply the ordinary product and chain rules to the second-derivative equation:

$$
\left(1+\frac1f\right)f'''
-\frac{f'f''}{f^2}
-\frac{2f'f''}{f^2}
+\frac{2(f')^3}{f^3}=0.
$$

The two middle terms combine. At $$0$$,

$$
2f'''(0)-3\left(\frac12\right)\left(\frac98\right)
+2\left(\frac12\right)^3=0,
$$

so

$$
2f'''(0)=\frac{27}{16}-\frac14=\frac{23}{16}.
$$

Therefore,

$$
\boxed{f'''(0)=\frac{23}{32}.}
$$

:::
::::

::::frq{id="calc-diffcomplex-bonus-moving-mirror"}
12. (Bonus, A moving mirror and the Doppler effect)

    A stationary source at the origin emits light toward a mirror whose position is $$X(t)>0$$. The mirror moves along the same line, with $$\lvert X'(t)\rvert<c$$, where $$c$$ is the constant speed of light on both the outgoing and returning paths. Reflection is instantaneous.

    A pulse emitted at time $$t_e$$ reflects at time $$s$$ and returns to the source at time $$t_r$$. Let $$v=X'(s)$$, positive when the mirror is moving away from the source. A steady emitted frequency $$f_0$$ is received with instantaneous frequency

    $$
    f_{\mathrm{rec}}=f_0\frac{dt_e}{dt_r}.
    $$

    Express $$f_{\mathrm{rec}}/f_0$$ entirely in terms of $$v$$ and $$c$$.

:::solution
The mirror must be evaluated at the time the pulse reaches it, not the time the pulse was emitted. On the outgoing path, the pulse travels distance $$c(s-t_e)$$, so

$$
c(s-t_e)=X(s).
$$

Regard the reflection time $$s$$ as a function of the emission time $$t_e$$. Differentiate the equation with respect to $$t_e$$:

$$
c\left(\frac{ds}{dt_e}-1\right)
=X'(s)\frac{ds}{dt_e}.
$$

Using $$v=X'(s)$$ gives

$$
(c-v)\frac{ds}{dt_e}=c,
\qquad
\frac{ds}{dt_e}=\frac{c}{c-v}.
$$

After reflection, the pulse is already at position $$X(s)$$. Its return travel time is $$X(s)/c$$, so

$$
t_r=s+\frac{X(s)}c.
$$

Differentiate this second relation:

$$
\frac{dt_r}{dt_e}
=\left(1+\frac vc\right)\frac{ds}{dt_e}
=\left(1+\frac vc\right)\frac{c}{c-v}
=\frac{c+v}{c-v}.
$$

Because $$\lvert v\rvert<c$$, this derivative is positive, so we can take its reciprocal to obtain $$dt_e/dt_r$$. Therefore,

$$
\boxed{\frac{f_{\mathrm{rec}}}{f_0}=\frac{c-v}{c+v}.}
$$

A receding mirror has $$v>0$$ and lowers the received frequency; an approaching mirror has $$v<0$$ and raises it. If $$v=0$$, the ratio is $$1$$, as expected. No constant-velocity assumption was needed: the relevant velocity is the mirror's velocity at reflection.
:::
::::
