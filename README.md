# Climate Challenge Week 0
## Setup
## Task 1: Environment Setup & Version Control

### 1. Repository & Branching Strategy
- **Initialization:** Established a local Git repository and synchronized it with the remote GitHub repository `climate-challenge-week0`.
- **Branch Management:** Adopted a branch-based development workflow. The project was initialized on a feature branch (`setup-task`) to maintain the integrity of the `main` branch during the setup phase.
- **Identity Configuration:** Configured global Git credentials (`user.name` and `user.email`) to ensure a clear audit trail for all commits.

### 2. Standardized Project Architecture
Created a modular directory structure to separate concerns, following industry best practices:
- `notebooks/`: For exploratory data analysis (EDA) and prototyping.
- `src/`: For production-ready Python scripts and utility functions.
- `scripts/`: For automation and data processing tasks.
- `tests/`: For unit tests and data validation.
- `data/`: (Local only) For housing raw and cleaned datasets.

### 3. Environment & Privacy Controls
- **Dependency Management:** Generated a `requirements.txt` file containing essential data science libraries (Pandas, Numpy, Matplotlib, Seaborn, Scipy).
- **Security & Efficiency:** Configured a `.gitignore` file to prevent the tracking of virtual environments (`venv/`), sensitive environment variables (`.env`), and large datasets (`data/`). This ensures the repository remains lightweight and secure.

### 4. CI/CD Implementation
- **GitHub Actions:** Deployed a Continuous Integration (CI) workflow via `.github/workflows/ci.yml`. 
- **Automated Verification:** The workflow automatically triggers on pushes to verify that the project environment can be built successfully, ensuring the code is reproducible across different machines.

### 5. Technical Troubleshooting & Resolution
During the setup, several technical challenges were identified and resolved:
- **Git Authentication:** Managed GitHub's move away from password-based authentication by utilizing the browser-based "Personal Access Token" (PAT) flow.
- **Directory vs. File Logic:** Corrected an initial directory-naming conflict where `.gitignore` was initially created as a folder; resolved by converting it to a hidden file to correctly apply exclusion rules.