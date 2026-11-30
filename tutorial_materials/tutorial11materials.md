# ECE265 Tutorial 11

## Assignment 6B: Laplace and Z Transforms for LTI Systems

Ruilin Wang

Use this recap to move between an input–output equation, a block diagram, and a system function, then decide stability. Here **CT** means continuous time, **DT** means discrete time, **LTI** means linear time-invariant, **ROC** means region of convergence, and **BIBO** means bounded-input, bounded-output. References use the printed pages of the beta.3 slides and textbook.

### Practice map

| Assigned regular problem | Tutorial example | What to practise |
| --- | --- | --- |
| 7.14(a) | **7.110(a)** (p. 343) | Convert a differential equation to $H(s)$ and identify its causal ROC. |
| 7.13(a) | **7.111(a)** (p. 343) | Convert $H(s)$ back to a differential equation. |
| 12.8(a) | **12.105(a)** (p. 648) | Convert a difference equation to $H(z)$ and identify its causal ROC. |
| 12.9(a) | **12.9(b)** (p. 644) | Convert $H(z)$ back to a difference equation. This example first needs to be written in powers of $z^{-1}$. |
| 7.16(a) | **7.116(f)** (p. 346) | Read a CT feedback diagram, simplify $H(s)$, and check the pole left after simplification. |
| 12.19(b) | **12.19(a)** (p. 646) | Read a DT feedback diagram and use the unit circle. The example has a feedforward branch and an extra cancellation case; follow the arrows in each diagram separately. |

## Problem-solving recap

### 1. From an equation to a system function, or back again

The system function $H$ is the transform of the impulse response. For the **zero-state response**, $Y=HX$ in the transform domain. Use this response when finding $H$ from an equation: if you use unilateral transforms, set the appropriate initial terms to zero.

| Operation in time | Corresponding multiplier in the transform domain |
| --- | --- |
| CT derivative of order $k$ (for a unilateral transform, with zero initial terms) | $s^k$ |
| DT delay by $k$ samples (for a unilateral transform, with zero pre-origin samples) | $z^{-k}$ |

To find $H$, collect all terms involving $Y$ on one side and those involving $X$ on the other. The polynomial multiplying $X$ goes in the numerator of $H$; the polynomial multiplying $Y$ goes in the denominator.

To go back to an equation, start from $H=B/A$ and write $AY=BX$. In DT, write both $A$ and $B$ in powers of $z^{-1}$: if $A$ is given in positive powers of $z$, divide both by the highest power in $A$. Then $z^{-k}Y(z)$ is $y(n-k)$, not $y(n+k)$.

**Notation:** In this handout $A$ multiplies the output and $B$ multiplies the input. Slides pp. 353–354 use $b_k$ for the output coefficients and $a_k$ for the input coefficients. Match the terms by signal, not by letter.

**Check:** The ratio $Y/X$ for a response with nonzero initial conditions can include the effect of those conditions. That ratio is not how we define the system function.

**References:** slides pp. 344, 353–354; textbook §§7.11, 7.14, 7.18, 12.11, 12.14 and 12.17.

### 2. From a block diagram to a system function

- A block multiplies its input transform by the label on the block.
- A summing junction adds or subtracts the incoming signals according to the diagram.
- A tap copies the same signal onto each outgoing branch.

For feedback, name the signal at the first summing junction and the signal returning to that junction. Write one equation for each relevant node. Then substitute to isolate $Y$ in terms of $X$. A useful pattern is

$$
V=X+FW,\qquad W=GV
\quad\Longrightarrow\quad
(1-FG)V=X.
$$

Here $F$ is the feedback block and $G$ carries $V$ to $W$. The example diagrams then still require a separate equation for the output sum.

**Check:** A plus sign at the summing junction does not mean a plus sign in the denominator. In this positive-feedback example, the minus sign appears when $FGV$ is moved to the left.

**References:** slides pp. 345–347, 357–358; textbook §§7.12, 7.16, 12.12 and 12.15.

### 3. Test bounded-input, bounded-output stability

