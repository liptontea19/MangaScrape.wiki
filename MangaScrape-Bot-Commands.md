# Bot Commands
Commands are issued in the direct message channel with MangaScrape Bot (MS Bot) and are handled asynchronously. Commands are prefixed with a **$** symbol and are either called by themselves without requiring external information, in the case of `$mangalist` and `$updates`, or called with a variable such as a link, `$search  http://...`, variables and their expected values will be stated in box brackets. Most commands involve user interaction such as message responses and **message reactions**.

## User Interactions
Certain commands require the user to supply information either through actions such as typing a specific number or reacting to an emoji attached to a bot's message. Some of these interactions are necessary to continue with a command's set of actions or optional wherein a variable in a command will have a default value assigned to it. 

Code-side, interactions are handled using the [`discord.wait_for()`](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.wait_for) coroutine from the [discord.py](https://discordpy.readthedocs.io/en/latest/index.html#) library that instructs the system to await the user's input or the [`on_reaction_add()`](https://discordpy.readthedocs.io/en/latest/api.html#discord.on_reaction_add) event handler that monitors for specific emoji reaction additions to a message that then carry out specific tasks. As `on_reaction_add()` event instructions are only made for specific types of messages but monitor **all** messages, please ensure that specific emojis are **not** added to messages they are not built to handle. These emojis are, "✅" for `$update` function. 

## Mangalist Commands
`$mangalist`:  
Brings up the user's manga reading list stored on the database and display a set number of titles at a time. 
Lists that contain more than 10 titles are divided into pages of 10 titles each, with the bot displaying 1 page at a time. Arrow forward, "▶️", and arrow backward, "◀️", emoji reactions located at the bottom of the list are used to navigate between pages. The system waits for either emoji's reaction for the next 15 seconds, after which, the `wait_for()` event ends.            