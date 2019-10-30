# Python Setup Guide
Welcome to the setup guide for python on the Multimode Sensor Platform. This guide makes sure you have everything you need in your python environment to get your project up and running. It concentrates on making sure you have a python virtual environment to ensure you use the correct python version, packages and libraries. Furthermore, it ensures that nothing in this project will contaminate or break anything on your system. 

First lets make sure you have the tools and libraries for creating your virtual environment. 

## Prerequisites
We assume you are running a typical linux distribution. We are using:
* Linux Ubuntu Xenial 16.04 or later.
* Default Python 2.7.12 (on Ubuntu 16.04)
* Python 3 installed on your machine. You can check this with:

```bash
   $\>  /usr/bin/python3.6 --version
   Python 3.6.9
```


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
   $/> mkdir virutalenv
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

## Creating Your Virtual Environment
Now you have everything installed and setup to create your python virtual environment. Lets create a project to hold all your work and set a specific python version for the project. 
We will be using python 3. Python 3 may already be setup on your machine but not active and used. You can check this in our **prerequisites** section above.

In the example below we have used *multimode_sensor_platform* as the name of the project. Please use the name you wish to call your project instead.
Create your project using the command:

```bash
   $/> mkvirtualenv --python=/usr/bin/python3.6 multimode_sensor_platform
   Running virtualenv with interpreter /usr/bin/python3.6
   Using base prefix '/usr'
   New python executable in /home/nherriot/virtalenv/multimode_sensor_platform/bin/python3.6
   Also creating executable in /home/nherriot/virtalenv/multimode_sensor_platform/bin/python
   Installing setuptools, pkg_resources, pip, wheel...done.
   virtualenvwrapper.user_scripts creating /home/nherriot/virtalenv/multimode_sensor_platform/bin/predeactivate
   virtualenvwrapper.user_scripts creating /home/nherriot/virtalenv/multimode_sensor_platform/bin/postdeactivate
   virtualenvwrapper.user_scripts creating /home/nherriot/virtalenv/multimode_sensor_platform/bin/preactivate
   virtualenvwrapper.user_scripts creating /home/nherriot/virtalenv/multimode_sensor_platform/bin/postactivate
   virtualenvwrapper.user_scripts creating /home/nherriot/virtalenv/multimode_sensor_platform/bin/get_env_details
   (multimode_sensor_platform) nherriot@Zenbook-UX32A ~/virtalenv/multimode_sensor_platform $
```

You should notice that you have an '**active**' virtual environment. In the shell output it will show that your virtual environment is called **(multimode_sensor_platform)**. You can check python is now at version 3.6 and being run from inside your new project directory by typing the python --version command and using the '**which**' command like:

```bash
   (multimode_sensor_platform) nherriot@Zenbook-UX32A ~/virtalenv/multimode_sensor_platform $ python --version
   Python 3.6.9
   (multimode_sensor_platform) nherriot@Zenbook-UX32A ~/virtalenv/multimode_sensor_platform $ which python
   /home/nherriot/virtalenv/multimode_sensor_platform/bin/python
```

Now you are set to go! :-) 