For the causal systems with proper rational $H$ in these exercises, simplify the transfer function **before** finding its poles. If there are poles, the CT ROC lies to the right of the rightmost pole; the DT ROC lies outside the pole of largest modulus.

| Domain | Stability test in these causal rational examples |
| --- | --- |
| CT | Every pole has $\mathrm{Re}(p)\lt0$, so the ROC contains the imaginary axis. |
| DT | Every pole has $\lvert p\rvert\lt1$, so the ROC contains the unit circle. |

**Check:** These inequalities are strict. If a parameter can make a numerator and denominator factor identical, check that value separately. A canceled factor is not a pole of the simplified input–output transfer function. This does not guarantee that signals inside the feedback diagram are stable.

**References:** slides pp. 348–351, 358; textbook §§7.13, 7.16, 12.13 and 12.15.

### 4. MATLAB: read pole locations and response plots

For a DT denominator, enter coefficients in descending order of $z$. An absent term needs a zero coefficient. Compute the poles of the reduced transfer function and compare their magnitudes with $1$.

For a CT unit-step response, compare the final value, overshoot, and settling time. Ask what a good response looks like for the application before ranking the models. An output that never settles has no finite settling time. Do not use it to set the shared plot horizon, and do not use a short time plot as a substitute for the pole test.

**References:** slides pp. 350–351, 356–358; textbook §§7.16, 12.15 and D.15.

## 7.110(a): Problem

For the causal LTI system with input $x$ and output $y$ that is characterized by each differential equation given below, find the system function $H$ of the system.

$$
D^{2}y(t)+3Dy(t)+2y(t)=5Dx(t)+7x(t).
$$

**Source:** Textbook p. 343. Practice for Assignment 6B, 7.14(a).

### Knowledge points

- $H$ is the Laplace transform of the impulse response. See slides pp. 344 and 353 and textbook §§7.11 and 7.14.
- For a causal rational system, the ROC is to the right of its rightmost uncancelled pole. See slide p. 348 and textbook §7.13.

### Core bridge formula

Let $D$ denote differentiation with respect to time. In the transfer-function calculation, $D^{k}y(t)$ maps to $s^{k}Y(s)$, and $D^{k}x(t)$ maps to $s^{k}X(s)$. If you use the unilateral transform, use a causal input and the zero-state response. The system starts from rest in this calculation, so the initial terms vanish.

$$
A(s)Y(s)=B(s)X(s)
\quad\Longrightarrow\quad
H(s)=\frac{B(s)}{A(s)}.
$$

### Answer

1. Transform each term. The second derivative of the output contributes $s^{2}Y(s)$, the first derivative contributes $3sY(s)$, and the undifferentiated output contributes $2Y(s)$. Apply the same rule to the input terms:

   $$
   s^{2}Y(s)+3sY(s)+2Y(s)=5sX(s)+7X(s).
   $$

2. Collect the coefficients of $Y(s)$ and $X(s)$. Then form the output-to-input ratio:

   $$
   (s^{2}+3s+2)Y(s)=(5s+7)X(s),\qquad
   H(s)=\frac{5s+7}{s^{2}+3s+2}.
   $$

3. Factor the denominator: $s^{2}+3s+2=(s+1)(s+2)$. The numerator is $2$ at $s=-1$ and $-3$ at $s=-2$, so neither pole cancels. Causality puts the ROC to the right of the rightmost pole, $-1$.

   $$
   \boxed{H(s)=\frac{5s+7}{(s+1)(s+2)},\qquad \mathrm{Re}(s)\gt-1.}
   $$

## 7.111(a): Problem

For the LTI system with input $x$ and output $y$ and each system function $H$ given below, find the differential equation that characterizes the system.

$$
H(s)=\frac{7s+3}{15s^{2}+4s+1}.
$$

**Source:** Textbook p. 343. Practice for Assignment 6B, 7.13(a).

### Knowledge points

