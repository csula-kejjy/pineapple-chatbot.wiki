## Main.py

The **`main.py`** file uses a WebCrawler to gather important keywords from the \<h1>\, \<h2>\, \<strong> HTML elements. Any "**unimportant**" words such as "the", "a", "is", "it", and so on will be filtered out. This table stores an array of the keywords, terms, and url into a python dictionary and then exports this information onto a text file named crawledDict.txt. The urls of each crawled page is given in crawled.txt.

## Populate.py

The **`populate.py`** file uses the information extracted by the WebCrawler and inserts it into the database and table that was created earlier. 

## App.py

Finally the **`app.py`** file then uses the information in the database that was inserted by **`populate.py`**. This information is primary used by our custom spaCy model which takes a set of keywords and returns a url that best suits the information the user may be seeking. However, before this is done the Amazon Lex Chatbot will first attempt to identify a intent and respond if a intent is triggered. Otherwise, it will return a generic message along with spaCy url.

## Building the code

Run the main.py file. **Be wary that this task takes well over an hour to build.** The repository includes the extracted information from this task so that you do not need to do this.

`python main.py`

Run the populate.py file. 

`python populate.py`

Run the App.py file. This will launch the application through [http:\\\\localhost:3000](http:\\localhost:3000).

`python app.py`

On a separate terminal, navigate to the **react-app** folder and type:

`npm start`

It will notice that there is a service already running on port 3000 and ask if you want to start the service through another port. Proceed to run it on another port.

FINISHED!

