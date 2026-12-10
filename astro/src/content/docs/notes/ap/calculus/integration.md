---
title: "Unit 6: Integration and Accumulation of Change"
description: "AP Calculus notes on antiderivatives, definite integrals, Riemann sums, accumulation functions, and the Fundamental Theorem."
sidebar:
  order: 6
---

## Riemann sums

Integration begins with a simple idea: how can we estimate the area under a curve? We can use a technique called Riemann sums. Riemann sum approximates accumulated change by cutting an interval into small pieces and adding rectangle areas, which can approximate the area under a curve.

Suppose we want the signed area under $$f(x)$$ on $$[a,b]$$. Divide the interval into $$n$$ subintervals of equal width

$$
\Delta x = \frac{b-a}{n}.
$$

Choose one sample point $$x_i^*$$ in each subinterval. The rectangle on that subinterval has height $$f(x_i^*)$$ and width $$\Delta x$$, so the total approximation is

$$
\sum_{i=1}^n f(x_i^*)\Delta x.
$$

The sample point determines the type of Riemann sum. There are three types of rectangular Riemann sums: left Riemann sums, right Riemann sums, and midpoint Riemann sums.

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{tikzpicture}
\pgfplotsset{rs/.style={scale only axis, width=5.2cm, height=3.8cm, axis lines=middle,
  xmin=0, xmax=2.2, ymin=0, ymax=4.5, xtick={0,1,2}, ytick={0,2,4},
  grid=both, grid style={gray!15}, xlabel=$x$, ylabel=$f(x)$}}
\begin{axis}[rs, at={(0cm,0cm)}, title={Left}]
\addplot[only marks, mark=*, mark size=1.4pt, orange!85!black] coordinates {(0,0) (0.5,0.25) (1,1) (1.5,2.25)};
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0,0) rectangle (axis cs:0.5,0);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0.5,0) rectangle (axis cs:1,0.25);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1,0) rectangle (axis cs:1.5,1);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1.5,0) rectangle (axis cs:2,2.25);
\addplot[blue, thick, samples=80, domain=0:2] {x^2};
\end{axis}
\begin{axis}[rs, at={(5.9cm,0cm)}, title={Right}]
\addplot[only marks, mark=*, mark size=1.4pt, orange!85!black] coordinates {(0.5,0.25) (1,1) (1.5,2.25) (2,4)};
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0,0) rectangle (axis cs:0.5,0.25);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0.5,0) rectangle (axis cs:1,1);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1,0) rectangle (axis cs:1.5,2.25);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1.5,0) rectangle (axis cs:2,4);
\addplot[blue, thick, samples=80, domain=0:2] {x^2};
\end{axis}
\begin{axis}[rs, at={(11.8cm,0cm)}, title={Midpoint}]
\addplot[only marks, mark=*, mark size=1.4pt, orange!85!black] coordinates {(0.25,0.0625) (0.75,0.5625) (1.25,1.5625) (1.75,3.0625)};
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0,0) rectangle (axis cs:0.5,0.0625);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:0.5,0) rectangle (axis cs:1,0.5625);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1,0) rectangle (axis cs:1.5,1.5625);
\draw[orange!85!black, thick, fill=orange!18] (axis cs:1.5,0) rectangle (axis cs:2,3.0625);
\addplot[blue, thick, samples=80, domain=0:2] {x^2};
\end{axis}
\end{tikzpicture}
```

### Left Riemann sums

In the formulas below, $$a=x_0<x_1<\cdots<x_n=b$$ is the partition. For equal spacing, every width $$x_i-x_{i-1}$$ is $$(b-a)/n$$.

A left Riemann sum uses the left endpoint of each subinterval.

$$
L_n=\sum_{i=1}^{n} f(x_{i-1})(x_i-x_{i-1}).
$$

On an increasing function, left sums usually underestimate because each rectangle uses the smaller height from its interval. For a decreasing function, left sums overestimate instead.

<div class="theorem-box">

**Example.** An inflow rate $$r(t)=2+\sqrt{t+1}$$ liters per minute is measured over $$0\le t\le8$$. Use the partition $$0,1,3,8$$ to estimate the volume added with a left sum, and determine whether it is an upper or lower estimate.

The widths are $$1,2,5$$, so the left sum is

$$
L=1r(0)+2r(1)+5r(3)
=3+2(2+\sqrt2)+5(4)=27+2\sqrt2\ \mathrm L.
$$

The rate increases throughout the interval. Each left height is no greater than the rate elsewhere in its subinterval, so this is a lower estimate. Unequal widths must stay attached to their own heights; there is no single $$\Delta t$$ to factor out.

</div>

### Right Riemann sums

A right Riemann sum uses the right endpoint of each subinterval.

$$
R_n=\sum_{i=1}^{n} f(x_i)(x_i-x_{i-1}).
$$

On an increasing function, right sums usually overestimate because each rectangle uses the larger height from its interval. On a decreasing function, right sums underestimate instead.

<div class="theorem-box">

**Example.** A cooling rate is $$r(t)=6/(t+1)$$ degrees per minute for $$0\le t\le5$$. For the partition $$0,1,2,5$$, use a right sum to estimate the temperature drop. Then use a left sum to bound the exact drop.

The widths are $$1,1,3$$. The right sum is

$$
R=r(1)+r(2)+3r(5)=3+2+3=8.
$$

Because $$r$$ decreases, this underestimates the positive temperature drop. The left sum is

$$
L=r(0)+r(1)+3r(2)=6+3+6=15.
$$

Thus the exact drop lies between $$8$$ and $$15$$ degrees. A rate of cooling has been given as a positive magnitude here; the signed temperature change is negative.

</div>

### Midpoint Riemann sums

A midpoint Riemann sum uses the center of each subinterval.

$$
M_n=\sum_{i=1}^{n} f\left(\frac{x_{i-1}+x_i}{2}\right)(x_i-x_{i-1}).
$$

Midpoint sums often give a better estimate than left or right sums with the same number of intervals because the rectangle height is chosen from the middle.

<div class="theorem-box">

**Example.** Approximate $$\int_0^2 x^2\,dx$$ with a midpoint Riemann sum using $$n=4$$.

The subintervals are $$[0,0.5]$$, $$[0.5,1]$$, $$[1,1.5]$$, and $$[1.5,2]$$. Their midpoints are $$0.25,0.75,1.25,1.75$$. Thus

$$
M_4=0.5\left[f(0.25)+f(0.75)+f(1.25)+f(1.75)\right].
$$

Compute:

$$
M_4=0.5(0.0625+0.5625+1.5625+3.0625)=2.625.
$$

</div>

### Trapezoidal Riemann sums

The trapezoidal rule uses trapezoids instead of rectangles. On each subinterval, connect the two endpoint heights with a straight segment. The area of one trapezoid is

$$
\frac{1}{2}(\text{width})(\text{left height}+\text{right height}).
$$

For an arbitrary partition,

$$
T_n=\sum_{i=1}^n \frac{f(x_{i-1})+f(x_i)}{2}(x_i-x_{i-1}).
$$

For equal spacing $$\Delta x$$,

$$
\int_a^b f(x)\,dx
\approx
\frac{\Delta x}{2}
\left[y_0+2y_1+2y_2+\cdots+2y_{n-1}+y_n\right].
$$

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{tikzpicture}
\begin{axis}[
  axis lines=middle, xmin=0, xmax=2.2, ymin=0, ymax=4.5,
  xtick={0,0.5,1,1.5,2}, ytick={0,1,2,3,4},
  grid=both, grid style={gray!15},
  width=9cm, height=5.2cm,
  xlabel=$x$, ylabel=$f(x)$,
]
\draw[orange!85!black, thick, fill=orange!15] (axis cs:0,0) -- (axis cs:0,0) -- (axis cs:0.5,0.25) -- (axis cs:0.5,0) -- cycle;
\draw[orange!85!black, thick, fill=orange!15] (axis cs:0.5,0) -- (axis cs:0.5,0.25) -- (axis cs:1,1) -- (axis cs:1,0) -- cycle;
\draw[orange!85!black, thick, fill=orange!15] (axis cs:1,0) -- (axis cs:1,1) -- (axis cs:1.5,2.25) -- (axis cs:1.5,0) -- cycle;
\draw[orange!85!black, thick, fill=orange!15] (axis cs:1.5,0) -- (axis cs:1.5,2.25) -- (axis cs:2,4) -- (axis cs:2,0) -- cycle;
\addplot[blue, thick, samples=100, domain=0:2] {x^2};
\addplot[only marks, mark=*, mark size=1.5pt, orange!85!black] coordinates {(0,0) (0.5,0.25) (1,1) (1.5,2.25) (2,4)};
\end{axis}
\end{tikzpicture}
```

<div class="theorem-box">

**Example.** A tank's net inflow rate is sampled at unequal times:

$$
\begin{array}{|c|r|r|r|r|}
\hline
t\ (\mathrm{min}) & 0 & 1 & 3 & 6\\ \hline
r(t)\ (\mathrm{L/min}) & 8 & 5 & -1 & -4\\ \hline
\end{array}
$$

