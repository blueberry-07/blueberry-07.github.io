---
layout: default
title: Two ways of generating electromotive force
date: 2026-12-20
permalink: /post-02/
---

# Two ways of generating electromotive force

This will be my first physics-related post, and it is also a great chance for me to practice markdown, equations and figures.  Here's hoping this goes well. 

## Introduction

In this article, I wish to discuss a subtle point in the learning of electromagnetism for secondary school students.  As we do not explicitly talk about Maxwell's equations, the result is that there seems to be two different ways of viewing electromagnetic induction.  You might have learnt before what two cases generate an electromotive force (emf) in electromagnetic induction, the first being when a conductor cuts field lines (or sometimes called motional emf), and also when the magnetic flux through a loop change with time.  We get **Faraday’s law**, 

{::nomarkdown}
\[ \varepsilon = \left | \frac{\mathrm{d}\Phi_B}{\mathrm{d}t} \right |  \]
{:/nomarkdown}

However, there will be scenarios where both perspectives of electromagnetic induction will be applicable, which is the case of a loop moving in space.  In this case, the wires of the loop will cut field lines, and the loop itself will have also a change in flux.  Then, which view is correct?  The answer is that both should have the same answer for \\(\varepsilon\\), and the amazing thing here is that we can exploit this as a trick to find some properties for the field. 

## A tricky falling loop problem
### Problem
A single circular wire loop of radius \\(r = 0.2 \text{ m}\\) falls \\(h = 0.4 \text{ m}\\) in time \\(T = 0.5 \text{ s}\\) and the magnetic flux through the loop changes as shown.  Estimate its weight if it is falling at a constant speed.  The resistance of the loop is \\(R = 5 \text{ }\Omega\\).  Neglect air resistance. 

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig1.png' | relative_url }}"
    alt="Falling loop visual for problem"
    style="max-width: 100%; width: 550px; display: block; margin: 0 auto;"
  >
</figure>

### Strategy
Let me use this problem to illustrate what I mean when I said there are two approaches to viewing electromagnetic induction.

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig2.png' | relative_url }}"
    alt="Two ways of generating emf, illustrated"
    style="max-width: 100%; width: 500px; display: block; margin: 0 auto;"
  >
</figure>

If we think about the change in magnetic flux through the loop, the graph gives us a pretty clear answer that \\( \Delta \Phi_B =  4 - 20 = -16 \text{ Wb}\\). Then, the emf induced is 

{::nomarkdown}
\[ \varepsilon = \left | \frac{\Delta \Phi_B}{T} \right | = \frac{16}{0.5} = 32 \text{ V}  \]
{:/nomarkdown}

Alternatively, think of the fact that as the loop falls, the circumference of the loop traces the curved surface of a cylinder (think of a soap film), as shown above.  If the magnetic field produced has component \\(B_{\perp}\\) that goes radially out from the axis of symmetry, then the flux through this cylindrical surface is: (note, here we assume that the magnetic field is approximately constant, which can be justified because we are moving in a short time period)

{::nomarkdown}
\[ \Delta \Phi_B = BA = B_{\perp} (2\pi rh)  \quad \Rightarrow \quad B_{\perp} = \frac{\Delta \Phi_B}{2\pi r h}  \]
{:/nomarkdown}

Notice that this \\(\Delta \Phi_B\\) will then be divided by time to get the emf.  However, this expression involves \\(B_{\perp}\\), an unknown despite us obtaining earlier an exact value of \\(\varepsilon = 32 \text{ V}\\).  Then, from the fact that these two should give the same answer, we can instead go backwards and find \\(B_{\perp}\\), in terms of the previously obtained \\(\Delta \Phi_B\\).

Why does it matter that we consider these two perspectives?  We will see from how we shall answer this question. 

### Solution
The idea of the question is to:
1. find the emf of the loop 
2. find the average current through the loop
3. use the formula \\(F_B = ILB_{\perp} \\) to find the magnetic force
4. from Newton’s 1st law that it is falling at constant speed to conclude that weight \\( W = F_B \\).  

Note that there is no way of solving questions without finding \\(B_{\perp}\\), and it is only through \\(B_{\perp}\\) that the force can be found.  Since the length of the loop is \\( L = 2\pi r\\) and the current is \\(I = \varepsilon / R\\) (Ohm’s law), we can find 

{::nomarkdown}
\[ F_B = ILB_{\perp} = \left ( \frac{\varepsilon}{R} \right ) (2\pi r) \left (  \frac{\Delta \Phi_B }{2\pi r h} \right ) = \frac{\Delta \Phi_B \varepsilon}{R h} = \frac{(16)(32)}{(5)(0.4)} = 256 \text{ N.}  \]
{:/nomarkdown}

Therefore, the weight is approximately \\( \boxed{W = 256\text{ N}}\\) as well.  

### Remark

Note that as drawn from the diagram, the magnetic field certainly is not pointing radially outwards from the central axis, but why have we depicted so here?  
This is because we only care about the radial component of magnetic field.  According to \\( F_B = ILB_{\perp} \\), only the magnetic field component perpendicular to the loop, that is radial, comes into the equation.  And this is precisely the component that contributes to the magnetic flux (those that are parallel to the axis do not cut through the curved surface traced by the loop circumference).

