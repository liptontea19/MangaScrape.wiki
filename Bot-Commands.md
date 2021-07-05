Commands are issued in the direct message channel with MangaScrape Bot (MS Bot) and are handled asynchronously. Commands are prefixed with a **$** symbol and are either called by themselves without requiring external information, in the case of `$mangalist` and `$updates`, or called with a variable such as a link, `$search  http://...`, variables and their expected values will be stated in box brackets. Most commands involve user interaction such as message responses and **message reactions**.

## User Interactions
Certain commands require the user to supply information either through actions such as typing a specific number or reacting to an emoji attached to a bot's message. Some of these interactions are necessary to continue with a command's set of actions or optional wherein a variable in a command will have a default value assigned to it. 

Code-side, interactions are handled using the [`discord.wait_for()`](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.wait_for) coroutine from the [discord.py](https://discordpy.readthedocs.io/en/latest/index.html#) library that instructs the system to await the user's input or the [`on_reaction_add()`](https://discordpy.readthedocs.io/en/latest/api.html#discord.on_reaction_add) event handler that monitors for specific emoji reaction additions to a message that then carry out specific tasks. As `on_reaction_add()` event instructions are only made for specific types of messages but monitor **all** messages, please ensure that specific emojis are **not** added to messages they are not built to handle. These emojis are, "✅" for `$update` function. 

## Mangalist Commands
`$mangalist`:  
Brings up the user's manga reading list stored on the database and displays a set number of titles and information at a time in alphabetical order. 
Lists that contain more than 10 titles are divided into pages of 10 titles each, with the bot displaying 1 page at a time. Arrow forward "▶️", arrow backward "◀️", and OK "🆗" emoji reactions located at the bottom of the list are used to navigate between pages and view extra information.   
The system waits for any of the three emoji's reaction for the next 15 seconds, after which, the `wait_for('reaction_add)` event ends. The 🆗 emoji is used to start a `wait_for('message')` event for the user to input the number of the manga in the list to view extra information on it. Currently, the viewing of extra information follows a similar process to `$search` where the link to the manga is fed into the **.aio_manga_details** function to scrape for details from the manga's webpage and the information is outputted to the user as an Embed message. 

`$editlist`:  
Functions similarly to `$mangalist` but allows the user to modify the details of a manga series stored on the list using the **update_one()** PyMongo function.   

`$delmanga`:  
Functions similarly to `$mangalist` but allows the user to select a manga series to remove from the list.

## Adding Manga Commands
`$addmanga`:  
Adds a manga to the list by asking the user to fill in 4 required pieces of information: title, source name, chapter read & page link. This command supports adding manga from any site.  

`$search [link]`:    
Uses the **link** to navigate to the web page and then scrape and display information to the user. The user is then given the option to add the manga to their list and specify the chapter read.  
Currently supports: CatManga.  
## Chapter Update Command
`$updates`:  
Refers to the user's mangalist stored on the database and navigates to the manga's website to check for any new chapters. When a new chapter is found, the bot will message the user the new chapter's name and link and add a "✅" reaction to the bottom of the message. Clicking the ✅ reaction will mark it as read and update the manga title's [**chapter_read**](https://github.com/liptontea19/MangaScrape/wiki/Database-Structure#mangalist) value to the newest chapter.       