## Installing and Configuring Python

To install python, you can download the installer directly from [Python's main website](https://www.python.org/downloads/). You may also download python by installing [Anaconda](https://www.anaconda.com/distribution/), an open source python environment for machine learning that also comes with a lot librares pre-installed that may or may not be used in the future. For the entirety of this tutorial, we will use not be using anaconda however, the following commands can be used through the Anaconda CMD. This terminal has everything setup as you need it.

**IMPORTANT: It is important that you add python into your environmental variables if you are using Windows. The python and anaconda installer both and options to add python onto your PATH during installation.** 

This tutorial uses the pip installer that in built in to python to download and install other libraries that are necessary. You can learn more about pip [here](https://pip.pypa.io/en/stable/). After installation, the pip module will be outdated. To update it, type the following command onto a terminal:

`python -m pip install --upgrade pip`

After installing python, to make sure you have correctly installed and added python on your PATH, open a terminal a type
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

One other requirement to install the libraries without any errors is [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/free-developer-offers/), mainly for its C++ Build Tools. It's also a great IDE.

To installing the required libraries shown above, open a terminal and type the following commands

`pip install spacy==2.0.0`  
`pip install boto3`  
`pip install mysql-connector-python`  
`pip install nltk`  
`pip install beautifulsoup4`  
`pip install rake_nltk`  
`pip install pprint`  

### Already have python or anaconda installed but don't know if you have these libraries installed? 

You can type the following command on a terminal to see that libraries you have installed in your python environment:

`pip freeze`

Now just look for the libraries mentioned above!

