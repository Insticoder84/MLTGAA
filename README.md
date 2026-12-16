# Machine Learning Techniques (MLT) — Interactive Quiz (Weeks 1–10)

An interactive, single-file web quiz covering all **97 questions** from Weeks 1 to 10 of the Machine Learning Techniques graded assignments. Built for self-paced practice and exam preparation with full math rendering and visual diagrams.

🔗 **Live Demo:** `https://<your-username>.github.io/<your-repo-name>/` *(replace with your GitHub Pages URL)*

---

## Features

- **Complete Coverage:** All 97 questions organized by Week (Weeks 1–10) plus an **All Weeks** combined mode.
- **Multiple Question Types:** Supports Single-Choice (**MCQ**), Multiple-Select (**MSQ**), and Numerical Answer Type (**NAT**) inputs with decimal-tolerance grading.
- **Practice & Exam Modes:**
  - **Practice Mode:** Instant answer checking with step-by-step explanations.
  - **Exam Mode:** Timed/full-attempt simulation graded all at once upon submission.
- **Scorecard & Review:** Per-week progress tracking, overall score breakdown, and a **Review Missed Questions** filter.
- **Rich Math & Visuals:** Client-side LaTeX rendering via **KaTeX** and custom inline **SVG diagrams** for plots, decision trees, and Voronoi diagrams.
- **Zero Build Setup:** Everything runs in a single self-contained HTML file—no backend, database, or bundler required.

---

## Topics Covered

| Week | Topics |
| :--- | :--- |
| **Week 1** | Projections, Residues, Covariance Matrix & Principal Component Analysis (PCA) |
| **Week 2** | Kernel Functions, Kernel Matrix & Kernel PCA |
| **Week 3** | K-Means (Lloyd's Algorithm), Voronoi Diagrams & K-Means++ |
| **Week 4** | Maximum Likelihood Estimation (MLE), Bayesian Estimation & EM Algorithm (GMM) |
| **Week 5** | Linear Regression, Gradient Descent, SGD & Kernel Regression |
| **Week 6** | Ridge Regression, Sub-gradients & Cross-Validation |
| **Week 7** | k-Nearest Neighbors (k-NN), Decision Trees (Entropy/IG) & Linear Classifiers |
| **Week 8** | Generative Models & Naive Bayes (Bernoulli & Gaussian) |
| **Week 9** | Perceptron Algorithm, Mistake Bounds & Logistic Regression |
| **Week 10** | Support Vector Machines (Primal/Dual, Hard/Soft Margin & Kernel SVM) |

---

## Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` (or `mlt-quiz.html`) directly in any modern web browser.

---

## Hosting on GitHub Pages

1. Rename `mlt-quiz.html` to `index.html` in the root of your repository so it loads automatically at your base URL.
2. Push your files (`index.html` and `README.md`) to your GitHub repository.
3. Go to **Settings → Pages** in your repository.
4. Under **Build and deployment → Source**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then click **Save**.
6. Your quiz will be live at `https://<your-username>.github.io/<your-repo-name>/` within a minute or two.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript**
- **[KaTeX](https://katex.org/)** for fast mathematical typesetting
- **Inline SVG** for geometric plots and diagrams

---

## Disclaimer

This project is intended strictly for personal study, revision, and educational practice.
