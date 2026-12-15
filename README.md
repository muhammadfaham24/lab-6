# Lab 6: Exploration and Implementation of Python Libraries

**Institute:** Institute of Industrial Electronics Engineering (IIEE)  
**Discipline/Department:** Artificial Intelligence  
**Semester:** 7th Semester  
**Lab Number:** 6  
**Lab Topic:** Python Math, NumPy and SciPy Libraries

## Overview
This lab focuses on the exploration and practical implementation of three fundamental Python libraries for scientific computing:
- `math` – built-in mathematical functions and constants
- `numpy` – multi-dimensional arrays and linear algebra
- `scipy` – scientific algorithms (statistics, optimisation, integration, etc.)

## Project Structure
```
Lab 6/
├── lab6.pdf              Original lab instructions PDF
├── requirements.txt      Python library dependencies
├── .gitignore           Git ignore patterns
├── src/                Python task scripts (task01 ... task09)
├── notebooks/          Lab6_Implementation.ipynb (executable notebook)
├── outputs/            Generated outputs:
│   ├── logs/           Execution output logs for each task
│   └── figures/        Graphs produced by the programs (6 figures)
├── report/             Lab report files:
│   ├── Lab6_Report.docx
│   ├── Lab6_Report.pdf
│   └── build_report.py  Script to generate the reports
└── README.md           This file
```

## Requirements
### Software Requirements
- Python 3.14.7 (or any Python 3.9+ version)
- NumPy 2.5.4 – numerical arrays and linear algebra
- SciPy 1.18.1 – scientific/statistical algorithms
- Matplotlib 3.11.2 – plotting and visualisation
- Jupyter Notebook + nbconvert/nbclient – interactive execution of the lab
- python-docx 1.2.0 and ReportLab 5.1.3 – report generation (DOCX / PDF)

### How to Install
```bash
# Create a virtual environment (recommended)
python -m venv .venv
.\.venv\Scripts\activate

# Install required libraries
pip install numpy scipy matplotlib jupyter nbconvert ipykernel
pip install python-docx reportlab
```

### How to Run the Programs
1. **Individual task scripts:** Navigate to the `src/` folder and run each Python file:
   ```bash
   python task01_math_library.py
   python task02_numpy_intro.py
   # ... etc
   ```
   Each script produces console output and saves figures to `outputs/figures/`.

2. **Jupyter Notebook:** Execute the notebook to run all tasks interactively:
   ```bash
   jupyter notebook notebooks/Lab6_Implementation.ipynb
   ```
   The notebook contains all nine working steps with code cells, actual execution outputs, and embedded graphs.

3. **Lab Report:** The report is already generated in both DOCX and PDF format:
   - `report/Lab6_Report.docx`
   - `report/Lab6_Report.pdf`
   These contain all nine practical tasks, Python code, actual outputs, graphs, and a results discussion section.

## Nine Practical Tasks
1. **Math Library** – `sqrt`, `sin`, `cos`, `tan`, `log`, `factorial` and constants `pi`, `e`
2. **NumPy Introduction** – Create 1D, 2D and 3D arrays; inspect `dtype`, `shape`, `ndim`, `size`
3. **NumPy Array Operations** – Element-wise arithmetic, indexing, slicing, reshaping; compare with Python lists (incl. performance timing)
4. **Linear Algebra with NumPy** – Matrix multiplication (`@`), determinant, inverse, solving linear equations
5. **SciPy Introduction** – Submodules: `scipy.constants`, `scipy.special`, `scipy.linalg`, `scipy.interpolate`
6. **SciPy Statistics** – Mean, median, standard deviation, Pearson/Spearman correlation, Shapiro-Wilk normality test; graphs
7. **SciPy Optimisation** – Minimise functions using `minimize` (BFGS) and `minimize_scalar`; local vs global minima
8. **SciPy Integration** – Numerical integration using `quad`, `simpson`, `trapezoid`, `dblquad`, cumulative integrals
9. **Practical Application** – Combine Math, NumPy and SciPy: analyse 12 months of sales data, fit quadratic model, find optimal month, integrate fitted curve for total sales

## Results Summary
- All nine tasks executed successfully with real outputs (no fabricated data)
- Figure output: 6 graphs covering list-vs-array comparison, statistics distribution, optimisation convergence, integration results, and the sales analysis application
- Key findings: NumPy ~26x faster than Python loops for vectorised operations; strong correlation (r ≈ 0.998) between advertising and sales; quadratic fit model with predicted optimum month

## Delivery Files
- `Lab6_Report.pdf` – 27-page professional lab report
- `Lab6_Report.docx` – Word-format lab report
- `Lab6_Implementation.ipynb` – Executable Jupyter notebook
- `src/task01_math_library.py` through `src/task09_practical_application.py` – Nine task scripts
- `outputs/figures/` – Six graph PNG files
- `outputs/logs/taskXX_output.txt` – Execution logs for each task

## Next Steps for GitHub
When ready to push to GitHub:
1. Initialize a Git repository: `git init`
2. Add files: `git add .`
3. Commit: `git commit -m "Initial commit - Lab 6 AI Design"`
4. Create a remote repository on GitHub and follow the push instructions

(Do not push until explicitly instructed.)