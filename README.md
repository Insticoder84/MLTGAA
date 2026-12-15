<div align="center">

# 🧠 Machine Learning Techniques (MLT) — Practice Portal

**An interactive, zero-dependency MCQ & Exam Simulation portal covering Weeks 1–10.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![KaTeX](https://img.shields.io/badge/KaTeX-Math_Rendering-329999?style=for-the-badge)](https://katex.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

## ✨ Features

- **📚 Complete 10-Week Question Bank:** 42 curated questions covering all graded assignment topics from Week 1 through Week 10.
- **🎯 Dual Study Modes:**
  - **Practice Mode:** Instant answer validation with step-by-step mathematical explanations.
  - **Exam Mode:** Full simulated test environment with a live timer, question navigator, and a week-by-week accuracy breakdown upon submission.
- **∑ Crisp Mathematical Typesetting:** Powered by [KaTeX](https://katex.org/) for clean rendering of matrices, vectors, norms, kernels, and probability distributions.
- **📊 Embedded Vector Diagrams:** High-DPI inline SVG plots for projections, concentric clustering, Beta distributions, convex subgradients, impurity curves, and SVM boundaries.
- **⚡ Single-File Architecture:** Everything lives inside `mlt-quiz-portal.html`—no build tools, backend servers, or `npm install` required.

---

## 📖 Curriculum Coverage

| Week | Core Topics Covered |
| :--- | :--- |
| **Week 1** | Vector Projections, Residues, Reconstruction Error, Covariance Matrices & PCA |
| **Week 2** | Kernel Validity, Mercer's Condition, Polynomial Kernels & Kernel PCA |
| **Week 3** | Lloyd's Algorithm, K-Means Convergence, Voronoi Diagrams & K-Means++ |
| **Week 4** | Maximum Likelihood Estimation (MLE), Beta-Bernoulli Priors & EM for GMMs |
| **Week 5** | Linear Regression, Gradient Descent, SGD & Kernel Regression |
| **Week 6** | Ridge Regression, Subgradients & $k$-Fold / Leave-One-Out Cross-Validation |
| **Week 7** | $k$-Nearest Neighbors ($k$-NN), Entropy, Information Gain & Decision Trees |
| **Week 8** | Generative vs. Discriminative Models, Naive Bayes & Gaussian Naive Bayes |
| **Week 9** | Perceptron Convergence Bounds, Linear Separators & Logistic Regression |
| **Week 10** | Hard-Margin & Soft-Margin SVMs, Dual Formulation, Support Vectors & Kernel SVMs |

---

## 🚀 Quick Start & Hosting

### Run Locally
1. Download `mlt-quiz-portal.html` (rename it to `index.html` for web hosting).
2. Double-click the file to open it in any modern browser.

### Deploy Publicly (Free)
Because this portal is a static single-page app, you can host it publicly in seconds:

- **GitHub Pages:**
  1. Create a new public repository on GitHub.
  2. Rename `mlt-quiz-portal.html` to `index.html` and upload it alongside this `README.md`.
  3. Go to **Settings → Pages**, select the `main` branch, and click **Save**.
- **Netlify / Vercel:**
  1. Drag and drop the folder containing `index.html` onto [Netlify Drop](https://app.netlify.com/drop) or import your GitHub repo into [Vercel](https://vercel.com/).

---

## 🛠️ Adding More Questions

To expand the question bank, open `mlt-quiz-portal.html` in any text editor, locate the `const QUESTIONS = [...]` array inside the `<script>` tag, and append a new object following this structure:

```javascript
{
  week: 10,
  type: "mcq", // Use "mcq" for single-choice or "msq" for multiple-select
  q: "Your question text with inline math like $w^T x + b = 0$.",
  options: [
    "Option A",
    "Option B",
    "Option C",
    "Option D"
  ],
  answer: [0], // Zero-based index of the correct option(s)
  explanation: "Step-by-step rationale shown after answering."
}
```
