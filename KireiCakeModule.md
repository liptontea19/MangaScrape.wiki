Last updated: 2021-07-03

Calling module-specific features requires the usage of the module name in front of the feature call i.e. `KireiCakeModule.aio_chapter_search2(...`. Links can only come from the https://reader.kireicake.com/series/ part of the website. The revamped Kirei Cake website does not contain the required information for the web scraper to make use of.

## Input Variables
_session_ refers to the [**aiohttp.ClientSession()**](https://docs.aiohttp.org/en/stable/client_advanced.html#client-session) object from the aiohttp python library.

## Functions
**.aio_chapter_search2(**_session_, _series_title_, _chapter_str_, _url_**)**
scrapes the webpage of _link_ to find any chapters on it that are above the _chapter_str_. Found chapters have their names, links and release dates appended to a set of lists. The 3 lists contain a maximum of 6 values each.

### Example 1
_chapter_str_ = Chapter 5  
**Manga Webpage**  
Chapter 7 Link 19-01-2021   
Chapter 6 Link 12-01-2021    
Chapter 5 Link 05-01-2021  

 returns a _Dict_type object with 

**.aio_manga_details(**_session_, _link_**)**
scrapes the webpage of _link_ and returns a _Dict_ type object with 'description', 'author', 'title' and 'chapters' fields that contain their respective values scraped from the page. 