Use trapezoids to estimate the change in volume over six minutes. If the tank starts with $$30$$ liters, estimate its final volume. Assume $$r$$ is concave up and determine the direction of error.

Each interval uses its own width:

$$
T=\frac{1}{2}(8+5)+\frac{2}{2}(5-1)+\frac{3}{2}(-1-4)=3\ \mathrm L.
$$

The final-volume estimate is $$30+3=33\ \mathrm L$$. Negative rates subtract volume. For a concave-up rate, the secant segments lie above the graph, so the trapezoidal sum overestimates the signed change and hence the final volume.

</div>

---

## Definite integrals

A finite Riemann sum approximates signed accumulation and may overestimate, underestimate, or occasionally equal the exact result. However, as the widths shrink to zero, the sums approach the exact signed accumulation if the limit exists. That limit is the definite integral.

<div class="theorem-box">

**Definition.** The definite integral of $$f$$ from $$a$$ to $$b$$ is defined as the limit of Riemann sums:

$$
\int_a^b f(x)\,dx
=
\lim_{n\to\infty}\Delta x\sum_{k=1}^{n}
 f\left(a+k\Delta x\right)
$$

using equal widths and right endpoints (which is assumed for AP), assuming the limit exists. We define $$\Delta x =\frac{b-a}{n}$$. For an integrable function, using different sample points gives the same limit as the largest subinterval width goes to zero. $$f(x)$$ is called the integrand, and $$dx$$ is "integrating with respect to $$x$$". $$a$$ and $$b$$ are the bounds of integration, with $$a$$ being the bottom bound and $$b$$ being the top bound.

</div>

A key property of the definite integral is

$$
\int_a^b f(x)\,dx = -\int_b^a f(x)\,dx.
$$

This is because the definite integral measures **signed area**, meaning the direction of integration matters (assuming we define two positive directions). Reversing the bounds reverses the orientation and therefore changes the sign. With bounds ordered from left to right, positive function values contribute positively and negative function values contribute negatively. Reversing the bounds changes the sign of the whole accumulation.

Now that we know what the definite integral means, how can we translate a sum into an integral? We can start

<div class="theorem-box">

**Example.** Solve out the limit and then express the limit as a definite integral:

$$
\lim_{n\to\infty}\sum_{i=1}^{n}
\frac3n\left[\left(2+\frac{3i}{n}\right)^2-1\right].
$$

// solve out the limit without making it an integral

The width is $$3/n$$, and the right endpoints $$2+3i/n$$ come from a partition of $$[2,5]$$. Thus the integrand is $$x^2-1$$ and the interval is $$[2,5]$$:

$$
\lim_{n\to\infty}\sum_{i=1}^{n}
\frac3n\left[\left(2+\frac{3i}{n}\right)^2-1\right]
=\int_2^5(x^2-1)\,dx.
$$

// write another way to express the sum as an integral

</div>

<div class="theorem-box">

// make an example going from integral to sum

</div>

---

## Antiderivatives and the indefinite integral

<div class="theorem-box">

**Definition.** An antiderivative of $$f$$ is any function $$F$$ such that

$$
F'(x) = f(x).
$$

However, antiderivatives are more commonly known as *indefinite integrals*. Another way to represent the antiderivative is using the integral sign:

$$
F(x) = \int f(x) dx.
$$

</div>

Note that antiderivatives have no bounds. Instead of finding a value, the antiderivative finds a function whose derivative calculates to the original function. For indefinite integrals, you always have to add a **constant of integration** $$+C$$. The $$+C$$ is necessary because derivatives lose constant information. For example,

$$
\frac{d}{dx}(x^2)=2x,
\qquad
\frac{d}{dx}(x^2+5)=2x,
\qquad
\frac{d}{dx}(x^2-11)=2x.
$$

So when reversing the derivative of $$2x$$, all of those possibilities must be included:

$$
\int 2x\,dx=x^2+C.
$$

An **indefinite integral** is a family of functions, $$\int f(x)\,dx=F(x)+C$$. A **definite integral** with fixed bounds is a number, $$\int_a^b f(x)\,dx$$, representing signed accumulation. Any constant cancels in that subtraction, which is why a definite integral has no final $$+C$$. If an integration bound depends on a variable, the definite integral instead defines an accumulation function of that variable.

### Basic antiderivative rules

When evaluating antiderivatives, it is useful to remember our derivative rules. and reverse them, like:

$$
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C,\qquad n\ne -1
$$

$$
\int e^x\,dx=e^x+C
$$

$$
\int a^x\,dx=\frac{a^x}{\ln a}+C,\qquad a>0,\ a\ne1
$$

$$
\int \frac{1}{x}\,dx=\ln\lvert x\rvert+C
$$

$$
\int \cos x\,dx=\sin x+C,\qquad
\int \sin x\,dx=-\cos x+C
$$

Always check an antiderivative by differentiating it back to the integrand.

<div class="theorem-box">

**Example.** Find $$\displaystyle\int\left(\frac{2}{1+x^2}-\frac{3}{\sqrt{1-x^2}}\right)\,dx$$ on $$-1<x<1$$.

Recognize $$1/(1+x^2)$$ as the derivative of $$\arctan x$$ and $$1/\sqrt{1-x^2}$$ as the derivative of $$\arcsin x$$. Integrate each term and combine the constants:

$$
\int\left(\frac{2}{1+x^2}-\frac{3}{\sqrt{1-x^2}}\right)\,dx
=2\arctan x-3\arcsin x+C.
$$

</div>

<div class="theorem-box">

**Example.** For $$x>0$$, a function satisfies $$F'(x)=6x^2-4/\sqrt{x}+3/x$$ and $$F(1)=5$$. Find $$F(x)$$.

Rewrite the integrand using powers and integrate term by term:

$$
F(x)=2x^3-8\sqrt{x}+3\ln x+C.
$$

The initial value gives $$5=2-8+C$$, so $$C=11$$. Therefore

$$
F(x)=2x^3-8\sqrt{x}+3\ln x+11,\qquad x>0.
$$

Differentiating recovers all three terms of $$F'$$, and substituting $$x=1$$ recovers the given value. The domain permits $$\ln x$$ without absolute value.

</div>

---

## The Fundamental Theorem of Calculus

The definite integral is defined as a limiting area process, but computing a limit of Riemann sums every time would be painful. The Fundamental Theorem of Calculus gives the shortcut: if you can find an antiderivative, then a definite integral can be evaluated by subtracting endpoint values.

The theorem also explains why derivatives and integrals are inverse processes. Derivatives measure instantaneous change; integrals add up accumulated change.

<div class="theorem-box">

**Theorem (Fundamental Theorem of Calculus).**  Suppose $$f$$ is continuous on $$[a,b]$$ and $$F'=f$$ there.

**Part 1**: If $$g(x) = \int_a^x f(t)\,dt,$$ then 

$$
g'(x) = f(x).
$$

**Part 2**:

$$
\int_a^b f(x)\,dx = F(b)-F(a).
$$

</div>

<div class="theorem-box">

**Proof (Fundamental Theorem of Calculus).** Let

$$
G(x)=\int_a^x f(t)\,dt.
$$

To find $$G'(x)$$, use the derivative definition:

$$
G'(x)=\lim_{h\to0}\frac{G(x+h)-G(x)}{h}.
$$

Substitute the definition of $$G$$:

$$
G(x+h)-G(x)
=
\int_a^{x+h}f(t)\,dt-\int_a^x f(t)\,dt
=
\int_x^{x+h}f(t)\,dt.
$$

Thus

$$
G'(x)=\lim_{h\to0}\frac{1}{h}\int_x^{x+h}f(t)\,dt.
$$

If $$f$$ is continuous, then on a very small interval from $$x$$ to $$x+h$$, the average value of $$f$$ approaches $$f(x)$$. Therefore

$$
G'(x)=f(x).
$$

Now suppose $$F'(x)=f(x)$$. Since $$G'(x)=f(x)$$ too, the functions $$F$$ and $$G$$ differ only by a constant. Using total change,

$$
\int_a^b f(x)\,dx=G(b)-G(a)=F(b)-F(a).
$$

</div>

The two parts solve different problems. Part 1 constructs an antiderivative directly from accumulation, even when no simple formula for that antiderivative is available. Part 2 then replaces the limiting sum in a definite integral with an endpoint subtraction, meaning you can first find the antiderivative and then apply the bounds of integration.


### Integrals as accumulation functions

A definite integral with a changing endpoint defines a function. If $$r(t)$$ is a signed rate and $$a$$ is the starting time, the net change through time $$x$$ is

$$
A(x)=\int_a^x r(t)\,dt.
$$

The variable $$t$$ runs through the interval while $$x$$ tells us where to stop. The accumulation starts at $$A(a)=0$$, and an initial amount $$Q(a)$$ gives $$Q(x)=Q(a)+A(x)$$. Splitting the integral at $$x$$ also gives

$$
A(x+h)-A(x)=\int_x^{x+h}r(t)\,dt.
$$

That difference measures what was added or removed during the new interval. For instance, if $$r$$ is positive up to noon and negative afterward, the accumulated amount rises until noon, then falls. The Fundamental Theorem of Calculus below turns that observation into a derivative rule.

