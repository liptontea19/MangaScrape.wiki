# MangaScrape
MangaScrape is a [web-scraping](https://en.wikipedia.org/wiki/Web_scraping) bot that searches [manga](https://en.wikipedia.org/wiki/Manga) websites for information on manga and updates on series that a user has on their reading list. 

![The MangaScrape Discord Bot responding to a command](https://raw.githubusercontent.com/liptontea19/MangaScrape/master/WebScraper%20Documentation/search_function.png)
## Project Objectives
- Provide a convenient tool that allows manga readers to check for and receive the latest updates to manga series that exist on different websites all in one place - [Discord](https://en.wikipedia.org/wiki/Discord_(software)).
- Have an easily readable and maintainable reading list of manga that is directly accessible from the Discord chat, anywhere and anytime.
- Design a bot that interacts with users in a straightforward way and contains essential features that help to enhance the first two objectives.

## Features
### Mangalist
The **Mangalist** stores 4 pieces of information on each manga series in the list: the manga title, the manga website's name, the user's chapter progress and a link to the web page. This information is used for scraping for new chapter updates without an API. Manga information can be added, modified and deleted from the list through the use of bot commands.     

### Search Command
Providing a link to a supported manga site's webpage will instruct the bot to find information from the page such as the author's name or the total number of chapters. The scraped information is then displayed to the user as a message from the bot.

### Update Notifier
Information stored on the Mangalist is used to check web pages for any new updates to manga that the user follows and notifies them if so with a direct link to read the found chapter. 

## Infrastructure
MangaScrape's frontend is a Python Discord Bot that handles user commands and displaying of information, 
and a MongoDB database backend that is used to store the user's reading list. MangaScrape uses [aiohttp](https://docs.aiohttp.org/en/stable/), an asynchronous HTTP client, to receive the webpage information which is fed into [Beautifulsoup](https://en.wikipedia.org/wiki/Beautiful_Soup_(HTML_parser)), an html parser, to fetch specific pieces of information.
