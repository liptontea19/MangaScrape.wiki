Last updated: 2021-07-03

Calling module-specific features requires the usage of the module name in front of the feature call i.e. `KireiCakeModule.aio_chapter_search2(...`. Links can only come from the https://reader.kireicake.com/series/ part of the website. The revamped Kirei Cake website does not contain the required information for the web scraper to make use of.

## Input Variables
_session_ refers to the [**aiohttp.ClientSession()**](https://docs.aiohttp.org/en/stable/client_advanced.html#client-session) object from the aiohttp python library.

# Functions
## aio_chapter_search2(_session_, _series_title_, _chapter_str_, _url_)
Scrapes the webpage of _link_ using the BeautifulSoup html parser to find any chapters on it that are above the selected chapter (_chapter_str's_ value) in the list order. Found chapters have their names, links and release dates appended to a set of lists. The 3 lists contain a maximum of 6 values each.

### Example 1
_chapter_str_ = Chapter 5  
**Manga Webpage**  
Chapter 7 | Link | 19-01-2021   (1st element in list)  
Chapter 6 | Link | 12-01-2021   (2nd element in list)  
Chapter 5 | Link | 05-01-2021  

Stores the values and information on Chapter 6 and 7 into the 3 lists.  
chapters = ["Chapter 7", "Chapter 6"]  
chp_links = ["Link to Chapter 7", "Link to Chapter 6"]  
release_date = ["19-01-2021", "12-01-2021"] 

If there are more than 6 chapters found from the newest chapter at the top of the list to the point where _chapter_str_ is, the function will stop appending values to the list until it reaches the selected chapter. Once the selected chapter has been reached, the 3 values above the chapter overwrite the last 3 elements in each list. This results in the lists containing the 3 latest chapters and the 3 closest chapters to _chapter_str_ value.

### Example 2 
_chapter_str = "Chapter 05"  
**Manga Webpage**  
Chapter 20 | Link | 2021-03-30  1st Element in List  
Chapter 19 | Link | 2021-03-23  2nd   
Chapter 18 | Link | 2021-03-16  3rd  
Chapter 17 | Link | 2021-03-09    
:    
Chapter 08 | Link | 2021-01-05  4th  
Chapter 07 | Link | 2020-12-29  5th  
Chapter 06 | Link | 2020-12-22  6th  
Chapter 05 | Link | 2020-12-15  

Returns a _Dict_type object containing the _chapters_, _chp_links_ and _release_date_ lists, 
{

}

## aio_manga_details(_session_, _link_)
scrapes the webpage of _link_ and returns a _Dict_ type object with 'description', 'author', 'title' and 'chapters' fields that contain their respective values scraped from the page. 