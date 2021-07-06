This article's information is outdated ever since the `on_reaction_add()` event for ✅ reaction used to handle normal text messages was removed in favor of the more stable `on_raw_reaction_add()` event used to handle embed messages.   
I am leaving this article up to remind myself that putting hours of work designing and writing a function will not always yield the best result and that there may always be better alternatives that I don't yet know. 

    async def on_reaction_add(reaction, user):   
        if str(reaction.emoji) == "✅":  
            message = reaction.message.content
            n_count = message.count('\n')
            title = message.split("**")[1]  
            latest_chapter = message.split("\n")  
            latest_chapter = latest_chapter[number_of_chapters].split(":")  
            latest_chapter = latest_chapter[0]  
The way that these specific lines of code work to get the **latest_chapter** value is really freaky as they are entirely dependent on the message's formatting instead of any less unstable results.

## Basics of split()
The `.split(separator)` method takes a string and splits it into parts using the value supplied in the brackets as the "separator", the method then returns the split up parts together in a list. For example, If I wanted to split the variable: **album_name** =  "KIDS SEE GHOST", into 3 separate words, I would call the method like this: `word = album_name.split()`. When no separator is provided while calling .split(), the separator used is space, " ".  
This provides us with the **word** list object output of ["KIDS", "SEE", "GHOST"]. 

## The on_reaction_add Event Problem    
This brings us to the main issue with the code in `on_reaction_add` that is used to handle the ✅ reaction. This reaction should only occur after [`$updates`](https://github.com/liptontea19/MangaScrape/wiki/Bot-Commands#chapter-update-command) has been called. The code that appears after the **latest_chapter** lines are used to update the **mangalist** of the user to the latest chapter found. Doing so requires two pieces of information: 1) The name of the manga being updated and 2) the latest chapter mentioned in the message. Here comes the problem, `on_reaction_add` function only supplies the system with three things, the message being reacted to, the reaction and the user who reacted to the message. The message contains the two things needed to update the value, but those two values are stuck within the same string.   
![$updates output when it finds a new update](https://raw.githubusercontent.com/liptontea19/MangaScrape/master/WebScraper%20Documentation/updates_message.png)  
As seen in this picture, the system needs to retrieve the title of the series, "Yakuza Reincarnation", and the latest chapter mentioned, "Chapter 23", but they are both stuck in the message:  
**Yakuza Reincarnation**  
1 update since your last read chapter, Chapter 22.  
Chapter 23:..." 
## Solution
This is how the message actually appears to the system:   
`"**Yakuza Reincarnation**\n1 update since your last read chapter, Chapter 22.\nChapter 23:..."`   
and is where **.split()** comes in handy. 
### Getting the Title 
Notice how **Yakuza Reincarnation** is surrounded by a double asterisk prefix, **, and as we saw earlier, **.split()** converts the string input into a list output with the different parts and that specifying a separator changes how the method splits the sentence into parts. Since we only want what is between the 1st and 2nd **'s, we can use ** as the separator. With this information, we use `message.split("**")`
to get us a list output that looks like this ["", "Yakuza Reincarnation", "\n1 update since..."]. 
We then place the 2nd element of the list into the variable **title**.
### Getting the Latest Chapter
1. Use "\n" as the .split separator, `latest_chapter = message.split("\n")` which will place the list, ["**Yakuza Reincarnation**", "1 update since your last read chapter, Chapter 22.", "Chapter 23:..."], into **latest_chapter**. 
2. We then use the variable **n_count**, which tracks the number of \n's used in the message (2), as the index number of the list, `latest_chapter[n_count]`, giving us the third element of **latest_chapter's** list: "Chapter 23:...". 
3. We now remove everything that comes after "Chapter 23" by using `.split(":")` to split the text "Chapter 23:..." and rewriting **latest_chapter** with the list ["Chapter 23", "..."]. This allows us to get "Chapter 23" by calling the first element of the list using `latest_chapter[0]` and then finally plugging that value in **latest_chapter**, turning it into a string type.  
`print(latest_chapter)`  
Output: Chapter 23