// add an example problem

### Integrals with variable limits

<div class="theorem-box">

**Theorem (Chain rule form of FTC).** If

$$
G(x) = \int_{u(x)}^{v(x)} f(t)\,dt,
$$

then

$$
G'(x) = f(v(x))v'(x) - f(u(x))u'(x).
$$

This is can be thought of as the chain rule for FTC.

</div>

<div class="theorem-box">

**Proof (Chain rule form of FTC).** Define

$$
A(x)=\int_a^x f(t)\,dt.
$$

By the Fundamental Theorem,

$$
A'(x)=f(x).
$$

If the upper limit is $$v(x)$$, then

$$
\int_a^{v(x)}f(t)\,dt=A(v(x)).
$$

Differentiate using the chain rule:

$$
\frac{d}{dx}A(v(x))=A'(v(x))v'(x)=f(v(x))v'(x).
$$

For a lower limit $$u(x)$$, rewrite

$$
\int_{u(x)}^{v(x)}f(t)\,dt
=
\int_a^{v(x)}f(t)\,dt-\int_a^{u(x)}f(t)\,dt.
$$

Differentiate both pieces:

$$
\frac{d}{dx}\int_{u(x)}^{v(x)}f(t)\,dt
=f(v(x))v'(x)-f(u(x))u'(x).
$$

</div>

<div class="theorem-box">

**Example.** Let $$G(x)=x\displaystyle\int_{x}^{x^2}\cos(t^2)\,dt$$. Find $$G'(x)$$ and $$G'(1)$$.

Write the integral as $$J(x)$$, so the product rule gives $$G'(x)=J(x)+xJ'(x)$$. At the upper bound, $$t=x^2$$ gives $$\cos(t^2)=\cos(x^4)$$ and the bound moves at rate $$2x$$. At the lower bound, $$t=x$$ gives $$\cos(x^2)$$ and the bound moves at rate $$1$$. Subtract that contribution because increasing the lower bound removes a slice of the interval:

$$
G'(x)=\int_x^{x^2}\cos(t^2)\,dt
+x\left[2x\cos(x^4)-\cos(x^2)\right].
$$

At $$x=1$$, the integral has equal bounds and is zero. Thus $$G'(1)=\cos1$$. An elementary antiderivative of $$\cos(t^2)$$ is unnecessary because the requested quantity is a derivative of accumulation.

</div>

<div class="theorem-box">

**Example.** For positive $$x$$, define

$$
H(x)=\int_{\ln x}^{x^2}e^{-t^2}\,dt.
$$

Find $$H'(x)$$ and the slope at $$x=1$$.

Split the integral into $$\int_0^{x^2}e^{-t^2}\,dt-\int_0^{\ln x}e^{-t^2}\,dt$$. Each piece has a fixed starting point, so FTC evaluates the integrand at its moving endpoint. The chain rule then multiplies by $$2x$$ for the first piece and $$1/x$$ for the second:

$$
H'(x)=2xe^{-x^4}-\frac{e^{-(\ln x)^2}}x.
$$

At one,

$$
H'(1)=\frac2e-1.
$$

