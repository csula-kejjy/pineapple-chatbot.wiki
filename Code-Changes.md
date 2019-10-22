Finally, there are still a few code changes required.

## ..\pineapple-chatbot\app\views.py

For **views.py**, there are three changes that are required.

* Change the **botName** parameter to correspond with the name you gave your Lex Bot on AWS  
* Change the **botAlias** parameter to correspond with the alias you gave your Lex Bot on AWS
* Change the **userId** parameter to a number. Note that if you have more than two instances running, having the same **userId** will result in conflicting issues.  

![Snippet of lines 38 - 46 in App.py](https://github.com/csula-kejjy/pineapple-chatbot/blob/master/wiki/images/app_lines_38_46.PNG?raw=true)

## ..\pineapple-chatbot\app\modules\spider\populate.py

For **populate.py**, there is only one change required.

* Change the **password** parameter to correspond with the password to your local database

![Snippet of line 6 in populate.py](https://github.com/csula-kejjy/pineapple-chatbot/blob/master/wiki/images/populate_line_6.PNG?raw=true)

## ..\pineapple-chatbot\system\credentials.py

The **credentials.py** file manages the details for the database connection.

* Change the **database_name** variable to correspond with the password to your local database
* Change the **user** variable to correspond with the username in your local database
* Change the **password** variable to correspond with the password in your local database
* Change the **host** variable to correspond with the host used in your local database. (Usually localhost)