Therefore, we see that by considering the equivalence of these two methods, we can obtain some information about the magnetic field.  In fact, in physics, it is more natural to understand why these two methods of electromagnetic induction give the same result.  This is (obviously) out-of-syllabus for high school students, but is quite an interesting statement about magnetic fluxes, from Maxwell's equation.

## Magnetic flux through a closed surface
Consider the following scenario: an arbitrary loop moving in space, and we select the two moments in time: \\( t \\) and \\( t + \Delta t \\).  If the time separation \\(\Delta t\\) is fairly small, this looks like a prism with the loops as the bases and the side surface being that traced out by the perimeter of the loop. 

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig3.png' | relative_url }}"
    alt="Gauss law demonstrated"
    style="max-width: 100%; width: 500px; display: block; margin: 0 auto;"
  >
</figure>

Then, if we consider Faraday’s law applied to the change in flux \\(\Delta \Phi_B = \Phi_B (t + \Delta t) - \Phi_B(t)\\)  versus the flux through the side surface \\( \Delta \Phi_B  = \Phi_{B,S} \\), then since they should yield the same emf, we should get (they have the same time interval \\(\Delta t\\) so no need to care about that):

{::nomarkdown}
\[ |\Phi_B (t+\Delta t) - \Phi_B (t)| = |\Phi_{B,S}| \]
{:/nomarkdown}

Next, if we think about Lenz’ law, if we have flux going out from sides, this yields the same direction of current as if the flux through the loop is decreasing, we can add back the signs into the equation to get:

{::nomarkdown}
\[ -[\Phi_B (t+\Delta t) - \Phi_B (t)] = \Phi_{B,S} \quad \Rightarrow \quad  \Phi_B (t) = \Phi_B (t+\Delta t) + \Phi_{B,S}  \]
{:/nomarkdown}

Finally, if we think about the whole closed volume in the diagram above, whatever flux into the volume \\( \Delta \Phi_B (t) \\) gets out either through the sides or the bottom surface.  Suppose we define the signs such that flux out of the volume is positive while flux into the volume is negative, we can say that the **net flux through the whole volume is zero**! You can apply this argument to any closed surface by drawing arbitrary loops.

In electromagnetism, this is called **Gauss’s Law for Magnetism**, which states that for any volume the next flux is zero.  This also means that magnetic fields are divergenceless, i.e. \\( \nabla \cdot \mathbf{B} = 0\\).   

## Amother example involving a DC motor

Let me illustrate this with one more example, this time a more conceptual question.  

### Problem
The following shows a single rectangular wire loop *ABCD* placed between two magnets.  The magnets are circular so that a radial field is produced.  The loop *ABCD* is rotated at a constant angular velocity \\(\omega \\), and the output voltage across *XY* is recorded using an oscilloscope.

Sketch a graph showing the magnetic flux through the loop as a function of time.

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig4.png' | relative_url }}"
    alt="DC motor problem picture"
    style="max-width: 100%; width: 550px; display: block; margin: 0 auto;"
  >
</figure>

### Strategy & Solution
The key point of a radial field produced by a circular magnet is that the magnetic field is always perpendicular to the coil at the edges *AB* and *CD*.  Now, the difficult part to visualise is that we don’t really know at what angle the magnetic field exactly cuts through the surface of the coil at other places, and this angle varies across the coil area.  

However, the trick we can use is from earlier:  the change in flux through a loop is exactly the same in magnitude as the **flux through the surface swept by the edges of the coil**.  The edges *AD* and *BC* sweep an area that is parallel to the faces of the slabs, so there is no flux through them, but the edges *AB* and *CD* sweep each an arc of a cylindrical surface, as shown below:

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig5.png' | relative_url }}"
    alt="DC motor sweep geometry"
    style="max-width: 100%; width: 550px; display: block; margin: 0 auto;"
  >
</figure>

Recall earlier that the magnetic field is constant, and *AB* is always perpendicular to it.  Therefore, the flux through this surface is just \\(B \\) times the area of this surface (suppose the dimensions of the rectangle are 
\\( 2a \times 2b \\)):
 
Furthermore, since the loop is rotated at a constant angular velocity, \\( \omega \\), so the angle of the loop \\( \theta \\) increases linearly.  If we assume that the initial flux through *ABCD* is zero (this is arbitrary), then the flux through it at any time is just a linear graph.  

Of course, once the coil reaches \\( \theta = 90 \\)°, then the flux will start going the other way, and we get a decreasing curve.  Overall, we get this zig-zag curve as shown below.  

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig6.png' | relative_url }}"
    alt="DC motor solution picture"
    style="max-width: 100%; width: 650px; display: block; margin: 0 auto;"
  >
</figure>

Alternatively, a way to think about this is through the relationship between emf and flux.  The coil cuts the field lines at a constant rate and at a constant angle, so we should expect the magnitude of the emf to be a constant, except for the sign changing at regular intervals.  

Since the emf is the rate of change of flux, this means that the rate of change of flux is constant, so the flux should be a straight line when plotted against time.  When the sign of \\(\varepsilon \\) changes, this means that the flux is at maximum or minimum, so we also recover the same result.

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post02/fig7.png' | relative_url }}"
    alt="DC motor solution alt picture"
    style="max-width: 100%; width: 800px; display: block; margin: 0 auto;"
  >
</figure>

This method relies on you remembering that the emf induced has a constant magnitude, plus some intuition on rates of change.  However, it is quite efficient as well.  

<span style="color:#77736c; font-size:13px">1.43</span>