- The denominator of $H$ gives the coefficients of the output terms; the numerator gives the coefficients of the input terms. See slides pp. 344 and 353 and textbook §7.14.
- A constant coefficient corresponds to the undifferentiated signal. A first or second power of $s$ corresponds to the first or second derivative.

### Core bridge formula

First use $Y(s)=H(s)X(s)$. If $H(s)=B(s)/A(s)$, cross-multiply to get $A(s)Y(s)=B(s)X(s)$. Then replace each $s^{k}Y(s)$ by $D^{k}y(t)$ and each $s^{k}X(s)$ by $D^{k}x(t)$.

### Answer

1. Substitute the given system function and clear its denominator:

   $$
   Y(s)=\frac{7s+3}{15s^{2}+4s+1}X(s)
   \quad\Longrightarrow\quad
   (15s^{2}+4s+1)Y(s)=(7s+3)X(s).
   $$

2. Expand each side. This keeps the signal associated with each power of $s$ clear:

   $$
   15s^{2}Y(s)+4sY(s)+Y(s)=7sX(s)+3X(s).
   $$

3. Read off the corresponding derivative of each signal:

   $$
   \boxed{15D^{2}y(t)+4Dy(t)+y(t)=7Dx(t)+3x(t).}
   $$

No inverse-transform table, pole calculation, or ROC is needed to recover this equation from the given ratio.

## 12.105(a): Problem

For the causal LTI system with input $x$ and output $y$ characterized by each difference equation given below, find the system function $H$ of the system.

$$
y(n)-\frac45y(n-1)+\frac4{25}y(n-2)=x(n)+\frac15x(n-1).
$$

**Source:** textbook 12.105(a), p. 648. Practice for Assignment 6B, 12.8(a).

### Knowledge points

The bilateral Z-transform delay property, the DT system function, and the ROC of a causal rational system: slides pp. 344, 348, 354; textbook §§12.11, 12.13.1, 12.14.

### Core bridge formula

$$
x(n-k)\longleftrightarrow z^{-k}X(z),\qquad
y(n-k)\longleftrightarrow z^{-k}Y(z),\qquad
Y(z)=H(z)X(z).
$$

Collect the transformed output terms on one side and the input terms on the other: $A(z)Y(z)=B(z)X(z)$. Then the ratio is $H(z)=B(z)/A(z)$. The assumption that the system is causal determines the ROC after any common factors have been removed.

### Answer

**1. Transform the terms and collect $X(z)$ and $Y(z)$.** Use the bilateral Z transform. A delay of one sample introduces $z^{-1}$, and a delay of two samples introduces $z^{-2}$:

$$
\begin{aligned}
Y(z)-\frac45z^{-1}Y(z)+\frac4{25}z^{-2}Y(z)
&=X(z)+\frac15z^{-1}X(z),\cr
\left(1-\frac45z^{-1}+\frac4{25}z^{-2}\right)Y(z)
&=\left(1+\frac15z^{-1}\right)X(z).
\end{aligned}
$$

**2. Form the ratio and factor.** The coefficient of $X(z)$ goes in the numerator, and the coefficient of $Y(z)$ goes in the denominator. Multiply numerator and denominator by $z^2$:

$$
\begin{aligned}
H(z)&=\frac{1+\frac15z^{-1}}{1-\frac45z^{-1}+\frac4{25}z^{-2}}\cr
&=\frac{z^2+\frac15z}{z^2-\frac45z+\frac4{25}}\cr
&=\frac{z(z+\frac15)}{(z-\frac25)^2}.
\end{aligned}
$$

**3. State the ROC.** The numerator and denominator have no common factor. The only pole is $z=\frac25$, of order two. Because the system is causal, the ROC is outside that pole's radius:

$$
\boxed{H(z)=\frac{z(z+\frac15)}{(z-\frac25)^2},\qquad \lvert z\rvert\gt\frac25.}
$$

## 12.9(b): Problem

For each LTI system whose system function $H$ is given below, find the difference equation that characterizes the system.

$$
H(z)=\frac{z^2+\frac14}{z^3-\frac{17}{12}z^2+\frac58z-\frac1{12}},
\qquad \lvert z\rvert\gt\frac23.
$$

