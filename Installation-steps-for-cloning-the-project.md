# Installation guide

## Intro
The virtual environment is not part of the git repo. As the python version and installation location may differ between computers it does not make sense to make it part of the github repo.\
However, it may be good advice to create a backup locally.
The following steps have to be executed to create the environment

## Checking out
Check out the project on github and switch to master branch:\
&nbsp;&nbsp;&nbsp;git clone https://github.com/Brumberg/Eardrip.git \
&nbsp;&nbsp;&nbsp;cd Eardrip \
&nbsp;&nbsp;&nbsp;git checkout master\
&nbsp;&nbsp;&nbsp;git pull (not required) \

## Creating environment
As the environment is not checked in we have to create one:\
&nbsp;&nbsp;&nbsp;pip install env (maybe already installed on your machine)\
&nbsp;&nbsp;&nbsp;python -m venv venv (creates a venv folder)\
&nbsp;&nbsp;&nbsp;venv\Scripts\activate.bat
The script may not run. Patch the file by adding the . in the line for /f "token=2 delims=.:" )\
(see https://stackoverflow.com/questions/51358202/python-3-7-activate-venv-error-parameter-format-not-correct-65001-windows for some more details)

## Activate environment in PyCharm
Configure PyCharm to use the virtual environment:\
* Open Project settings (ALT+CNTRL+S)
* Choose Python Interpreter
* Choose Add (if the venv is not displayed in the chooselist)

Browse to new virtual environment, e.g.\
&nbsp;&nbsp;&nbsp;C:\users\miller\source\repos\Eardrip\venv\

Add&select it

Close dialog box

##  Executing project
Right click on main and choose "run main".\
No additional changes required.