`async def on_reaction_add(reaction, user):`  
`   if str(reaction.emoji) == "✅":`  
`      title = message.split("**")[1]`  
`      latest_chapter = message.split("\n")`  
`      latest_chapter = latest_chapter[number_of_chapters].split(":")`  
`      latest_chapter = latest_chapter[0]`  
The way that these specific lines of code work to get the **latest_chapter** value is really freaky as they are entirely dependent on the message's formatting.

## Basics of split()
The `.split(argument)` function takes