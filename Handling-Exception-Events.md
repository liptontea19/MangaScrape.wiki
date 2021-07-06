With a program that involves user text inputs and connections to the web, there will eventually be a point in time where an unexpected value is fed into a function or a connection fails. The purpose of exception handling is to ensure the program will continue to run smoothly while informing the required parties that there is an issue at hand. The steps listed below are what I consider a must in handling every exception event. 

This article will focus on exception handling in Python, not error handling, there is a subtle difference between both which you can read more about [here](https://www.datacamp.com/community/tutorials/exception-handling-python).
## Code Example:  
```
1| list = ["value 1", "value 2", "value 3"]
2| index_num = (user input)    
3| try:  
4|     value = list[index_num]
5| except IndexError as error:
6|     print(str(error) + "Your input is not within the range of list.")
7| else:
8|     print(value)
```

## 1. Finding PEA (Possible Exception Area)
The first step in handling exceptions is identifying areas in the code where they can and will occur at and the types of exceptions they can cause. Exceptions can be found in three ways: 
1. By the developer testing their own code
2. A tester finding it during code test runs 
3. An end user finding it while using the program.  
 
Finding the PEA's allows us to prepare for future problems and write code that is able to deal with them accordingly. PEA's can occur during run-time when the program is being executed and adverse system parameters or invalid input data is processed.
### PEA Example 
Line 4 of the example code, `value = list[index_num]` is a PEA. As the list contains 3 elements, any **index_num** value less than 0 or higher than 2 will attempt to access an element that doesn't exist and cause an IndexError to occur. As the **index_num** value is taken from a user input, the IndexError can occur when a user inputs a value outside of the abovementioned index range, such as 5, and is a form of run-time error caused by invalid input data.     
## 2. Try-Except Statement
So now that we know the PEA, the type of exception that it can cause and how it can be caused, we can move on to writing code that will handle it. Place the PEA in a **try** statement and add an **except** statement below it with the type of exception that it will catch. During run-time when an exception occurs in the **try** statement block, the program will skip the rest of the code in it and jump to the except statement block with the matching exception handler. 

Sometimes, a single PEA can produce multiple exceptions, in those cases, writing multiple except statements to handle the different exceptions for the same try statement will be necessary to prevent any issues. 
### Try-Except Statement Example:
```
try:
    <PEA's code> 
except [exception type]:
    <Exception handler code>
```
## 3. Exception Handler Code 
The except statement should always have a way of communicating to the user and developer that an exception has taken place, failure to do so will allow the problem to go unnoticed and unsolved. 
### Example of a Situation 
A user entered a value for **index_num** that is not within the range of **list**. If the program does not notify the user that their input is incorrect, the user may not know what they may have done wrong and continue taking the same actions as before. By informing the user, "Your input is not within the range of **list**.", the user will take a moment to check if their input is correct and try once more, thus preventing the issue from again.
### An Except statement in action 
```
except IndexError as error:
     print(str(error) + "Your input is not within the range of list.")
```
## 4. Preventing Issues After try-except
Run-time exceptions events may prevent code further down the line from running properly as they may require the PEA's code to be successfully executed. To prevent those issues from occurring, the program should only allow the rest of the code to occur if the **try** statement was executed successfully by using an **else** statement to contain the code that depends on it. If the **try** statement fails, only the code that is not in the **else** statement will run which might involve ending a process early. 

Another important aspect of try-except is the need to run clean-up commands that may used to free up resources whether the **try** statement was successful or not. This can be done with the **finally** statement block.  
### Statement Event Flow
```
try:
    PEA Code to be run
except:
    Code that runs if PEA code fails and causes an exception 
else:
    Code that runs if PEA code successfully ran
finally:
    Code that runs regardless of PEA code completion status
```
### Else Statement Example
```
try:
   value = list[index_num]
...
else:  
    print(value)
```
Since accessing the data stored in **value** requires no IndexError exception from occurring, we put the `print(value)` statement inside **else**.
If you would like to read more detailed explanations about the usage of exception handlers give this article a look, [Python Exceptions: An Introduction](https://realpython.com/python-exceptions/#exceptions-versus-syntax-errors). If you want to know more about the different kinds of exceptions that you can encounter in Python, [Exception and Error Handling in Python](https://www.datacamp.com/community/tutorials/exception-handling-python). 
## References
SearchSoftwareQuality (2007). Definition of Error Handling. Retrieved from 
[url](https://searchsoftwarequality.techtarget.com/definition/error-handling)