# PUSL3123 AI And Machine Learning - Coursework
This repository contains the virtual enviorment that enables jupyter notebooks to me maintained and executed.

## Project Setup
The repository provides an `requrement.txt` and `requirements-torch.txt` file for managing dependencies. 

We use these files to create a python based virtual enviorment. 

## Prerequisites
Before starting, ensure that the following are installed:
- Git
- Python 3
- An NVIDIA GPU (Recomended)

## 1. Clone The Repository 

`cd to repository_file`
open a terminal and change directory to the folder that contains requrement.txt files and notebooks.

## 2. Create and Activate a virtual enviorment

`python -m venv projectenv`
Paste this command to the terminal : this will create a virtual enviorment named projectenv.

## 3. Activate the virtual enviorment
`.\projectenv\Scripts\Activate.ps1`

After the Enviorment is create we need to activate the specific venv. Paste this command to activte the created the projectenv enviorment.


## 4. Install the project dependencies
First, Upgrade pip version : 
```powershell
    python -m pip install --upgrade pip
```

Install the PyTorch suported CUDA 12.6 using provided using the `requirements-torch.txt`

```powershell
python -m pip install -r requirements-torch.txt --index-url https://download.pytorch.org/whl/cu126
```

Then install the remaining project dependencies:

```powershell
python -m pip install -r requirements.txt
```

## 5. Register the Jupyter kernel

Register the virtual environment as a Jupyter kernel so that it can be selected from JupyterLab:

```powershell
python -m ipykernel install --user --name pusl3123-a1 --display-name "Python (PUSL3123 A1)"
```

### 5. Launch JupyterLab

Start JupyterLab from the project directory while the virtual environment is active:

```powershell
jupyter lab
```

