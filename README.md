# climate-challenge-week0

## Ethiopia COP32 Climate Analytics Project - Week 0 Setup

This repository contains the initial setup for the EthioClimate Analytics project, supporting Ethiopia's preparations for hosting COP32 in 2027.
 
### Local Environment Setup

To set up and run this project locally, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/climate-challenge-week0.git
    cd climate-challenge-week0
    ```
    *(Replace `your-username` with your actual GitHub username)*

2.  **Create and Activate a Python Virtual Environment:**
    It's highly recommended to use a virtual environment to manage project dependencies.

    **Using `venv` (recommended):**
    ```bash
    python -m venv venv
    # On Windows:
    .\venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```
    Your terminal prompt should now show `(venv)` indicating the environment is active.

    **Using `conda` (alternative):**
    ```bash
    conda create -n climate-challenge python=3.9
    conda activate climate-challenge
    ```

3.  **Install Dependencies:**
    With your virtual environment activated, install all required Python packages:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Deactivate the Virtual Environment (when done working):**
    ```bash
    deactivate
    ```

### Continuous Integration (CI)

This project uses GitHub Actions for basic Continuous Integration. The workflow defined in `.github/workflows/ci.yml` automatically runs `pip install -r requirements.txt` and `python --version` on every push to the `main` or `setup-task` branches to ensure the environment can be set up correctly.

---
*(You can add more sections here later as the project develops, e.g., "How to Run Analysis," "Data Sources," etc.)*