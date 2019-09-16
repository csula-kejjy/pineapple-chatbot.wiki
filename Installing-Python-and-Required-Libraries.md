## Installing and Configuring Python 3.6.8

**The current version of our chatbot is dependent on python 3.6.8 due to requiring SpaCy 2.0.0. Installing newer versions of python will cause errors installing some libraries!**

To install python 3.6.8, [click here](https://www.python.org/downloads/release/python-368/).

If you are using a Anaconda environment, it is possible to either downgrade python or create a seperate environment to run our chatbot. To create a new environment type the following onto an Anaconda Prompt:

`conda create -n myenv python=3.6.8`
 
...where `myenv` is the name of the new environment. You can name your envrionment anything you want.

**IMPORTANT: It is important that you add python into your environmental variables if you are using Windows. The python installer will give you the option to add python onto your PATH during installation.** 

This tutorial uses the pip installer that in built in to python to download and install other libraries that are necessary. You can learn more about pip [here](https://pip.pypa.io/en/stable/). After the installation, the pip module will be outdated. To update it, type the following command onto a terminal:

`python -m pip install --upgrade pip`

To make sure you have correctly installed and added python on your PATH, open a terminal a type
`python`
If you get the following screen, GOOD.

[python-path-screenshot]

If you got an error, please make sure you have correctly added Python onto your PATH, also known as your Environmental Variables.


## Installing Required Libraries

* spacy (2.0.0) **DO NOT INSTALL THE NEWEST VERSION OR YOU WILL HAVE TROUBLE BUILDING SPACY LATER!**
* boto3
* mysql-connector-python
* nltk
* beautifulsoup4
* rake_nltk
* pprint
* awscli
* simplejson

To installing the required libraries shown above, open a terminal and type the following commands

`pip install spacy==2.0.0`  
`pip install boto3`  
`pip install mysql-connector-python`  
`pip install nltk`  
`pip install beautifulsoup4`  
`pip install rake_nltk`  
`pip install pprint`  
`pip install awscli`  
`pip install simplejson`

### Already have python installed but don't know if you have these libraries installed? 

You can type the following command on a terminal to see that libraries you have installed in your python environment:

`pip freeze`

Now just look for the libraries mentioned above!