**Source:** textbook 12.9(b), p. 644. Practice for Assignment 6B, 12.9(a).

### Knowledge points

The DT system function and the meaning of powers of $z^{-1}$ in a difference equation: slides pp. 344, 354; textbook §§12.11, 12.14.

### Core bridge formula

Write $H(z)=B(z)/A(z)$ using nonpositive powers of $z$, with the constant coefficient of $A(z)$ equal to 1. Then

$$
Y(z)=H(z)X(z)\quad\Longrightarrow\quad A(z)Y(z)=B(z)X(z).
$$

Read $z^{-k}Y(z)$ as $y(n-k)$ and $z^{-k}X(z)$ as $x(n-k)$. A missing power means there is no corresponding term in the equation.

### Answer

**1. Rewrite the ratio in powers of $z^{-1}$.** Divide **both** numerator and denominator by $z^3$, the highest denominator power:

$$
H(z)=
\frac{z^{-1}+\frac14z^{-3}}{1-\frac{17}{12}z^{-1}+\frac58z^{-2}-\frac1{12}z^{-3}}.
$$

For example, $z^2/z^3=z^{-1}$, and the constant $\frac14$ in the original numerator becomes $\frac14z^{-3}$. The numerator has no $z^0$ term in this form.

**2. Cross-multiply.**

$$
\left(1-\frac{17}{12}z^{-1}+\frac58z^{-2}-\frac1{12}z^{-3}\right)Y(z)
=\left(z^{-1}+\frac14z^{-3}\right)X(z).
$$

**3. Translate the powers back into sample delays.** The output has delays of one, two, and three samples. The input has delays of one and three samples, but no $x(n)$ or $x(n-2)$ terms:

$$
\boxed{y(n)-\frac{17}{12}y(n-1)+\frac58y(n-2)-\frac1{12}y(n-3)
=x(n-1)+\frac14x(n-3).}
$$

The ROC does not appear in the difference equation. The given exterior ROC identifies the causal system, which the equation alone does not specify.

## 7.116(f): Problem

Each figure below shows a system $\mathcal H$ with input Laplace transform $X$ and output Laplace transform $Y$. Each subsystem in the figure is LTI and causal and labelled with its system function, and $a$ is a real constant. (i) Find the system function $H$ of the system $\mathcal H$. (ii) Determine whether the system $\mathcal H$ is BIBO stable.

![Exercise 7.116(f): positive feedback and a direct path to the output sum](figs/tutorial11_7_116f.svg)

**Source:** Textbook p. 346. The figure is redrawn with the same blocks and connections. Practice for Assignment 6B, 7.16(a).

### Knowledge points

- Gains multiply along a signal path. At a summing junction, write all the signals that enter it with the indicated signs. See slides pp. 344–347 and textbook §§7.11–7.12.
- For the causal system here, use the poles of the **simplified overall** system function to find the ROC and assess BIBO stability. See slides pp. 348–350 and textbook §§7.13 and 7.16.

### Core bridge formula

Label the internal signals. A block with system function $G(s)$ obeys

$$
\text{output transform}=G(s)\thinspace\text{input transform}.
$$

Write the internal signal equations and eliminate the internal variables to get $Y(s)=H(s)X(s)$. The system is BIBO stable if the ROC includes the imaginary axis. For a causal proper rational transfer function, that requires the real part of every uncancelled pole to be strictly negative.

### Answer

1. Let $V(s)$ be the output of the first summing junction and $W(s)$ the output of the block $1/(s+2)$. The first sum adds $X(s)$ and the positive feedback signal $aW(s)$. The path from $V(s)$ to $W(s)$ includes both the gain $2$ and the block $1/(s+2)$. On the direct path to the output sum, the gains $2$ and $1/2$ multiply to $1$, so the direct contribution is $V(s)$:

   $$
   V(s)=X(s)+aW(s),\qquad
   (s+2)W(s)=2V(s),\qquad
   Y(s)=V(s)+2W(s).
   $$

