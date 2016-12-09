# Linux Usage Instructions:


## NOTE: DjangoSourceControl was developed in windows using visual studio. However it works perfectly well under linux as well. 


The reccomended method of using django source control is within a python virtual environment. Below are instructions on how to setup a virtual enviornment and then run the django test server for djangosourcecontrol


## # Setup Virtual enviornment to run the test server

open a terminal and navigate to %where you put the dsc files%/DjangoSourceControl/server
Run the following commands to create a virtual environment

### // optional steps if you already haven't installed python3
sudo apt-get install python3
sudo apt-get install python3-pip

### // optional update pip
sudo pip3 install --upgrade pip

### // install virtualenv pip package
pip3 install virtualenv

### // Make the folder and create our virtualenv
virtualenv serverenv
source serverenv/bin/activate
pip3 install django
pip3 install djangorestframework
pip3 install djangosourcecontrol

### //Finally run the server
python3 manage.py runserver

### // Open up a web browser and navigate to
http://127.0.0.1:8000/

## Note: The test server comes with three sample users.  

username:passwords are listed here:
admin:jello
daniel:jello
jamie:jello

## ### The site consists of serveral pages:
http://127.0.0.1:8000/ or http://127.0.0.1:8000/home/
- The home page, contains different links depending on superuser status.

### http://127.0.0.1:8000/login/
- The login page, contains a link to the register page

### http://127.0.0.1:8000/home/register
- The registration page where new users are created with the can_add_permission by default

### http://127.0.0.1:8000/djangosourcecontrol/
- The project list page. Displays all public projects and projects created by the logged in user.
- Note: superuser can see all projects
- Note: users with the can_add_project permission, have an additonal button which spawns a modal to create new projects.

### http://127.0.0.1:8000/djangosourcecontrol/PK/
- PK is an integer that represents a projects primary key.  
- Projects display contain a collection of files as well as each file containing a collection of versions.  This page allows for the creation of new files, and new versions. The project and files can each be marked as private, limits visibility to only the owner of the project and superusers. 
- Each file may have the most recent version compiled and the results displayed.
- Each project may mark one file as the startup, which if the user has the can_run_project permission can have its startup file executed and the results displayed.

### http://127.0.0.1:8000/admin/
- The admin page allows manual manipulation of the django users, groups, projects, files, and versions.
- NOTE: There is currently no way to remove a project, file, or version from the public controls. Only a superuser may remove project, file, or versions and it must be done through the admin pages.
