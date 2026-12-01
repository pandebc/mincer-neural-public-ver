# mincer-neural-public-ver
Neural Network that improves on the Mincer earnings function regression

## Recommended setup
Python 3.15.1 on Windows 11 (x64):
```
py -3.15 -m venv .venv # creates a virtual environment called `.venv` in your current dir
.venv\Scripts\activate # activates environment
pip install numpy pandas matplotlib statsmodels scikit-learn jupyterlab # installs packages
pip freeze > requirements.txt # saves list of dependencies to `requirements.txt`
```

Miniconda 26.9.4-0 with Python 3.14 on Windows 11 (x64):
```
conda create -n myenv python=3.14
conda activate myenv
conda install -c conda-forge numpy pandas matplotlib statsmodels scikit-learn jupyterlab
conda env export > environment.yml
```