The integrand has no elementary antiderivative (meaning it can't be expressed only in terms of functions like $$\sin$$, $$e^x$$, etc.), but that does not obstruct differentiation of this accumulation function.

</div>

---

## Integration strategies

Sometimes, integrating isn't always just applying nice "reverse derivative" rules. In this section, we will introduce several integration strategies that can be used to solve more complex integrals.

### U-substitution

If part of the integrand is the derivative of another part, let

$$
u = g(x), \qquad du = g'(x)\,dx.
$$

Then

$$
\int f(g(x))g'(x)\,dx = \int f(u)\,du.
$$

<div class="theorem-box">

**Example.** Compute $$\displaystyle\int\frac{x^3}{\sqrt{1+x^2}}\,dx$$.

Choose $$u=1+x^2$$ so $$du=2x\,dx$$. Save one factor of $$x$$ for the differential and rewrite the leftover $$x^2$$ as $$u-1$$:

$$
\begin{aligned}
\int\frac{x^3}{\sqrt{1+x^2}}\,dx
 &=\frac12\int (u-1)u^{-1/2}\,du\\
 &=\frac13u^{3/2}-u^{1/2}+C\\
 &=\frac13(1+x^2)^{3/2}-\sqrt{1+x^2}+C.
\end{aligned}
$$

</div>

<div class="theorem-box">

**Example.** Compute $$\displaystyle\int x^2\sqrt{x-1}\,dx$$ for $$x>1$$.

Let $$u=x-1$$. Then $$dx=du$$ and $$x^2=(u+1)^2$$, so everything can be written as a power of $$u$$:

$$
\begin{aligned}
\int x^2\sqrt{x-1}\,dx
 &=\int (u^{5/2}+2u^{3/2}+u^{1/2})\,du\\
 &=\frac27(x-1)^{7/2}+\frac45(x-1)^{5/2}
   +\frac23(x-1)^{3/2}+C.
\end{aligned}
$$

</div>

For definite integrals, there are two clean options:

- change the bounds into $$u$$-bounds and never return to $$x$$,
- or find an antiderivative in terms of $$x$$ and use the original bounds.

Changing the bounds often keeps the work cleaner.

<div class="theorem-box">

**Example.** Evaluate $$\displaystyle\int_0^1\frac{xe^{x^2}}{(1+e^{x^2})^2}\,dx$$.

Let $$u=1+e^{x^2}$$. Its derivative contains both factors of the numerator: $$du=2xe^{x^2}\,dx$$. The bounds $$0$$ and $$1$$ become $$2$$ and $$1+e$$. Therefore,

$$
\int_0^1\frac{xe^{x^2}}{(1+e^{x^2})^2}\,dx
=\frac12\int_2^{1+e}u^{-2}\,du
=\frac14-\frac{1}{2(1+e)}.
$$

</div>

### Roots, long division, and completing the square

Before using a heavier technique, simplify the integrand:

- Roots may become powers, such as $$\sqrt{x}=x^{1/2}$$.
- Improper rational functions should use polynomial long division first.
- Quadratic denominators may need completing the square.

After simplifying, look at what remains in the denominator:

- A factor $$g'(x)/g(x)$$ integrates to $$\ln\lvert g(x)\rvert+C$$ wherever $$g(x)\ne0$$. Long division often leaves a proper fraction with this form.
- A completed square of the form $$u^2+a^2$$ with a constant numerator after substitution points to $$a^{-1}\arctan(u/a)$$ for $$a>0$$. Equivalently, use $$-a^{-1}\operatorname{arccot}(u/a)$$ with the branch in $$(0,\pi)$$. If the numerator has a linear part, split off the derivative of the denominator first to catch the logarithm.
- Rewriting a square root as a power can expose $$1/\sqrt{a^2-u^2}$$ for $$\lvert u\rvert<a$$. Its primitive is $$\arcsin(u/a)$$ or $$-\arccos(u/a)$$. If the numerator instead matches the derivative of the expression under the root, try ordinary substitution before using an inverse trig rule.

<div class="theorem-box">

**Example.** Compute

$$
\int \frac{x^2+1}{x+1}\,dx.
$$

The numerator degree is larger than the denominator degree, so divide:

$$
\frac{x^2+1}{x+1}=x-1+\frac{2}{x+1}.
$$

Now integrate term by term:

$$
\int \frac{x^2+1}{x+1}\,dx
=
\int\left(x-1+\frac{2}{x+1}\right)\,dx.
$$

Therefore

$$
\int \frac{x^2+1}{x+1}\,dx
=
\frac{x^2}{2}-x+2\ln\lvert x+1\rvert+C.
$$

</div>

<div class="theorem-box">

**Example.** Compute

$$
\int \frac{1}{x^2+4x+8}\,dx.
$$

Complete the square in the denominator:

$$
x^2+4x+8=(x+2)^2+4.
$$

So

$$
\int \frac{1}{x^2+4x+8}\,dx
=
\int \frac{1}{(x+2)^2+2^2}\,dx.
$$

Use the inverse tangent pattern:

$$
\int \frac{1}{u^2+a^2}\,du=\frac{1}{a}\arctan\left(\frac{u}{a}\right)+C.
$$

With $$u=x+2$$ and $$a=2$$,

$$
\int \frac{1}{x^2+4x+8}\,dx
=
\frac12\arctan\left(\frac{x+2}{2}\right)+C.
$$

</div>

### Trig powers and identities

Integrals involving powers of sine and cosine usually depend on whether one power is odd.

:::strategy
- If the sine power is odd, save one $$\sin x$$ and convert the rest using $$\sin^2x=1-\cos^2x$$.
- If the cosine power is odd, save one $$\cos x$$ and convert the rest using $$\cos^2x=1-\sin^2x$$.
- If both powers are even, use power-reduction identities (if you need a reminder to what they are, check out [Unit 8/9](/notes/ap/precalc/graphanalyticaltrig/) of AP Precalculus.)
- Always remember to use trig rules to simplify if possible
- When dealing with symmetric bounds for definite integral, always remember to check for even/oddness!
:::

<div class="theorem-box">

**Example.** Compute

$$
\int \sin^3 x\cos^2 x\,dx.
$$

We can factor out a $$\sin^2x$$ term:

$$
\sin^3x=\sin^2x\sin x.
$$

Use $$\sin^2x=1-\cos^2x$$:

$$
\int \sin^3x\cos^2x\,dx
=
\int (1-\cos^2x)\cos^2x\sin x\,dx.
$$

Let

$$
u=\cos x,
\qquad
du=-\sin x\,dx.
$$

Then

$$
\int (1-\cos^2x)\cos^2x\sin x\,dx
=
-\int (1-u^2)u^2\,du.
$$

Integrate:

$$
-\int (u^2-u^4)\,du
=-\frac{u^3}{3}+\frac{u^5}{5}+C.
$$

Substitute back:

$$
\int \sin^3x\cos^2x\,dx
=-\frac{\cos^3x}{3}+\frac{\cos^5x}{5}+C.
$$

</div>

<div class="theorem-box">

**Example.** Evaluate $$\displaystyle\int_0^{\pi/2}\sin^4x\cos^4x\,dx$$.

Both powers are even. Pair the sine and cosine first so there is only one power to reduce:

$$
\sin^4x\cos^4x=\frac{1}{16}\sin^4(2x)
=\frac{3-4\cos4x+\cos8x}{128}.
$$

The last step uses $$\sin^2(2x)=(1-\cos4x)/2$$, then $$\cos^2(4x)=(1+\cos8x)/2$$. Both cosine terms integrate to zero over the interval, leaving $$3\pi/256$$.

</div>

### Trig substitution

Trig substitution is useful when radicals contain expressions matching Pythagorean identities.

$$
\begin{array}{c|c|c}
\text{Radical} & \text{Substitution} & \text{Identity}\\ \hline
\sqrt{a^2-x^2} & x=a\sin\theta & 1-\sin^2\theta=\cos^2\theta\\
\sqrt{a^2+x^2} & x=a\tan\theta & 1+\tan^2\theta=\sec^2\theta\\
\sqrt{x^2-a^2} & x=a\sec\theta & \sec^2\theta-1=\tan^2\theta
\end{array}
$$

Check for a direct inverse-trig pattern or an ordinary substitution first. Trig substitution is useful when a quadratic radical remains and replacing the variable with a trig function actually simplifies the integral. It is an additional technique beyond the core substitution examples.

<div class="theorem-box">

**Example.** Evaluate $$\displaystyle\int\frac{dx}{(x^2+4x+8)^{3/2}}$$.

Complete the square to get $$(x+2)^2+4$$. Set $$x+2=2\tan\theta$$ with $$-\pi/2<\theta<\pi/2$$. On that interval $$\sec\theta>0$$, so the denominator becomes $$8\sec^3\theta$$ and $$dx=2\sec^2\theta\,d\theta$$:

$$
\int\frac{dx}{(x^2+4x+8)^{3/2}}
=\frac14\int\cos\theta\,d\theta=\frac14\sin\theta+C.
$$

Since $$\tan\theta=(x+2)/2$$, we have $$\sin\theta=(x+2)/\sqrt{x^2+4x+8}$$. The integral is therefore $$\dfrac{x+2}{4\sqrt{x^2+4x+8}}+C$$.

</div>

<div class="theorem-box">

**Example.** Compute $$\displaystyle\int\frac{\sqrt{x^2-9}}{x}\,dx$$ for $$x>3$$.

Use $$x=3\sec\theta$$ with $$0<\theta<\pi/2$$. Then $$dx=3\sec\theta\tan\theta\,d\theta$$ and $$\sqrt{x^2-9}=3\tan\theta$$. The secant cancels:

$$
\int\frac{\sqrt{x^2-9}}{x}\,dx
=3\int\tan^2\theta\,d\theta
=3(\tan\theta-\theta)+C.
$$

Here $$3\tan\theta=\sqrt{x^2-9}$$ and $$\theta=\arccos(3/x)$$, giving $$\sqrt{x^2-9}-3\arccos(3/x)+C$$.

</div>

### Integration by parts (BC-only)

The product rule says $$(uv)'=u'v+uv'$$. Integrating both sides gives $$uv=\int v\,du+\int u\,dv$$, up to an additive constant. Move the first integral on the right to the left to get

$$
\int u\,dv=uv-\int v\,du.
$$

It is useful for products such as polynomial times exponential, polynomial times trig, or logarithmic functions. When solving we first start out by choosing a $$u$$ and a $$dv$$ to find $$du$$ and $$v$$ to apply IBP. Note that you can use IBP more than once.

:::tip
When choosing the value of $$u$$, a common priority list is **L**ogarithmic, **I**nverse trig, **A**lgebraic, **T**rig, **E**xponential (**LIATE**). These functions are listed from hardest to easiest to integrate (approximately).
:::

For example, in

$$
\int x e^x\,dx,
$$

choose $$u=x$$ and $$dv=e^x\,dx$$. Then $$du=dx$$ and $$v=e^x$$, so

$$
\int x e^x\,dx=xe^x-\int e^x\,dx=xe^x-e^x+C.
$$

<div class="theorem-box">

**Example.** Compute $$\displaystyle\int x^2\cos x\,dx$$.

Start with $$u=x^2$$ and $$dv=\cos x\,dx$$. Then $$du=2x\,dx$$ and $$v=\sin x$$, so

$$
\int x^2\cos x\,dx=x^2\sin x-2\int x\sin x\,dx.
$$

For the remaining integral, take $$u=x$$ and $$dv=\sin x\,dx$$, giving $$du=dx$$ and $$v=-\cos x$$:

$$
\int x\sin x\,dx=-x\cos x+\int\cos x\,dx=-x\cos x+\sin x+C.
$$

Substitute that result into the first line to get $$x^2\sin x+2x\cos x-2\sin x+C$$.

</div>

<div class="theorem-box">

**Example.** Find $$\displaystyle\int\ln x\,dx$$ for $$x>0$$.

Treat the integrand as $$1\cdot\ln x$$. Choose $$u=\ln x$$ and $$dv=dx$$, so $$du=dx/x$$ and $$v=x$$. Then

$$
\int\ln x\,dx=x\ln x-\int 1\,dx=x\ln x-x+C.
$$

</div>

Sometimes repeated integration by parts brings back the original integral. For instance, starting with $$u=\sin x$$ and $$dv=e^x\,dx$$ cycles through cosine and back to sine. If the same integral returns with a coefficient, collect it algebraically. Using a fixed lower bound avoids tracking arbitrary constants on both sides. If the integral neither gets simpler nor returns in a usable equation, try a different choice of $$u$$ and $$dv$$ or another method.

### Tabular method for integration by parts

The tabular method is a faster way to organize repeated integration by parts when one factor eventually differentiates to $$0$$, such as a polynomial.

It is best for integrals of the form

$$
\int (\text{polynomial})(\text{easy-to-integrate function})\,dx.
$$

Make two columns:

1. differentiate the polynomial until it becomes $$0$$,
2. integrate the other factor the same number of times.

Then multiply along the diagonals and alternate signs $$+,-,+,-,\dots$$. This is the same integration by parts formula repeated several times, just organized in a table.

<div class="theorem-box">

**Example.** Use the tabular method to compute

$$
\int x^2e^x\,dx.
$$

Differentiate $$x^2$$ repeatedly and integrate $$e^x$$ repeatedly:

$$
\begin{array}{c|rcl}
\text{sign} & D && I\\ \hline
+ & x^2 && e^x\\
  && \searrow &\\
- & 2x && e^x\\
  && \searrow &\\
+ & 2 && e^x\\
  && \searrow &\\
  & 0 && e^x
\end{array}
$$

Multiply diagonally with alternating signs:

$$
\int x^2e^x\,dx
=
x^2e^x-2xe^x+2e^x+C.
$$

Factor if desired:

$$
\int x^2e^x\,dx=e^x(x^2-2x+2)+C.
$$

</div>

### Partial fractions (BC-only)

Partial fractions break a rational function into simpler rational pieces. Before using them, make sure the numerator degree is smaller than the denominator degree. If not, divide first.

For a denominator like

$$
(x-a)(x-b),
$$

write

$$
\frac{P(x)}{(x-a)(x-b)}
=\frac{A}{x-a}+\frac{B}{x-b}.
$$

Then solve for the constants and integrate each term. For more details, you can look at [Unit 13](/notes/ap/precalc/addtopics/) of AP Precalculus for a reminder of how to solve partial fractions.

<div class="theorem-box">

**Example.** Compute

$$
\int \frac{5x+1}{x^2-x-2}\,dx.
$$

Factor the denominator:

$$
x^2-x-2=(x-2)(x+1).
$$

Set up partial fractions:

$$
\frac{5x+1}{(x-2)(x+1)}
=
\frac{A}{x-2}+\frac{B}{x+1}.
$$

Multiply through by $$(x-2)(x+1)$$:

$$
5x+1=A(x+1)+B(x-2).
$$

Use convenient values. If $$x=2$$, then

$$
11=3A
\quad\Longrightarrow\quad
A=\frac{11}{3}.
$$

If $$x=-1$$, then

$$
-4=-3B
\quad\Longrightarrow\quad
B=\frac{4}{3}.
$$

Therefore

$$
\int \frac{5x+1}{x^2-x-2}\,dx
=
\int\left(\frac{11/3}{x-2}+\frac{4/3}{x+1}\right)\,dx.
$$

So

$$
\int \frac{5x+1}{x^2-x-2}\,dx
=
\frac{11}{3}\ln\lvert x-2\rvert+\frac{4}{3}\ln\lvert x+1\rvert+C.
$$

</div>

<div class="theorem-box">

**Example.** Integrate $$\displaystyle\frac{6x^2-6x+4}{(x-1)^2(x^2+1)}$$ on an interval avoiding $$x=1$$.

The repeated linear factor needs two fractions, and the irreducible quadratic needs a linear numerator. Write the decomposition as

$$
\frac{A}{x-1}+\frac{B}{(x-1)^2}+\frac{Cx+D}{x^2+1}.
$$

Clearing denominators gives

$$
6x^2-6x+4=A(x-1)(x^2+1)+B(x^2+1)+(Cx+D)(x-1)^2.
$$

At $$x=1$$, this yields $$B=2$$. Matching the cubic, quadratic, and constant coefficients gives $$A+C=0$$, $$-A+B-2C+D=6$$, and $$-A+B+D=4$$. Hence $$A=1$$, $$C=-1$$, and $$D=3$$. The linear coefficient then agrees as well. Integrate the four terms:

$$
\ln\lvert x-1\rvert-\frac{2}{x-1}-\frac12\ln(x^2+1)+3\arctan x+C_0.
$$

</div>

## Solving definite integrals

When solving definite integrals, we have two options: find the antiderivative or use other methods to solve

### Definite integral properties and bounds

Since definite integrals are linear, and adjacent intervals can be combined:

$$
\int_a^b(\alpha f+\beta g)\,dx
=\alpha\int_a^b f\,dx+\beta\int_a^b g\,dx,
\qquad
\int_a^c f\,dx=\int_a^b f\,dx+\int_b^c f\,dx.
$$

Here **linear** means that integration preserves addition and constant multiples. Integrating $$\alpha f+\beta g$$ gives the same result as integrating $$f$$ and $$g$$ separately, scaling by the constants $$\alpha,\beta$$, and adding. This describes the operation of integration, not the shape of the integrand: $$f$$ and $$g$$ can be curved functions.

These identities hold for integrable functions, including functions with jump discontinuities. Splitting an interval at a discontinuity can simplify the calculation. If the function becomes unbounded, use the improper-integral limits introduced below and check convergence first. The identities also work with reversed bounds, provided the signs are retained.

If $$m\le f(x)\le M$$ throughout $$[a,b]$$ with $$a<b$$, integrating the inequalities gives

$$
m(b-a)\le\int_a^b f(x)\,dx\le M(b-a).
$$

This bounds an accumulation by two rectangle areas. It also provides a useful plausibility check: a positive rate that never exceeds five units per hour cannot add thirty units over four hours.

For integrable functions on ordered bounds $$a<b$$, the remaining basic rules are:

- **Equal bounds and reversal.** $$\int_a^a f(x)\,dx=0$$ and $$\int_b^a f(x)\,dx=-\int_a^b f(x)\,dx$$.
- **Constants.** $$\int_a^b c\,dx=c(b-a)$$.
- **Comparison.** If $$f(x)\le g(x)$$ throughout the interval, then $$\int_a^b f(x)\,dx\le\int_a^b g(x)\,dx$$. Apply this to the constant zero function to determine the sign of the integral of a nonnegative or nonpositive function.
- **Absolute value bound.** From $$-\lvert f\rvert\le f\le\lvert f\rvert$$, comparison gives $$\left\lvert\int_a^b f(x)\,dx\right\rvert\le\int_a^b\lvert f(x)\rvert\,dx$$.

### Using geometry to solve integrals

If the graph is made of familiar shapes, split at corners, endpoints of arcs, and crossings of the axis. Compute the area of each piece and count pieces below the axis as negative. A semicircle of radius $$r$$ contributes an area of magnitude $$\pi r^2/2$$. For total area, add the magnitudes of the pieces.

<div class="theorem-box">

**Example.** Let $$f(x)=\sqrt{4-x^2}$$ for $$-2\le x\le2$$ and $$f(x)=2-x$$ for $$2<x\le5$$. Find $$\int_{-2}^5 f(x)\,dx$$ and the total area between the graph and the axis.

From $$-2$$ to $$2$$ the graph is an upper semicircle of radius $$2$$, so its area is $$2\pi$$. From $$2$$ to $$5$$ the graph forms a triangle below the axis with base and height both equal to $$3$$. The signed integral is $$2\pi-9/2$$, while the total area is $$2\pi+9/2$$.

</div>


### Integrals of odd and even functions

Symmetry can make some definite integrals much faster, especially on intervals of the form $$[-a,a]$$.

- An even function satisfies $$f(-x)=f(x)$$. Its graph is symmetric across the $$y$$-axis.
- An odd function satisfies $$f(-x)=-f(x)$$. Its graph is symmetric about the origin.

On a symmetric interval,

$$
\int_{-a}^{a} f(x)\,dx=2\int_0^a f(x)\,dx
$$

for even functions, and

$$
\int_{-a}^{a} f(x)\,dx=0
$$

for odd functions.

As a reminder, an even function is a function that sastisfies $$f(x)=f(-x)$$ for all $$x$$ on the domain and an odd function is a function that sastisfies $$f(x)=-f(-x)$$ on the domain.

<div class="theorem-box">

**Example.** Evaluate

$$
\int_{-3}^{3}(x^2+1)\,dx
$$

using symmetry.

The function $$x^2+1$$ is even, so

$$
\int_{-3}^{3}(x^2+1)\,dx
=
2\int_0^3(x^2+1)\,dx.
$$

Evaluating the reduced integral gives

$$
2\left[\frac{x^3}{3}+x\right]_0^3
=2(9+3)=24.
$$

</div>

<div class="theorem-box">

**Example.** Evaluate

$$
\int_{-4\pi}^{4\pi}\sin^3{x}\cos^4{x}\,dx.
$$

The function $$\sin^3{x}\cos^4{x}$$ is odd because

$$
\sin^3(-x)\cos^4(-x)=-\sin^3{x}\cos^4{x}.
$$

If you don't see why, make sure to brush up on your understanding of trig functions. Since the interval is symmetric,

$$
\int_{-4\pi}^{4\pi}\sin^3{x}\cos^4{x}\,dx=0.
$$

</div>

### King's rule and Queen's rule

King's rule and Queen's rule are symmetry shortcuts for definite integrals. King's rule says that

$$
\int_a^b f(x)\,dx
=
\int_a^b f(a+b-x)\,dx.
$$

The most common move is to write the integral once normally, write it again using King's rule, and then add the two versions.

Queen's rule is a related way to split an interval in half:

$$
\int_0^{2a} f(x)\,dx
=
\int_0^a \left[f(x)+f(2a-x)\right]\,dx.
$$

This is useful when the whole interval has symmetry around $$x=a$$, but adding the two mirrored pieces is easier than working on the full interval.

<div class="theorem-box">

**Proof (King's rule).** Set $$u=a+b-x$$ in the reflected integral. Then $$dx=-du$$, and the bounds $$a,b$$ become $$b,a$$. The minus sign reverses them again:

$$
\int_a^b f(a+b-x)\,dx=-\int_b^a f(u)\,du=\int_a^b f(u)\,du.
$$

</div>

<div class="theorem-box">

**Proof (Queen's rule).** For $$a>0$$, split $$\int_0^{2a} f(x)\,dx$$ at $$a$$. In the second piece, use $$u=2a-x$$ to get $$\int_a^{2a}f(x)\,dx=\int_0^a f(2a-u)\,du$$. Rename the dummy variable and combine the two integrals over $$[0,a]$$:

$$
\int_0^{2a}f(x)\,dx=\int_0^a [f(x)+f(2a-x)]\,dx.
$$

</div>

:::tip
Use King's rule when replacing $$x$$ with $$a+b-x$$ makes the integrand pair nicely with the original. Use Queen's rule when the interval is $$[0,2a]$$ and the expression has midpoint symmetry. These are especially helpful when the integrand has $$x$$ mixed with trig symmetry, such as $$\sin(\pi-x)=\sin x$$ or $$\cos(\pi-x)=-\cos x$$.
:::

:::warning
These rules are only helpful if the reflected integrand simplifies. If the substitution only gives the same integral back with no new cancellation, use a different method.
:::

<div class="theorem-box">

**Example.** Evaluate

$$
I=\int_0^{\pi/2}\frac{\sin x}{\sin x+\cos x}\,dx.
$$

Here $$a=0$$ and $$b=\frac{\pi}{2}$$, so King's rule uses

$$
x\mapsto \frac{\pi}{2}-x.
$$

Then

$$
I
=
\int_0^{\pi/2}
\frac{\sin\left(\frac{\pi}{2}-x\right)}
{\sin\left(\frac{\pi}{2}-x\right)+\cos\left(\frac{\pi}{2}-x\right)}
\,dx.
$$

Use $$\sin\left(\frac{\pi}{2}-x\right)=\cos x$$ and $$\cos\left(\frac{\pi}{2}-x\right)=\sin x$$:

$$
I
=
\int_0^{\pi/2}\frac{\cos x}{\sin x+\cos x}\,dx.
$$

Add this to the original integral:

$$
2I
=
\int_0^{\pi/2}
\frac{\sin x+\cos x}{\sin x+\cos x}\,dx
=
\int_0^{\pi/2}1\,dx
=
\frac{\pi}{2}.
$$

Therefore

$$
I=\frac{\pi}{4}.
$$

</div>

<div class="theorem-box">

**Example.** Evaluate

$$
I=\int_0^\pi \frac{x\sin x}{1+\cos^2 x}\,dx.
$$

The interval $$[0,\pi]$$ has midpoint $$\frac{\pi}{2}$$, so write it in Queen's-rule form with $$2a=\pi$$:

$$
I
=
\int_0^{\pi/2}
\left[
\frac{x\sin x}{1+\cos^2 x}
+
\frac{(\pi-x)\sin(\pi-x)}{1+\cos^2(\pi-x)}
\right]\,dx.
$$

Use

$$
\sin(\pi-x)=\sin x,
\qquad
\cos(\pi-x)=-\cos x.
$$

Since $$\cos^2(\pi-x)=\cos^2x$$, the integrand becomes

$$
\frac{x\sin x}{1+\cos^2 x}
+
\frac{(\pi-x)\sin x}{1+\cos^2x}
=
\frac{\pi\sin x}{1+\cos^2x}.
$$

So

$$
I
=
\pi\int_0^{\pi/2}\frac{\sin x}{1+\cos^2x}\,dx.
$$

Use $$u=\cos x$$, so $$du=-\sin x\,dx$$. The bounds change from $$x=0$$ to $$u=1$$ and from $$x=\frac{\pi}{2}$$ to $$u=0$$:

$$
I
=
\pi\int_1^0\frac{-1}{1+u^2}\,du
=
\pi\int_0^1\frac{1}{1+u^2}\,du.
$$

Therefore

$$
I
=
\pi\left[\arctan u\right]_0^1
=
\pi\cdot\frac{\pi}{4}
=
\frac{\pi^2}{4}.
$$

</div>

## Integration strategies summary

:::checklist
1. Identify the target: an indefinite integral needs an antiderivative family and $$+C$$; a definite integral needs signed accumulation between bounds. Check the domain and split at any improper singularity before calculating.
2. Simplify first. Rewrite roots as powers, expand short products, divide improper rational functions, and complete the square when that reveals a standard form.
3. For a definite integral, inspect the interval before finding an antiderivative. Try odd/even symmetry, reflection (King's rule), or pairing the two halves (Queen's rule). These shortcuts require the integral to exist.
4. Look for a substitution whose derivative is present. Convert every factor and either change the bounds to the new variable or return to the original variable before evaluating.
5. Use trig identities for powers of trig functions. For square roots of $$a^2-x^2$$, $$a^2+x^2$$, or $$x^2-a^2$$, consider trig substitution and track the angle range and signs when returning to $$x$$.
6. For a product, consider integration by parts (BC). Choose a factor that becomes simpler when differentiated; use a table when repeated differentiation terminates.
7. For a rational function, factor the denominator and use partial fractions (BC), after long division if needed. Integrate the resulting simpler pieces.
8. Finish in the requested form. Apply initial values to find $$C$$, subtract endpoint values for proper definite integrals, or take every required one-sided limit for improper integrals.
9. Check the result by differentiation, units, signs, or a numerical bound. If the task gives only data or a graph, use the appropriate Riemann sum, trapezoids, or geometric area instead of inventing a formula.
:::

---

## Improper integrals (BC-only)

<div class="theorem-box">

**Definition.** An *improper integral* is a definite integral where ordinary endpoint evaluation does not make sense. This happens in two main ways:

- the interval is infinite, such as $$[1,\infty)$$,
- the integrand becomes unbounded, such as $$1/x$$ near $$x=0$$.

Improper integrals are not evaluated by simply plugging in infinity or plugging in a vertical asymptote. They must be rewritten as limits.

</div>

For an infinite interval,

$$
\int_1^\infty \frac{1}{x^2}\,dx
=\lim_{b\to\infty}\int_1^b\frac{1}{x^2}\,dx.
$$

For an infinite discontinuity inside the interval, split at the discontinuity. For example,

$$
\int_0^1 \frac{1}{\sqrt{x}}\,dx
=
\lim_{a\to0^+}\int_a^1 \frac{1}{\sqrt{x}}\,dx.
$$

This example has a singularity at an endpoint. For a singularity at an interior input $$c$$, use two separate limits, one on each side of $$c$$.

The integral **converges** if the limit is finite and **diverges** otherwise. Convergence means the limiting accumulated value is finite. Divergence means the accumulated value does not settle to a finite number (aka the area is infinite). If an improper integral has two problematic endpoints or an interior discontinuity, every required limit must converge.

:::warning
Never cross a vertical asymptote inside an integral without splitting the interval. If $$f$$ is undefined at $$c$$ inside $$[a,b]$$, rewrite the integral as two one-sided improper integrals.
:::

<div class="theorem-box">

**Example.** Evaluate $$\displaystyle\int_1^\infty \frac{1}{x^2}\,dx.$$

Because the interval is infinite, rewrite the integral as a limit with a finite upper endpoint $$b$$:

$$
\int_1^\infty \frac{1}{x^2}\,dx
=\lim_{b\to\infty}\int_1^b x^{-2}\,dx.
$$

Compute the inner integral using $$\int x^{-2}\,dx=-x^{-1}$$:

$$
\int_1^b x^{-2}\,dx
=\left[-\frac1x\right]_1^b
=-\frac1b+1
=1-\frac1b.
$$

Now take the limit:

$$
\lim_{b\to\infty}\left(1-\frac1b\right)=1.
$$

The limit is finite, so the improper integral converges and its value is $$1$$.

</div>

<div class="theorem-box">

**Example.** Determine whether $$\int_{-1}^{1}1/x\,dx$$ converges.

The integrand is undefined at zero. Its odd symmetry does not justify cancellation across an improper singularity. Split it:

$$
\int_{-1}^{0}\frac1x\,dx
=\lim_{a\to0^-}\left[\ln\lvert x\rvert\right]_{-1}^{a}
=-\infty,
$$

whereas

$$
\int_{0}^{1}\frac1x\,dx
=\lim_{b\to0^+}\left[\ln x\right]_{b}^{1}
=\infty.
$$

Both required limits fail to be finite, so the improper integral diverges. Pairing symmetric cutoffs would produce zero, but that is a different limiting procedure and does not define convergence of the improper integral.

</div>

<div class="theorem-box">

**Example.** Evaluate $$\displaystyle\int_1^\infty\frac{\ln x}{x^2}\,dx$$ or show that it diverges.

Work with a finite cutoff $$B$$. Use integration by parts with $$u=\ln x$$ and $$dv=x^{-2}\,dx$$, so $$du=dx/x$$ and $$v=-1/x$$:

$$
\begin{aligned}
\int_1^B\frac{\ln x}{x^2}\,dx
 &=\left[-\frac{\ln x}{x}\right]_1^B+\int_1^B\frac{dx}{x^2}\\
 &=1-\frac{\ln B+1}{B}.
\end{aligned}
$$

As $$B\to\infty$$, $$1/B\to0$$. Also, $$\lim_{B\to\infty}\ln B=+\infty$$ and $$\lim_{B\to\infty}B=+\infty$$. L'Hôpital's Rule gives $$\lim_{B\to\infty}(\ln B)/B=\lim_{B\to\infty}1/B=0$$. The improper integral converges to $$1$$.

</div>

## Tips for the exam

Integration questions usually ask you to connect a rate, an amount, and an interval. The central idea is:

$$
\text{new amount}=\text{initial amount}+\text{accumulated change}.
$$

So if $$A'(t)=r(t)$$, then

$$
A(b)=A(a)+\int_a^b r(t)\,dt.
$$

:::checklist
1. Decide whether the integral represents signed accumulation, total area, displacement, or total distance.
2. If a rate can be negative, do not call the integral "area" unless the problem asks for geometric area.
3. For total distance, integrate $$\lvert v(t)\rvert$$ or split where velocity changes sign.
4. For accumulation functions, use FTC Part 1 before trying to find an antiderivative.
5. For substitution, change bounds if you rewrite the integral in terms of $$u$$.
:::

:::exam{topic="Integral interpretation"}
AP problems often give a table or graph of a rate. You may not have a formula, so be comfortable estimating integrals numerically and explaining whether the estimate is an overestimate or underestimate.
:::

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Equal partition | $$\Delta x=(b-a)/n,\quad x_i=a+i\Delta x$$ |
| Rectangle sums | $$\sum_{i=1}^n f(x_i^*)(x_i-x_{i-1})$$, using the left endpoint, right endpoint, or midpoint for $$x_i^*$$ |
| Trapezoidal sum | $$T_n=\sum_{i=1}^n (x_i-x_{i-1})[f(x_{i-1})+f(x_i)]/2$$ |
| Definite integral | $$\int_a^bf(x)\,dx=\lim_{n\to\infty}\dfrac{b-a}{n}\sum_{i=1}^n f\left(a+\dfrac{i(b-a)}{n}\right)$$ |
| Accumulated amount | $$Q(x)=Q(a)+\int_a^x r(t)\,dt$$ when $$Q'=r$$ |
| Indefinite integral | $$\int f(x)\,dx=F(x)+C,\quad F'=f$$ |
| Accumulation derivative | $$\dfrac d{dx}\int_a^xf(t)\,dt=f(x)$$ when $$f$$ is continuous at $$x$$ |
| Endpoint evaluation | $$\int_a^bf(x)\,dx=F(b)-F(a)$$ when $$F'=f$$ and $$f$$ is continuous |
| Moving bounds | $$\dfrac d{dx}\int_{u(x)}^{v(x)}f(t)\,dt=f(v(x))v'(x)-f(u(x))u'(x)$$ for continuous $$f$$ and differentiable bounds |
| Substitution | $$\int f(g(x))g'(x)\,dx=\int f(u)\,du,\quad u=g(x)$$ |
| Integration by parts | $$\int u\,dv=uv-\int v\,du$$ |
| Linearity | $$\int_a^b(\alpha f+\beta g)\,dx=\alpha\int_a^bf\,dx+\beta\int_a^bg\,dx$$ |
| Additivity and reversal | $$\int_a^cf\,dx=\int_a^bf\,dx+\int_b^cf\,dx,\quad \int_b^af\,dx=-\int_a^bf\,dx$$ |
| Bounds | $$m(b-a)\le\int_a^bf(x)\,dx\le M(b-a)$$ for $$m\le f\le M$$ and $$a<b$$ |
| King's rule | $$\int_a^bf(x)\,dx=\int_a^bf(a+b-x)\,dx$$ |
| Queen's rule | $$\int_0^{2a}f(x)\,dx=\int_0^a[f(x)+f(2a-x)]\,dx$$ for $$a>0$$ |
| Infinite-endpoint power test | $$\int_1^\infty x^{-p}\,dx$$ converges iff $$p>1$$ |
| Zero-endpoint power test | $$\int_0^1 x^{-p}\,dx$$ converges iff $$p<1$$ |
:::

---

## Practice

::::problem
1. A continuous function $$f$$ on $$[0,3]$$ satisfies $$0\le f(x)\le4$$ and $$\int_0^3 f(x)\,dx=6$$. Find the range of possible values of $$\int_0^1 f(x)\,dx-\int_1^3 f(x)\,dx$$.

:::solution
Write $$A=\int_0^1 f(x)\,dx$$. The expression is thus $$A-(6-A)=2A-6$$, and $$0\le A\le4$$ because the first interval has length one. This gives the bounds $$-6$$ and $$2$$, but to know the exact range we need to show they can be attained.

For $$A=0$$, take $$f=0$$ on $$[0,1]$$, let it rise linearly to $$4$$ on $$[1,2]$$, then keep it at $$4$$ on $$[2,3]$$. Its total area is $$2+4=6$$. For $$A=4$$, keep $$f=4$$ on $$[0,1]$$, let it fall linearly to zero on $$[1,2]$$, then keep it at zero. Its total area is $$4+2=6$$.

Any weighted average of these two functions with weights $$1-\lambda$$ and $$\lambda$$ for $$0\le\lambda\le1$$ still satisfies the conditions and gives $$A=4\lambda$$. Thus the exact range is $$\boxed{[-6,2]}$$.
:::
::::

::::problem
2. Water drains at a differentiable, strictly concave-up rate $$r(t)$$ on $$[0,6]$$, in liters per minute. Given $$r(2)=5$$, $$r'(2)=-1$$, $$r(6)=3$$, and $$r'(6)=-1/4$$, find the strongest lower bound obtained by using the two tangent lines pointwise for the amount drained in the six minutes. Interpret the derivative at $$6$$ from the left.

:::solution
The tangent lines at $$t=2$$ and $$t=6$$ are $$7-t$$ and $$9/2-t/4$$. Both lie below a concave-up graph, so at each time we use whichever line is higher. They meet at $$t=10/3$$, at height $$11/3$$. The first line is higher to the left and the second to the right.

Integrate the two line segments using their trapezoid areas:

$$
\begin{aligned}
\int_0^6 r(t)\,dt
&>\frac{10}{3}\frac{7+11/3}{2}
+\frac83\frac{11/3+3}{2}\\
&=\boxed{\frac{80}{3}\text{ liters}}.
\end{aligned}
$$

The strict inequality holds because each tangent lies strictly below the graph away from its point of tangency.
:::
::::

::::problem
3. Let $$T_n$$ and $$M_n$$ be the trapezoidal and midpoint sums for $$f(x)=x^3$$ on $$[1,3]$$, using the same $$n$$ equal subintervals. Find $$\displaystyle\lim_{n\to\infty}n^2(T_n-M_n)$$ without expanding either full sum.

:::solution
Write $$h=2/n$$ and let $$m$$ be the midpoint of one subinterval. On that subinterval the difference is

$$
h\left[\frac{(m-h/2)^3+(m+h/2)^3}{2}-m^3\right]
=\frac34mh^3.
$$

The terms with odd powers of $$h/2$$ cancel, and the $$m^3$$ term is what the midpoint sum subtracts. The midpoints are equally spaced with average $$2$$, so their sum is $$2n$$. Thus

$$
T_n-M_n=\frac34\left(\frac2n\right)^3(2n)=\frac{12}{n^2}.
$$

Therefore, the requested limit is $$\boxed{12}$$.
:::
::::

::::problem
4. For which real pairs $$(a,b)$$ does $$F(x)=\displaystyle\int_{-x}^{2x}(t^3+at^2+bt)\,dt$$ have a strict local minimum at $$x=0$$? Do not evaluate the integral.

:::solution
With $$g(t)=t^3+at^2+bt$$, the FTC gives $$F'(x)=2g(2x)+g(-x)$$. Expanding yields

$$
F'(x)=15x^3+9ax^2+3bx=x(15x^2+9ax+3b).
$$

If $$b>0$$, the factor in parentheses is positive near zero, so $$F'$$ changes from negative to positive. If $$b<0$$, the signs reverse and zero is a local maximum.

When $$b=0$$, write $$F'(x)=x^2(15x+9a)$$. For $$a\ne0$$, this has the same sign on both sides of zero, so there is no extremum. For $$a=0$$, the derivative is $$15x^3$$ and changes from negative to positive. Therefore the condition is $$\boxed{b>0\quad\text{or}\quad(a,b)=(0,0)}$$.
:::
::::

::::problem
5. Evaluate the integral:
$$
\int_{1/2}^{3}
\frac{(x^2-1)\ln(x+1/x)}{x(x^2+1)\sqrt{1+\ln^2(x+1/x)}}\,dx.
$$

:::solution
Let $$u=\ln(x+1/x)$$, then

$$
\frac{du}{dx}=\frac{1-1/x^2}{x+1/x}=\frac{x^2-1}{x(x^2+1)}.
$$

The remaining factor is $$u/\sqrt{1+u^2}$$, which has antiderivative $$\sqrt{1+u^2}$$. The substitution turns around at $$x=1$$, but the composed antiderivative is valid on the entire interval by the chain rule. Evaluating at the endpoints gives

$$
\left[\sqrt{1+\ln^2(x+1/x)}\right]_{1/2}^{3}
=\boxed{\sqrt{1+\ln^2(10/3)}-\sqrt{1+\ln^2(5/2)}.}
$$
:::
::::

::::problem
6. Evaluate the integral:
$$
I=\int_0^1\frac{\left[\ln\left(\frac{1+x}{2-x}\right)\right]^2}{2-x}\,dx.
$$

:::solution
Set $$u(x)=\ln((1+x)/(2-x))$$. Reflecting $$x$$ to $$1-x$$ reverses the sign of $$u$$ but leaves its square unchanged. King's rule therefore gives a second expression for $$I$$ with denominator $$1+x$$. Adding the two versions gives

$$
2I=\int_0^1u(x)^2\left(\frac{1}{2-x}+\frac{1}{1+x}\right)\,dx.
$$

The sum in parentheses is exactly $$u'(x)$$, which neither term matched on its own. The new bounds are $$-\ln 2$$ and $$\ln 2$$, so

$$
2I=\int_{-\ln 2}^{\ln 2}u^2\,du=\frac{2(\ln 2)^3}{3}.
$$

Hence $$\boxed{I=(\ln 2)^3/3}$$.
:::
::::

::::problem
7. Evaluate $$\displaystyle\int_0^4\frac{x}{x+2\sqrt{x}+2}\,dx$$.

:::solution
Let $$u=\sqrt{x}$$, so $$x=u^2$$ and $$dx=2u\,du$$. The new bounds are $$0$$ and $$2$$. Long division and completing the square give

$$
\frac{2u^3}{u^2+2u+2}
=2u-4+\frac{2(2u+2)}{u^2+2u+2}
+\frac{4}{(u+1)^2+1}.
$$

The last two terms match the logarithm and arctangent rules. Evaluate the three contributions separately:

$$
\begin{aligned}
[u^2-4u]_0^2 &=-4,\\
[2\ln(u^2+2u+2)]_0^2 &=2\ln(10/2),\\
[4\arctan(u+1)]_0^2 &=4\arctan 3-\pi.
\end{aligned}
$$

Their sum is $$\boxed{-4+2\ln 5+4\arctan 3-\pi}$$.
:::
::::

::::problem
8. Evaluate $$\displaystyle\int_0^{\pi/2}\sin^4x\cos^2x\,dx$$ without expanding $$\sin^4x$$ or $$\cos^2x$$ separately into multiple-angle terms.

:::solution
Call the integral $$I$$. Under the reflection $$x\mapsto\pi/2-x$$, sine and cosine swap, so $$I$$ also equals the integral of $$\cos^4x\sin^2x$$. Adding the two versions lets us factor:

$$
2I=\int_0^{\pi/2}\sin^2x\cos^2x\,(\sin^2x+\cos^2x)\,dx
=\frac14\int_0^{\pi/2}\sin^2(2x)\,dx.
$$

Now use $$\sin^2(2x)=(1-\cos4x)/2$$. The cosine term integrates to zero on this interval, so $$2I=\pi/16$$ and $$\boxed{I=\pi/32}$$.
:::
::::

::::problem
9. (BC) Evaluate $$\displaystyle\int_0^\pi xe^x\sin x\,dx$$.

:::solution
First find a primitive $$J$$ of $$e^x\sin x$$. Use $$u=\sin x$$ and $$dv=e^x\,dx$$, so $$du=\cos x\,dx$$ and $$v=e^x$$:

$$
J=e^x\sin x-\int e^x\cos x\,dx.
$$

For the remaining integral, use $$u=\cos x$$ and $$dv=e^x\,dx$$, so $$du=-\sin x\,dx$$ and $$v=e^x$$. Ignoring additive constants while choosing a primitive, this gives

$$
\int e^x\cos x\,dx=e^x\cos x+J.
$$

Substituting gives $$2J=e^x(\sin x-\cos x)$$, so $$J=e^x(\sin x-\cos x)/2$$ is a choice of primitive. Now integrate the original expression by parts with $$u=x$$ and $$dv=e^x\sin x\,dx$$:

$$
\int_0^\pi xe^x\sin x\,dx
=\left[\frac{xe^x(\sin x-\cos x)}{2}\right]_0^\pi
-\int_0^\pi\frac{e^x(\sin x-\cos x)}{2}\,dx.
$$

The last integrand has primitive $$-e^x\cos x/2$$. The first boundary term is $$\pi e^\pi/2$$ and the remaining integral is $$(e^\pi+1)/2$$. The result is $$\boxed{\dfrac{(\pi-1)e^\pi-1}{2}}$$.
:::
::::

::::problem
10. (BC) Evaluate the improper integral $$\displaystyle\int_0^\infty\frac{x\,dx}{(x+1)^2(x+2)}$$, or show that it diverges.

:::solution
Write the fraction as $$A/(x+1)+B/(x+1)^2+C/(x+2)$$. Multiplying by the full denominator gives

$$
x=A(x+1)(x+2)+B(x+2)+C(x+1)^2.
$$

Matching the quadratic, linear, and constant coefficients gives

$$
\begin{aligned}
A+C&=0,\\
3A+B+2C&=1,\\
2A+2B+C&=0.
\end{aligned}
$$

Using $$C=-A$$, the last two equations reduce to $$A+B=1$$ and $$A+2B=0$$. Thus $$B=-1$$, $$A=2$$, and $$C=-2$$.

With a common finite cutoff $$B$$, integrate to get

$$
\int_0^B\frac{x\,dx}{(x+1)^2(x+2)}
=\left[2\ln\left(\frac{x+1}{x+2}\right)+\frac{1}{x+1}\right]_0^B.
$$

The ratio in the logarithm approaches one and the rational term approaches zero. The integral converges to $$\boxed{2\ln2-1}$$. The two logarithmic terms only cancel because they are evaluated with the same cutoff before taking the limit.
:::
::::

::::problem
11. Let $$A(x)=\displaystyle\int_0^x t(t-1)(t-3)\,dt$$. Find the unique $$b>3$$ for which $$A$$ has two distinct absolute maximizers on $$[0,b]$$.

:::solution
By the FTC, $$A'$$ is positive on $$(0,1)$$, negative on $$(1,3)$$, and positive on $$(3,b)$$. The only candidates are $$1$$ and $$b$$, so we need $$A(b)-A(1)=0$$.

In the difference integral from $$1$$ to $$b$$, shift the variable by setting $$s=t-1$$ and $$y=b-1$$. Then

$$
A(b)-A(1)=\int_0^y(s+1)s(s-2)\,ds
=\frac{y^4}{4}-\frac{y^3}{3}-y^2
=\frac{y^2}{12}(3y^2-4y-12).
$$

Shifting the lower bound to zero reveals the factor $$y^2$$, leaving a quadratic instead of a quartic to solve. Its only root with $$y>2$$ is $$y=(2+2\sqrt{10})/3$$. Therefore $$\boxed{b=(5+2\sqrt{10})/3}$$, and at that endpoint both candidates attain the global maximum.
:::
::::

::::frq{id="calc-integration-bonus-disk-distance"}
12. (Bonus, How far is a random point from the rim?)

    Fix a point $$P$$ on the rim of a unit disk, then pick a point $$Q$$ uniformly from the whole disk. Find the average distance from $$P$$ to $$Q$$. Hint: group points by their distance from $$P$$, not by their distance from the center.

:::solution

Put $$P$$ at the origin and the disk's center at $$(1,0)$$. The orange arc shows the points at distance $$r$$ from $$P$$ that lie in the disk.

```tikz
\usepackage{tikz}
\begin{tikzpicture}[scale=2,>=stealth]
\fill[blue!10] (1,0) circle (1);
\draw[blue,thick] (1,0) circle (1);
\draw[gray,dashed] (0,0) circle (1.4);
\draw[orange!85!black,very thick] (-45.573:1.4) arc (-45.573:45.573:1.4);
\draw[gray,dashed] (0,0) -- (2.1,0);
\draw[->] (0,0) -- (27:1.4) node[midway,above left] {$r$};
\draw (0.52,0) arc (0:27:0.52) node[pos=.6,right] {$\theta$};
\fill (0,0) circle (0.025) node[below left] {$P$};
\fill (1,0) circle (0.025) node[below] {$(1,0)$};
\fill (27:1.4) circle (0.025) node[above right] {$Q$};
\end{tikzpicture}
```

A point at distance $$r$$ from $$P$$ in direction $$\theta$$ lies inside the disk if

$$
(r\cos\theta-1)^2+(r\sin\theta)^2\le1.
$$

For $$r>0$$, expanding and simplifying gives $$\cos\theta\ge r/2$$. So the circle of radius $$r$$ centered at $$P$$ has an arc of angle $$2\arccos(r/2)$$ inside the disk. The thin band from distance $$r$$ to $$r+\Delta r$$ therefore has area approximately $$2r\arccos(r/2)\,\Delta r$$.

Divide the band's area by $$\pi$$ to get its approximate probability, then multiply by $$r$$ to weight that probability by distance. As the bands get thinner, the sum becomes

$$
\text{average distance}=\frac{2}{\pi}\int_0^2 r^2\arccos(r/2)\,dr.
$$

Take $$u=\arccos(r/2)$$ and $$dv=r^2\,dr$$, so $$du=-dr/\sqrt{4-r^2}$$ and $$v=r^3/3$$. Since the derivative is undefined at $$r=2$$, first integrate to a cutoff $$B<2$$:

$$
\begin{aligned}
\int_0^B r^2\arccos(r/2)\,dr
&=\left[\frac{r^3}{3}\arccos(r/2)\right]_0^B\\
&\quad+\frac13\int_0^B\frac{r^3}{\sqrt{4-r^2}}\,dr.
\end{aligned}
$$

The boundary term is zero at $$0$$, and the upper term tends to zero as $$B\to2^-$$ because $$\arccos(B/2)\to0$$. Restoring the factor $$2/\pi$$ gives

$$
\frac{2}{3\pi}\int_0^2\frac{r^3}{\sqrt{4-r^2}}\,dr.
$$

Now use $$r=2\sin t$$. On $$0\le t<\pi/2$$, $$dr=2\cos t\,dt$$ cancels the square root $$2\cos t$$. The transformed integrand extends continuously to $$t=\pi/2$$, giving

$$
\frac{16}{3\pi}\int_0^{\pi/2}\sin^3 t\,dt
=\frac{16}{3\pi}\int_0^1(1-z^2)\,dz
=\boxed{\frac{32}{9\pi}},
$$

where the last substitution is $$z=\cos t$$.
:::
::::
