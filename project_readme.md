<div align="center">

# 🧠 Machine Learning Techniques (MLT) — Interactive Practice Portal

**A sleek, self-contained web-based MCQ quiz & exam simulator covering Weeks 1–10 of Machine Learning Techniques.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![KaTeX](https://img.shields.io/badge/KaTeX-Math_Typesetting-008080?style=for-the-badge)](https://katex.org/)
[![Zero Dependencies](https://img.shields.io/badge/Build-Zero_Dependencies-4F46E5?style=for-the-badge)](#)

[Features](#-key-features) • [Curriculum Coverage](#-curriculum-coverage-weeks-110) • [Quick Start](#-quick-start) • [Public Deployment](#-free-public-deployment) • [Customization](#-customization)

</div>

---

## ✨ Overview

The **MLT Interactive Practice Portal** transforms static graded assignment PDFs into a responsive, public-ready web application. Designed with a single-file architecture (`mlt-quiz-portal.html`), it requires **no backend, no database, and no build step**—making it effortless to share with classmates or host publicly for free.

---

## 🚀 Key Features

- **Dual Study Modes:**
  - **Practice Mode:** Instant answer validation with step-by-step mathematical derivations revealed immediately upon selection.
  - **Exam Mode:** Full exam simulation where answers remain hidden until submission, followed by a comprehensive **week-by-week accuracy breakdown**.
- **Publication-Quality Math Rendering:** Powered by **KaTeX** to cleanly display matrices, norms, kernels, summations, and probability distributions.
- **Crisp Embedded Vector Diagrams:** Custom inline SVGs illustrating geometric projections, concentric clustering, Beta distributions, subgradient kinks, impurity curves, sigmoid functions, and SVM datasets.
- **Topic Filtering & Question Palette:** Filter questions by individual week (`W1`–`W10`) or practice all 42 questions together with a live question navigator and keyboard arrow support (`←` / `→`).
- **100% Responsive & Zero-Build:** Styled with Tailwind CSS and Google Fonts (`Inter` & `JetBrains Mono`) for desktop, tablet, and mobile browsers.

---

## 📚 Curriculum Coverage (Weeks 1–10)

| Week | Core Topics Covered | Questions |
| :--- | :--- | :---: |
| **Week 1** | Orthogonal Projections, Residues, Covariance & PCA Compression | 3 |
| **Week 2** | Kernel PCA, Polynomial Feature Spaces & Dual Eigen-Projections | 2 |
| **Week 3** | $K$-Means Clustering, Centroid Updates & $K$-Means++ Initialization | 2 |
| **Week 4** | Maximum Likelihood (MLE), Beta-Bernoulli Conjugate Priors & GMM (EM) | 3 |
| **Week 5** | Linear Regression, Least Squares Orthogonality & Kernel Regression | 4 |
| **Week 6** | Ridge Regression, Subgradients, Leave-One-Out CV & Matrix Eigenvalues | 5 |
| **Week 7** | $k$-Nearest Neighbors ($k$-NN), Decision Trees, Entropy & Information Gain | 4 |
| **Week 8** | Naive Bayes Parameter Counting, Gaussian NB & Conditional Independence | 5 |
| **Week 9** | Perceptron Convergence Bounds (Novikoff) & Logistic Regression Sigmoid | 6 |
| **Week 10** | Hard/Soft-Margin SVM, Primal/Dual Formulations & Polynomial Kernel SVMs | 8 |
| **Total** | **Complete 10-Week Graded Assignment Bank** | **42** |

---

## 💻 Quick Start

### Run Locally
1. Download `mlt-quiz-portal.html` to your computer.
2. Double-click the file to open it directly in any modern web browser (Chrome, Firefox, Edge, Safari).

### Project Structure
```text
├── mlt-quiz-portal.html   # Complete self-contained app (HTML + Tailwind + KaTeX + SVG + Question Bank)
└── README.md              # Project documentation
```

---

## 🌐 Free Public Deployment

Because the entire portal lives inside a single `.html` file, you can publish it online in under 2 minutes:

### Option 1: GitHub Pages
1. Create a new public repository on [GitHub](https://github.com).
2. Upload `mlt-quiz-portal.html` and rename it to `index.html`.
3. Go to **Settings → Pages**, set the source branch to `main` (`/root`), and click **Save**.
4. Your public quiz will be live at `https://<your-username>.github.io/<repo-name>/`.

### Option 2: Netlify Drop (Fastest)
1. Rename `mlt-quiz-portal.html` to `index.html` inside a folder.
2. Drag and drop the folder onto [Netlify Drop](https://app.netlify.com/drop) to get an instant public URL.

### Option 3: Vercel
1. Place `mlt-quiz-portal.html` (renamed to `index.html`) in a folder and run `npx vercel` in your terminal, or import your GitHub repository on [Vercel](https://vercel.com).

---

## 🛠️ Customization

Want to add more questions or update explanations? Open `mlt-quiz-portal.html` in any code editor and locate the `QUESTIONS` array inside the `<script>` tag:

```javascript
{
  id: 43,
  week: 10,
  topic: "Support Vector Machines",
  question: "Your LaTeX-formatted question here: $\\|w\\|^2$",
  options: [
    "Option A",
    "Option B",
    "Option C",
    "Option D"
  ],
  answer: 0, // Zero-based index of the correct option (0 = A, 1 = B, 2 = C, 3 = D)
  explanation: "Step-by-step solution shown after answering."
}
```

---

<div align="center">
  <sub>Built for interactive Machine Learning study and public web hosting.</sub>
</div>