2. Substitute the first equation for $V(s)$ in the second, then collect the terms containing $W(s)$:

   $$
   (s+2)W(s)=2X(s)+2aW(s)
   \quad\Longrightarrow\quad
   (s+2-2a)W(s)=2X(s).
   $$

   Substitute $V(s)=X(s)+aW(s)$ in the output equation:

   $$
   Y(s)=X(s)+(a+2)W(s).
   $$

3. Substitute the ratio $W(s)/X(s)=2/(s+2-2a)$ into the output ratio:

   $$
   \begin{aligned}
   H(s)
   &=1+\frac{2(a+2)}{s+2-2a}\cr
   &=\frac{s+2-2a+2a+4}{s+2-2a}\cr
   &=\frac{s+6}{s+2-2a}.
   \end{aligned}
   $$

4. Check the cancellation before determining the ROC:

   - **If $a\ne-2$**, the only pole is $s=2a-2$. Since the system is causal, the ROC is $\mathrm{Re}(s)\gt2a-2$. The imaginary axis is inside the ROC exactly when $0\gt2a-2$, or $a\lt1$. In particular, $a=1$ places the pole on the imaginary axis and is **not** stable.
   - **If $a=-2$**, the numerator and denominator are both $s+6$. The reduced function is $H(s)=1$, with no finite pole and ROC equal to the entire $s$-plane. The output is just the input, so this case is BIBO stable.

   The cancellation case is already inside the interval $a\lt1$. Thus the final conclusion is

   $$
   \boxed{\text{BIBO stable if and only if }a\lt1.}
   $$

## 12.19(a): Problem

Each figure below shows the block diagram of a causal LTI system $\mathcal{H}$ with input z transform $X$ and output z transform $Y$, where each subsystem is LTI and causal and labelled with its system function, and $a$ is a real constant. For each system $\mathcal{H}$: (i) find the system function $H$ of the system $\mathcal{H}$; and (ii) determine whether the system $\mathcal{H}$ is BIBO stable.

![Block diagram for 12.19(a): a two-sample delay feeds back through gain a and feeds forward through gain 2.](figs/tutorial11_12_19a.svg)

**Source:** textbook 12.19(a), p. 646. The figure is redrawn with the same blocks and connections. Practice for Assignment 6B, 12.19(b).

### Knowledge points

Block diagram reduction with an internal signal, the causal ROC, and the BIBO (bounded-input, bounded-output) stability criterion: slides pp. 344–349, 351; textbook §§12.11–12.13.

### Core bridge formula

Write one equation per summing junction. A block labelled $P(z)$ multiplies its input by $P(z)$, and a tap copies the signal without changing it. Eliminate the internal signals to obtain $H(z)=Y(z)/X(z)$, then cancel any common factors before identifying the poles.

A causal rational DT system is input-output BIBO stable exactly when all its remaining poles are **strictly inside** the unit circle. Equivalently, the causal ROC must contain $\lvert z\rvert=1$.

### Answer

**1. Name the signals and write the junction equations.** Let $V(z)$ be the output of the first summing junction (the top signal before the output sum). Let $W(z)$ be the signal after the $z^{-2}$ block. Both junctions add their inputs. The delay makes $W$ from $V$; the $a$ branch feeds $W$ back to the first junction, and the gain-2 branch adds $2W$ at the output:

![Annotated block diagram: V leaves the first sum, W is the delayed V, aW returns to the first sum, and 2W joins V at the output.](figs/tutorial11_12_19a_annotated.svg)

$$
W(z)=z^{-2}V(z),\qquad V(z)=X(z)+aW(z),\qquad Y(z)=V(z)+2W(z).
$$

**2. Eliminate $V(z)$ and $W(z)$.** Substitute $W=z^{-2}V$ into the first junction equation and collect the $V$ terms:

$$
\begin{aligned}
V(z)&=X(z)+az^{-2}V(z),\cr
(1-az^{-2})V(z)&=X(z),\cr
Y(z)&=(1+2z^{-2})V(z).
\end{aligned}
$$

