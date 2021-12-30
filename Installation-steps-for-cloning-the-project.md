# Installation guide

## Intro
The virtual environment is not part of the git repo. As the python version and installation location may differ between computers it does not make sense to make it part of the github repo.
However, it may be good advice to create a backup locally.

The following has to be executed to create the environment

## Checking out
check out the project on github and switch to master branch:
git clone https://github.com/Brumberg/Eardrip.git
cd Eardrip
git checkout master
git pull (not required)

## Creating environment
As the environment is not checked in we have to create one:
pip install env (maybe already installed on your machine)
python -m venv venv (creates a venv folder)
venv\Scripts\activate.bat (The script may not run. Patch the file by adding the . in the line for /f "token=2 delims=.:" )

## Activate environment in PyCharm
Configure PyCharm to use the virtual environment
Open Project settings (ALT+CNTRL+S)
Choose Python Interpreter
Choose Add (if the venv is not displayed in the chooselist)
Browse to new virtual environment, e.g. C:\users\miller\source\repos\Eardrip\venv
and add&select it.
Close dialog box

##  Executing project
right click on main and choose run main. 
No additional changes required.