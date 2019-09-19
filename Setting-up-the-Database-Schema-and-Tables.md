Pineapple Chatbot uses MySQL to store keywords and urls that are provided by our WebCrawler. This information is stored a in database schema named chatbot_dev. The database needs to contain one table named crawler with columns for an id, set of keywords, url, and term. Here is a simple breakdown of the database structure:

**CHATBOT_DEV**
  - crawler
    - crawlerid
    - term
    - keywords
    - url

You can easily setup this database structure with the following commands, just copy & paste into an empty query and execute!

Create a database/schema called chatbot_dev:  

``CREATE SCHEMA `chatbot_dev`;``

Add a table called crawler:  

``CREATE TABLE `chatbot_dev`.`crawler` ( `idcrawler` INT NOT NULL AUTO_INCREMENT, `term` LONGTEXT NULL DEFAULT NULL, `keywords` LONGTEXT NULL DEFAULT NULL, `url` LONGTEXT NULL DEFAULT NULL, PRIMARY KEY (`idcrawler`));``