The resulting input-output ratio is

$$
H(z)=\frac{1+2z^{-2}}{1-az^{-2}}=\frac{z^2+2}{z^2-a}.
$$

**3. Check for cancellation and identify the ROC.** If $a=-2$, the numerator and denominator match. The input-output transfer is $H(z)=1$, the impulse response is $\delta(n)$, and the ROC is the entire finite complex plane. Otherwise, the poles satisfy $z^2=a$. Their magnitude is $\sqrt{\lvert a\rvert}$ (at $a=0$, there is a double pole at $z=0$). Causality selects the exterior ROC $\lvert z\rvert\gt\sqrt{\lvert a\rvert}$.

$$
\boxed{H(z)=
\begin{cases}
1, & a=-2,\quad \text{all finite }z,\cr
\dfrac{z^2+2}{z^2-a}, & a\ne-2,\quad\lvert z\rvert\gt\sqrt{\lvert a\rvert}.
\end{cases}}
$$

**4. Check the unit circle.** If $a\ne-2$, both poles lie strictly inside the unit circle only when $\sqrt{\lvert a\rvert}\lt1$, or $\lvert a\rvert\lt1$. At $\lvert a\rvert=1$ the poles are on the unit circle and are not canceled. If $a=-2$, the external relation is $y(n)=x(n)$, so it is input-output BIBO stable despite the cancellation in the feedback realization.

$$
\boxed{\text{Input-output BIBO stable if and only if }\lvert a\rvert\lt1\ \text{or}\ a=-2.}
$$

**Internal signals are a separate question.** At $a=-2$ the ratio $V(z)/X(z)=1/(1+2z^{-2})$ still has poles of magnitude $\sqrt{2}$. The cancellation in $Y(z)/X(z)$ does not establish internal stability.

## MATLAB: Problem 12.203(c,d)

**Textbook p. 650.** For each of the following causal LTI systems, determine the poles of the given system function and whether the system is BIBO stable. The textbook suggests MATLAB's `roots` function (or `tf` and `pole`).

**(c)**

$$
H(z)=\frac{z^3-z}{z^4-1.6z^3+1.9z^2-1.2z+0.5}.
$$

**(d)**

$$
H(z)=\frac{z^2-0.4z+1}{z^4-0.3z^3-1.1z^2+0.6z-0.08}.
$$

### Idea

Check for common factors before interpreting denominator roots as poles. Neither of these two fractions has a common factor, so use the denominator coefficients in descending powers of $z$. For a **causal** rational DT system, every pole must satisfy $\lvert p\rvert\lt1$ for BIBO stability. A pole on the unit circle does not pass the test; if a computed magnitude is numerically indistinguishable from 1, check the boundary analytically rather than rounding it inward.

### Classroom fill-in

Copy the block into MATLAB and complete the two TODO lines before running it. This version uses base MATLAB.

~~~matlab
parts = {'(c)', '(d)'};
den = [1, -1.6,  1.9, -1.2,  0.5;
       1, -0.3, -1.1,  0.6, -0.08];

for k = 1:numel(parts)
    % TODO 1: Compute the roots of row k of den; store the poles in p.

    % TODO 2: Test if every pole is strictly inside the unit circle; store in stable.

    fprintf('Part %s: poles:\n', parts{k});
    disp(p);
    fprintf('BIBO stable (1 = yes, 0 = no): %d\n', stable);
end
~~~

## MATLAB: Problem 7.205

**Textbook pp. 349–350.** A zoned heating, ventilation, and air-conditioning (HVAC) system controls the temperature of one large room. Temperatures are measured in Celsius and time in minutes. Let $\theta_0$ be the room temperature at $t=0$, and let $\theta_{\mathrm{desired}}(t)$ and $\theta_{\mathrm{actual}}(t)$ be the desired and actual temperatures. The input and output are measured relative to $\theta_0$:

$$
x(t)=\theta_{\mathrm{desired}}(t)-\theta_0,\qquad
y(t)=\theta_{\mathrm{actual}}(t)-\theta_0.
$$

