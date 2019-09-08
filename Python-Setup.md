# Python Setup Guide
Welcome to the setup guide for python on the Multimode Sensor Platform. This guide makes sure you have everything you need in your python environment to get your project up and running. It concentrates on making sure you have a python virtual environment to ensure you use the correct python version, packages and libraries. Furthermore, it ensures that nothing in this project will contaminate or break anything on your system. 

First lets make sure you have the tools and libraries for creating your virtual environment. 

## Installing Your Virtual Environment
To install your virtual environment tools do:

```bash
   $/>  sudo pip install virtualenvwrapper
```

## Setup Your Local Directory and Environment Variables
Your virtual environment is really a separate directory with a local python distribution in the directory you create for your project. Each project will have it's local copy of python and the libraries and packages it uses. Hence never mixing up with other packages and libraries in other projects.
For this we have created a **virtual environment** directory where our projects and virtual environments go.
First create a directory to hold your virtual environments:

```bash
   $/> mkdir virutal env
```

In your **.bashrc** file add the following lines. Make sure you replace **<your-home-dir>** with the home dir on your machine.

```bash

# Added to get virtualenvwrapper working properly. 
# See: https://virtualenvwrapper.readthedocs.io/en/latest/

# My machine has virtual environments here.
export WORKON_HOME=/home/<your-home-dir>/virtalenv

# Where projects will reside. I have my projects also in my virtual environment
export PROJECT_HOME=/home/<your-home-dir>/virtalenv

# I've gone for a generic virtualenvwrapper and not down to individual user so my virtualenvwrapper 
# lives in here. If you have gone through the 'user' route you would have put it here: 
# source $HOME/.local/bin/virtualenvwrapper.sh

source /usr/local/bin/virtualenvwrapper.sh
```

Now make sure all this works. Run your **.bashrc** file again with:

```bash
   $/> source .bashrc
```


