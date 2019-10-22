## Django

Pineapple Chatbot is built using the Django framework, a full stack application. It is installed as a python library later in this tutorial. [Click here](https://www.djangoproject.com/) to read its documentation.

## Microsoft Visual Build Tools / Microsoft Visual Studio Community

SpaCy 2.0.0, a machine learning python module requires installing the [Microsoft Visual C++ Build Tools](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16). Make sure to select the **Desktop development with C++** workload in the **Visual Studio Installer**. 

The C++ build tools can also be installed through [Microsoft Visual Studio Community](https://visualstudio.microsoft.com/vs/community/), just open the **Visual Studio Installer**, select **Modify**, and click **Desktop development with C++**.

![Visual Studio Installer](https://github.com/csula-kejjy/pineapple-chatbot/blob/master/wiki/images/visual_studio_installer_build_tools.PNG?raw=true)

## Python / Anaconda

Python 3.6.8 is currently required to build and run the ChatBot. You can download [Python 3.6.8 through Python.org](https://www.python.org/downloads/release/python-368/). If you are using an Anaconda Environment, you can either (1) downgrade the 'base' environment to Python 3.6.8 or (2) create a separate environment within Anaconda with Python 3.6.8. 

1. `conda install python=3.6.8`  
2. `conda create -n yourenvname python=3.6.8`  

If you are **NOT** installing Python through Anaconda, you will need to add Python onto your PATH. You can inquire this [forum to get a walk through](https://superuser.com/questions/143119/how-do-i-add-python-to-the-windows-path). Anaconda users can just open a **Anaconda Prompt** to execute any python commands.

To confirm you have correctly added Python onto your path, open a terminal and type in `python`. If you get the following text, you are GOOD. Otherwise, check to make sure you have setup up your PATH correctly.

![Python PATH](https://github.com/csula-kejjy/pineapple-chatbot/blob/master/wiki/images/initial_python_installation_to_path.PNG?raw=true)

## MySQL

Pineapple Chatbot uses a open-source webcrawler to gather information from the California State University Los Angeles' webpages and store them into a database. Pineappple Chatbot is based on MySQl and is required to run, you can [download the community version of MySQl on their website](https://dev.mysql.com/downloads/windows/installer/8.0.html). The installation can be a handful but Pineapple Chatbot does not require any specific configuration. If you require assistance, please consult their [manual online](https://dev.mysql.com/doc/refman/8.0/en/installing.html).