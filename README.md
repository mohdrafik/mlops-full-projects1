## here I will write down all the steps how I proceed for the mlops complte project end-end steps:

## First I created project directory: mlops_p2 (mlops-project2):

## 1. Create and enter the project root directory
```python
    mkdir mlops_p2
    cd mlops_p2
```
## 2. Initialize Git version control
```python
    git init
```
## 3. Create and activate the Python virtual environment
```python
    python3 -m venv .venv
    source .venv/bin/activate  ## Note: Use `.venv\Scripts\activate` if on Windows
```
## 4. Create the GitHub Actions CI/CD directories
```python
    mkdir -p .github/workflows     # The -p (parents) flag automatically creates any necessary parent directories (like data/) and prevents the command from failing if the folders already exist.
```
## 5. Create core configuration files
```python
    touch .gitignore requirements.txt README.md
```
## 6. Create data and artifact directories
```python
    mkdir -p data/raw data/processed
    mkdir artifacts
    mkdir notebooks
```
## 7. Create the source code directory and its specific files
```python
mkdir src
    touch src/__init__.py
    touch src/data_prep.py
    touch src/train.py
    touch src/evaluate.py  
```
## 8. Create deployment directories and files
```python
    mkdir -p deployments/sagemaker deployments/kserve deployments/flask_api
    touch deployments/flask_api/app.py
```
## 9. Open the project in VS Code
```python
    code .
```
---
1. Initialize DVC (Data Version Control)
- Since you have a data/ folder and an artifacts/ folder, Git shouldn't track them. You need DVC for that.

dvc init
2. Populate your .gitignore
- Merely creating the .gitignore file isn't enough; you need to tell Git what to ignore immediately so you don't accidentally commit massive data files or your virtual environment.
```python
    echo ".venv/" >> .gitignore
    echo "__pycache__/" >> .gitignore
    echo ".DS_Store" >> .gitignore
```
3. Tell DVC to track your Data and Artifacts
- Once you add actual data to your folders, you will need to track them with DVC and ignore them in Git.
```python
    dvc add data/
    dvc add artifacts/
```
4. Add a Dockerfile (Optional but Recommended)
- In your terminal, you created deployments/flask_api.py and deployments/app.py. Standard practice is to group the API code into its own folder and include a Dockerfile for containerization.

- touch deployments/flask_api/Dockerfile
--- 







































---
## References (Research + Industry):

### Documentation:
- [DVC docs](https://doc.dvc.org/start)
- [MLflow docs](https://mlflow.org/docs/latest/)
- [FastAPI docs](https://fastapi.tiangolo.com/)

---
