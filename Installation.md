# Installation & How-To-Run


## Installation 

### 1. Install Python

Django is a python web framework thus having python is necessary. Python version 3.8 or higher is what is currently supported with the 4.0 version of Django. Going to the official python website: https://www.python.org/downloads/  is where you can download it officially. 

### 2. Install Django 

It is much better to download the latest version of Django for everything to run smoothly. At the current time it is Django 4.0. The easiest and recommended way is to install Django using pip. Pip is a package installer for Python. It is used to install packages from the python index. The good thing is pip already comes with python versions 3.4 or higher. 

On your command line write:
```      $ python -m pip install Django```



## How-To-Run

Once Django is installed you will be able to run the EPAS system with no struggle. 


 #### 1.	Clone epas repository using git clone:
     $ git clone https://github.com/johnayambali/EPAS-Project-.git

#### 2.	Once cloned to local repository change directory on command line to epas project:

	$ cd EPAS-Project-
	$ cd epas

#### 3.	Run epas on command line: 
	$ python manage.py runserver

#### 4.	This will produce a local host development server and an output that should look like:

```
Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

April 20, 2022 - 15:50:53
Django version 4.0, using settings 'mysite.settings'
Starting development server at **http://127.0.0.1:8000/**
Quit the server with CONTROL-C.
 ```



#### 5.	Enter link into web bar
    http://127.0.0.1:8000/

#### 6. Run 


## Requirements/Links

* https://www.python.org/downloads/
* https://docs.djangoproject.com/en/4.0/topics/install/#
* https://pip.pypa.io/en/latest/installation/








