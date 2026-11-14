# AI_and_ML_set_exercises
This is the repository for the coursework 1 that includes the set exercises of the module AI and ML 

# For devs
clone the repo and `cd` into the folder 
inside of the folder `environment.yml` is what contains the reproducable enviorment for the further projects in our module.

then run these commands on the anaconda prompt :

> python -m venv projectenv

this will create a simple python based enviorment

> .\projectenv\Scripts\Activate.ps1

Now activate the above created enviorment 

![alt text](image.png)

when the enviorment is activated it would look something like this...

now upgrade the pip version if needed.

> python -m pip install --upgrade pip

`After install the CUDA driver based pytorch`

> python -m pip install -r requirements-torch.txt --index-url https://download.pytorch.org/whl/cu126 

run this command.

after around 2.6GB download make sure you have downloaded cuda inside the correct enviorment 

then run this : 

> python -m pip install -r requirements.txt

`After all the above executions now the important part ipykernel`

> python -m ipykernel install --user --name pusl3123-a1 --display-name "Python (PUSL3123 A1)"


then run jupyter lab 
> jupyter lab


## :) well done enviornment is all set.

now run the `CUDA_health.notebook`

![alt text](image-1.png)


