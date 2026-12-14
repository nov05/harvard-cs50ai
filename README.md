# 🟢 **HarvardX CS50's Introduction to Artificial Intelligence with Python**
  
This repository contains my coursework and projects for HarvardX's CS50 AI course.

OpenCourseWare - https://cs50.harvard.edu/ai/  
CS50 on edX - https://www.edx.org/cs50  
CS50AI on edX - https://cs50.edx.org/ai  

* [My development notes](https://docs.google.com/document/d/1MoPC95gTWSvpYJuafEXufLsiOsnFecei46ErqHS7GuU)  
  - How to set up the Python environment, test, and submit  

## 👉 **Projects**

| Week | Topic | Projects | Content |
|---|---|---|---|
| 0 | Search | [Degrees](projects/0/degrees), [Tic-Tac-Toe](projects/0/tictactoe) | Search Problems, Depth-First Search, Breadth-First Search, Greedy Best-First Search, A* Search, Minimax, Alpha-Beta Pruning |
| 1 | Knowledge | [Knights](projects/1/knights), [Minesweeper](projects/1/minesweeper) | Propositional Logic, Entailment, Inference, Model Checking, Resolution, First-Order Logic |
| 2 | Uncertainty | ... | Probability, Conditional Probability, Random Variables, Independence, Bayes' Rule, Joint Probability, Bayesian Networks, Sampling, Markov Models, Hidden Markov Models |
| 3 | Optimization | ... | Local Search, Hill Climbing, Simulated Annealing, Linear Programming, Constraint Satisfaction, Backtracking Search |
| 4 | Learning | ... | Supervised Learning, Nearest-Neighbor Classification, Perceptron Learning, Support Vector Machines, Regression, Loss Functions, Overfitting, Regularization, Reinforcement Learning, Markov Decision Processes, Q-Learning, Unsupervised Learning, k-means Clustering |
| 5 | Neural Networks | ... | Artificial Neural Networks, Activation Functions, Gradient Descent, Backpropagation, Overfitting, TensorFlow, Image Convolution, Convolutional Neural Networks, Recurrent Neural Networks |
| 6 | Language | ... | Syntax, Semantics, Context-Free Grammar, nltk, n-grams, Bag-of-Words Model, Naive Bayes, Word Representation, word2vec, Attention, Transformers |

## 👉 **Files**  

All project datasets are organized by project name under `data/`.  
Datasets are stored locally under `data/` and excluded from Git.   
Get the original project files [here](https://drive.google.com/drive/folders/1PCfEn_bax8NkSC8T35WUIBfwDceXA7gi).  

```text  
harvard-cs50ai/
├── .gitignore
├── README.md
├── projects/
│   ├── 0/
│   │   ├── degrees/
│   │   └── tictactoe/
│   ├── 1/
│   │   ├── knights/
│   │   └── minesweeper/
│   └── ...
└── data/
    ├── degrees/
    │   ├── large/
    │   └── small/
    └── ...
```


## **Gradebook**  

https://cs50.me/cs50ai   
Log in with your GitHub account, then provide your edX account.   

* Submission repo - https://github.com/me50/nov05 (private)     
* View submissions for this course on https://submit.cs50.io/courses/2072  
* View all submissions on https://submit.cs50.io/users/nov05   

<img src="https://raw.githubusercontent.com/nov05/pictures/7ee03c6aa9a35646a03f514a2293262400cdec2e/harvard-cs50ai/2026-11-13%2008_05_24-.png" width=800>  


## **Python library "check50"**

https://cs50.readthedocs.io/projects/check50/en/latest/index.html   
For Windows users, install it in WSL Ubuntu.  

<img src="https://raw.githubusercontent.com/nov05/pictures/d750ed590281e811db9326cf836a3173bcbe5027/harvard-cs50ai/2026-11-13%2002_27_15-.png" width=800>  


## **VS Code configurations**

* Configuration file: `.vscode` -> `settings.json` and `ubuntu-wsl-terminal.rc`   
  - **PowerShell:** Automatically activates the Conda environment `(cs50ai)`.
  - **Ubuntu (WSL):** Automatically navigates to the project directory and activates the Python virtual environment `(.venv)`.