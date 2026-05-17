# Monty Hall Monte Carlo Simulator - Interactive Browser App
A single-file, browser-based Monte Carlo simulation of the Monty Hall Problem, built with vanilla HTML, CSS, and JavaScript. Developed as part of a Decision Models course project (BANA 4095), this app runs thousands of trials in real time and visualizes the probability convergence of Stay vs. Switch strategies.

**Features:**
* Adjustable trial count (1,000 - 100,000) and simulation speed via sliders
* Live line chart showing Stay and Switch win rates converging over time
* Real-time win percentage stats for both strategies
* Progress bar tracking simulation completion
* Run and Reset controls with smooth state management
* Coffee-themed UI built with Chart.js

**Tech Stack:**
* Vanilla HTML / CSS / JavaScript
* Chart.js via CDN for live charting
* Font Awesome for icons

**Usage:**
* Open MonteCarloSimulationGemini.html in any modern browser. Hit Run and watch the Switch strategy converge toward 66.6% while Stay settles at 33.3%.

**Key Insight:**
* Switching doors wins 2/3 of the time because your initial pick is wrong 2/3 of the time - and the host always reveals a goat. The simulation visually confirms this as trial count increases.

**WebApp Preview:**
<img width="1920" height="1026" alt="Screenshot 2026-05-17 at 2 02 30 PM" src="https://github.com/user-attachments/assets/8571fd68-90cf-4a5d-b5c5-72a192e249ca" />
