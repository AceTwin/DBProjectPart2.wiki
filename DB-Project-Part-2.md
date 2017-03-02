Welcome to the DBProjectPart2 wiki!

# Criteria for Choice
We chose to use the programming language Python, as it is an easy-to-use and intuitive language which we have used in previous classes. It is additionally a well-documented language on the Internet, so when we want to add further functionality we will be able to do so easily. We additionally chose Flask as the web framework due to its good documentation. We’re using Ubuntu as our OS, as we have a great deal of familiarity with it from past classes. We chose sqlite3 for our database due to its compatibility with Flask. 

# Description of Tools and Installation Procedures
## `Tools
### OS
Ubuntu 16.04.1
Check os in linux: uname -a
http://unix.stackexchange.com/questions/88644/how-to-check-os-and-version-using-a-linux-command

### Web Framework
Flask version: 0.12
Python 2.7.12
Flask	
http://flask.pocoo.org/
Flask Tutorial
	http://flask.pocoo.org/docs/0.12/tutorial/

## Setup and installation
To find the python version: 
	Python --version
https://www.liquidweb.com/kb/how-to-check-and-verify-the-version-of-python/
Install pip:
	Sudo apt install python-pip
To upgrade pip:
Pip install --upgrade pip	
Install Flask:
	Sudo pip install Flask
Install pip setuptools (optional):
Pip install -U pip setuptools
Install sqlite3
	Sudo apt install sqlite3

## Database
Sqlite3
For step 5 of the tutorial, use the command “flask initdb” and “flask run”
Run in the terminal with the export commands i.e. “export FLASK_APP=flaskr/flaskr.py”

Default credentials:
admin:password

# Life Cycle Model:
We decided to use the Waterfall Model as our life cycle model for this project. We chose it due to that we know all of the requirements up front and know that they won’t change, and therefore we won’t have to go back and redo stages of development at any point in the project. The model additionally heavily involves phases of coding, testing, and documentation, all of which we plan to focus a majority of our attention on in this project. Once we are finished with a phase, we will move to the next phase without needing to revise previous phases; this is what the waterfall model lays out, so it is naturally our model of choice. It is also a good model choice for us because we don’t have a budget or any financial risk involved. The phases are clearly designed, which is exactly what we need for this project.

Description of tests
We tested our web framework by logging in with the default credentials and created an entry. We didn’t have anything specific in mind while testing. In order to create an entry the user has to be able to log in and then enter a Title and the Text and hit submit. After creating the entry we then made sure the information submitted actually showed up in our database. The images in the above section show the entries populating our web interface.

