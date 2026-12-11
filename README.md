∫ Riemann Studio

An interactive calculus, trigonometry, and graphing working model by Yuvraj.

🔗 Live demo: https://yuvrajprogrammer.github.io/Riemann-studio/

About

Riemann Studio is an interactive visual playground for exploring how Riemann sums, definite integrals, trigonometric waves, and mathematical functions connect. It keeps three dedicated modes separate so you can focus on one workflow at a time:

✏️ Freehand Mode (Home): Draw any shape with your mouse or finger (or choose a preset). Open paths snap shut automatically, and vertical Riemann rectangles estimate the area live over a grid with unnumbered $X$ and $Y$ axes.

🌊 Trig Lab: Explore trigonometric waves ($\sin, \cos, \tan, \csc, \sec, \cot$) with controls for amplitude ($A$), frequency ($B$), phase ($C$), radian bounds $[a, b]$, and a directly draggable Unit Circle angle ($\theta$) handle that projects onto the wave and its Riemann slices.

∫ Graphing Calculator: Plot multiple expressions side by side, pan and zoom the coordinate plane, drag integration limits $a$ and $b$ directly on the $X$-axis, adjust auto-detected parameter sliders, and compute definite integrals across elementary and special functions.

$$\text{Area} \approx \sum_{i=1}^{n} f(x_i^*) \cdot \Delta x, \qquad \int_a^b f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*) \cdot \Delta x$$

Features

Freehand Mode

✏️ Draw any shape freehand, with automatic closing of open curves and sweep animation

🧭 Clean grid with toggleable unnumbered $X$ and $Y$ axes and optional grid lines

⭐ Preset shapes (Circle, Heart, Star, Hump) with exact reference areas

🔍 Hover over any rectangle to inspect its width, height, and area in square units ($\text{u}^2$)

📉 Live Error % vs Rectangles mini-graph showing convergence as $n$ increases

Trig Lab

🌊 All six trigonometric functions: $\sin$, $\cos$, $\tan$, $\csc$, $\sec$, and $\cot$

🎯 Directly draggable angle handle on the Unit Circle plus an angle ($\theta$) scrubber and auto-rotate toggle

🎚️ Sliders for Amplitude ($A$), Frequency ($B$), Phase ($C$), and integration bounds $a$ and $b$ in $\pi/4$ steps

📖 Built-in How It Works guide covering Unit Circle projections, positive/negative signed Riemann slices, and antiderivative rules

Graphing Calculator

➕ Multi-function expression sidebar with + Add Function, curve visibility/color toggles, and a ∫ Integrate This selector

🎛️ Automatic parameter sliders (with play/oscillate toggles) for variables like $a$, $b$, $c$, or $k$

🖱️ Desmos-style pan, zoom, draggable $a$ and $b$ limit handles on the $X$-axis, root/intercept markers, and hover coordinate snapping

🧠 Math parser supporting implicit multiplication (2x, x sin(x)), factorials (n!), hyperbolic/inverse trig, and special functions (gamma, erf, zeta, lambertw, besselj, sinc, ei, li) plus a touch math keypad

Shared Riemann Controls

🔢 Adjustable rectangle count from $n = 1$ to $300$, plus ▶ 1 → 300 growth animation

📐 Five sampling methods: Left, Mid, Right, Lower, and Upper sums

How It Works

Freehand Polygons: Drawn points form a closed polygon; even-odd vertical scan lines determine the height intervals inside each slice $\Delta x$, compared against a 3000-slice reference or exact preset area.

Trigonometric Integrals: Slices above the $X$-axis contribute positive area and slices below contribute negative signed area (with asymptote clamping on $\tan$, $\csc$, $\sec$, and $\cot$), compared against numerical quadrature.

Function Integrals: Selected expressions are sampled over $[a, b]$ using the chosen Riemann method and compared against a high-resolution Simpson's rule reference.

Try This

Freehand: Pick Circle, set the method to Mid, and press ▶ 1 → 300 while watching the Error % vs Rectangles graph drop.

Trig Lab: Switch to 🌊 Trig Lab, grab the glowing white point on the Unit Circle to drag $\theta$, and compare Left, Right, Lower, and Upper sums on $\sin$ or $\cos$.

Graphing Calculator: Switch to ∫ Graphing Calculator, drag the a and b handles along the $X$-axis, or test a special function like gamma(x) or besselj(0, x).

Run Locally

Open the HTML file (Reimann Studio.html or index.html) in any modern web browser. No installation, server, or build step is required.

Built With

Plain HTML, CSS, and JavaScript using the HTML5 Canvas API in a single standalone file with no external runtime dependencies.

Author

Yuvraj (Yuvrajprogrammer)

GitHub: @Yuvrajprogrammer

© 2026 Yuvraj. All rights reserved.

Keywords: calculus working model, Riemann sum calculator, Riemann integral, trigonometry unit circle, definite integral, graphing calculator, area under a curve, interactive math project.
