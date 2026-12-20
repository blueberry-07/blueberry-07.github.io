---
layout: default
title: "My First Post"
date: 2026-12-19
---

# An introduction

This purpose is to show some examples of typing with markdown...

## A mathematical example

One of my favourite mathematical identities is Euler's identity (NOT):

\\[
e^{i\pi}+1=0
\\]

It is a beautiful connection between exponentials, complex numbers and geometry.

## Testing images and tables
<figure>
  <img
    src="{{ '/assets/images/fig2_2d_counterrotation_1M.png' | relative_url }}"
    alt="A landscape"
    style="max-width: 100%;"
  >
  <figcaption>
    A scientific diagram.
  </figcaption>
</figure>


| Name | Subject | Interest |
|:---|:---|:---|
| Alice | Physics | Cosmology |
| Bob | Mathematics | Number theory |
| Charlie | Biology | Genetics |

### Try downloading a file!

[Download my document]({{ '/assets/files/Nature_paper.pdf' | relative_url }})


{::nomarkdown}
\[
f(x) =
\begin{cases}
x^2, & x \geq 0, \\
-x, & x < 0.
\end{cases} \]
{:/nomarkdown}

## Here is a list

- A is Apples
- B is Bananas
- C is Cherry
- D is ...? 