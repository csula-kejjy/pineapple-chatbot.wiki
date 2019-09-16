The chatbot uses MySQL to store keywords and urls that are provided by our WebCrawler. To download and install MySQL, [click here](https://dev.mysql.com/downloads/windows/installer/8.0.html).

After installing mySQl, we will need to setup a database and two tables. Follow these steps:

Create a database/schema called chatbot_dev:  
``CREATE SCHEMA `chatbot_dev`;``

Add a table called crawler:  
``CREATE TABLE `chatbot_dev`.`crawler` ( `idcrawler` INT NOT NULL AUTO_INCREMENT, `term` LONGTEXT NULL DEFAULT NULL, `keywords` LONGTEXT NULL DEFAULT NULL, `url` LONGTEXT NULL DEFAULT NULL, PRIMARY KEY (`idcrawler`));``

Open the **`populate.py`** and **`app.py`** file and change line 6 and line 11 respectively, to reflect the your local MySQL profile created earlier during installation. 