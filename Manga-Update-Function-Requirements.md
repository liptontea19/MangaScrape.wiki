As chapter (the value that stores the number of the latest chapter that the user has read) can be modified by the user directly. A set of requirements for the update function has been drawn up to deal with any errors that can occur due to a user entering an incorrect piece of information or the website not having the chapter the user specified. 
## General Requirements for update function
- A Dict object is always returned at the end of the function. 
- Object should always have a 'status' field specifying whether the update function was successful in retrieving information
- If the function manages to find new chapters available, the chapter numbers and links to the chapters should be added to the Dict object in an array in the 'chapters' and 'value' fields respectively and 'update_count' should have a value specifying how many new chapters were found

## Chapter Input and Chapter List Error Handling
The function should be able to handle input and chapter list cases specified below. 

Able to handle inputs that:
- contain special characters (@, #, ?)
- are outside of the selected manga's available chapter set.

Able to handle chapter lists
- with a broken sequence due to missing chapters
- that do not list chapters in a proper sequence e.g. [1, 2, 3, 2.8]

Able to handle if chapter number has decimals e.g. Chapter 82.5

## chapters and value list value requirements
- Value for chapters must be consistent with the website's naming schema. e.g. Website: "#048" chapters = ["#048"]
- 'value' values must always contain a clickable hyperlink in the text that follows Discord API's style of embedded hyperlinks. e.g. "[Read here]({chapter link})"
- If there is useful information such as chapter name or release date available, it should be displayed in the chapter update message's description
- No more than 6 elements should be present in 'chapters' and 'value' lists by the end of the function to avoid bogging up the user's update feed with unnecessary information, if there are more than 6 updates found, display the first and last 3 updated chapters found.

## Status requirements
- There are only 3 statuses: Up to date, Update found and Failure. 'status' should only be one of the three in string format as the system handles the manga object differently based on them

