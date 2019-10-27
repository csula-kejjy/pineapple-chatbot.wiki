## Overview

There are two runnable systems in this repository. 

### The web crawler and database

The folder named _**spider**_ contains our web crawler which is responsible grabbing text from **Cal State La's** entire domain and storing it into a database. It works in two parts.  

The first is grabbing the text from each page and storing it into a dictionary that is saved locally as a text file. This is done by _**spider.py**_.  

The second part is then using that text file to import the data into a database. This is done by _**populate.py**_.   

This means ideally, you would want to run _**spider.py**_ to first generate the text file, and then run _**populate.py**_ to import the data into the database before attempting to run the application. We have included the dictionary file with all the data needed so that you don't have to run it yourself, since it can take several hours. 

### The application

If everything before this step was done correctly, then running the application is very simple. Just open a terminal window and navigate to the root folder and use the following command:

`python manage.py runserver`