By definition, $y(0)=0$. The actual temperature cannot jump instantaneously, so $y(0^-)=y(0)$. Five engineers proposed these LTI transfer functions:

$$
\begin{aligned}
H_1(s)&=\frac{2.25}{s^2+3s+2.25},\qquad
H_2(s)=\frac{6.25}{s^2+2s+6.25},\qquad
H_3(s)=\frac{4}{s^2+4s+4},\cr
H_4(s)&=\frac{3.24}{s^2+0.54s+3.24},\qquad
H_5(s)=\frac{4}{s^2+4}.
\end{aligned}
$$

Plot all five step responses on the **same axes**, and plot the poles of each system. Use the plots to evaluate the designs, select a best design with justification, and identify any especially troubling designs and why. The textbook suggests `tf`, `step`, `pole`, and `stepinfo`. It suggests a maximum plot time of $1.5\beta$, where $\beta$ is the maximum settling time among the systems being compared; `SettlingTime` is the field returned by `stepinfo`. **Hint:** Start by deciding how $y(t)$ should track $x(t)$ for an ideal HVAC system.

### Idea

Build the five models from the coefficient rows. Use their poles to identify which systems can settle, then use the largest **finite** settling time to set a common plot window. A nonsettling design must still be shown on the step-response plot; it just cannot be used to set the window. A repeated pole may appear as a single marker in the pole plot. Compare final tracking, rise and settling times, overshoot, and any oscillation that does not die out. Support your choice with evidence from both plots.

### Classroom fill-in

Complete the four TODOs before running. This block requires Control System Toolbox.

~~~matlab
num = [2.25, 6.25, 4, 3.24, 4];
den = [1, 3,    2.25;
       1, 2,    6.25;
       1, 4,    4;
       1, 0.54, 3.24;
       1, 0,    4];
labels = {'H1', 'H2', 'H3', 'H4', 'H5'};
N = numel(num);
models = cell(1, N);
poles = cell(1, N);
settling = nan(1, N);

for k = 1:N
    % TODO 1: Build models{k} from num(k) and row k of den.

    % TODO 2: Find the poles of models{k} and store them in poles{k}.

    if all(real(poles{k}) < 0)
        % TODO 3: Use stepinfo on models{k}; store its SettlingTime in settling(k).

    end
end

finite_times = settling(~isnan(settling) & ~isinf(settling));
assert(~isempty(finite_times), 'Complete the TODOs for the settling designs.');
beta = max(finite_times);
t = linspace(0, 1.5 * beta, 1501);
colors = lines(N);

figure('Name', 'HVAC step responses');
ax_step = axes;
hold(ax_step, 'on');
yline(ax_step, 1, 'k:', 'HandleVisibility', 'off');
xlabel(ax_step, 'Time (min)');
ylabel(ax_step, 'Temperature change (degrees Celsius)');
title(ax_step, 'Unit-step responses');
grid(ax_step, 'on');

figure('Name', 'HVAC poles');
ax_poles = axes;
hold(ax_poles, 'on');
xline(ax_poles, 0, 'k:', 'HandleVisibility', 'off');
xlabel(ax_poles, 'Real part of s');
ylabel(ax_poles, 'Imaginary part of s');
title(ax_poles, 'Continuous-time pole locations');
grid(ax_poles, 'on');

for k = 1:N
    % TODO 4: Evaluate the unit-step response on the common vector t;
    %         store the response in y and its time samples in t_out.

    plot(ax_step, t_out, y, 'Color', colors(k,:), ...
        'LineWidth', 1.3, 'DisplayName', labels{k});
    plot(ax_poles, real(poles{k}), imag(poles{k}), 'x', ...
        'Color', colors(k,:), 'MarkerSize', 9, 'LineWidth', 1.5, ...
        'DisplayName', labels{k});
end

legend(ax_step, 'Location', 'best');
legend(ax_poles, 'Location', 'best');
axis(ax_poles, 'equal');
~~~
