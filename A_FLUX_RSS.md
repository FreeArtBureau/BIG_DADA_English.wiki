## Working with data from RSS web links.

RSS (Rich Site Summary) is a web data format that contains textual summarised information, often called a feed or web feed. This format is used predominantly for publishing news headlines or latest blog articles and is a common means for sending and getting updates in real time from a web site as content is modified or added. The standard file format for RSS feeds is XML, (Extensible Markup Language) which basically means that data is stored in a series of customised element tags. Syntax is similar to HTML, using markup '<>' to structure the information. 

In the first sketch, [A_RSS_Reader_01](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/A_RSS_Reader_01.pde), we use Processing's XML class to load a web address (an RSS feed) and then parse the retrieved data using the classes various methods. Here's a snippet example of XML from this first sketch. We are looking to retrieve a list of all news headlines. 

```xml
<channel>
...
 <item>
  <title>Heseltine warns of Tory EU civil war</title>
  <description>Lord Heseltine says David Cameron would be a "laughing stock" if he allowed cabinet ministers a     free vote in the EU referendum.</description>
  <link>http://www.bbc.co.uk/news/uk-politics-35150356#sa-ns_mchannel=rss&amp;ns_source=PublicRSS20-sa</link>
  <guid isPermaLink="false">http://www.bbc.co.uk/news/uk-politics-35150356</guid>
  <pubDate>Mon, 21 Dec 2015 09:45:53 GMT</pubDate>
 </item>
...
</channel>
```
First, to get to the content we wish to access, we use the following command in Processing, XML[] title = rss.getChildren("channel/item/title"); which enables us to navigate to the content found in between the <title> tags. XML is structured in a tree data structure with tags denoting various content and within each there can be child elements. We therefore have 'parent' tags and 'children' tags. The function .getChildren enables us to grab and store all content found within the title tag, placing this neatly in an XML array object (named title). 

From here it is just a matter of using a FOR loop to iterate through the stored data, retrieve it and do what we wish. In the above example, we display the news headline in the graphics window. 

In the example, [B_RSS_Reader_Wikipedia](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/B_RSS_Reader_Wikipedia.pde), we access information from Wikipedia, getting data for the latest modifications to articles or for specific articles. Note that the method of accessing this data is exactly the same as in the first example above. However, we now have a number of different addresses we can query, each with different data to be retrieved. Another example can be seen with the next sketch which queries Delicious, a bookmark management service. Delicious is actually quite a nice service to peruse some data. The documentation is clear and neatly presented and there's some interesting data to grab that can give us information about what a user has book marked and the tags associated.

We are going to develop a few sketches which look specifically at Delicious feeds. The method is a little more complicated but this will give us more flexibility later in how we store and have access to all the data available for a feed. In the following examples, we use a custom class called 'DeliciousTag' which will be used to store all the information we want in one simple object. This is practical, because once we have parsed the various data and stored it in the object, we can access it from just one call to the object as opposed to having two, three, four or more separate variables. 

###D_RSS_Delicious_01

In this sketch notice the class DeliciousTag which has 3 fields : tag, url, and count. These will be used for storing our data. The method for accessing our data and storing it in these three fields is the following: First, we create an array of 'tags'. In setup(), we grab our data and store it in a XML array object. From here, we iterate the XML array and grab the three XML objects for each child in the file structure. Notice the use of .getChild(String) to access the necessary data. From here we declare three new variables and assign our data by using the .getContent() method for each XML object. Finally, we initialise our tags array and add all three variables. As we are in a loop, we will fill our array with all our necessary data. 

###D_RSS_Delicious_02 & 03

These sketches which were written by [David Bouchard](http://www.deadpixel.ca) are show how this first sketch can be developed to make a simple visualisation of the tag data. One major development in these sketches, is the addition of the DeliciousAPI class which now manages both connecting to the RSS feed and grabbing the necessary data. Notice that our little DeliciousTag class is used as a return method in this new class, demonstrating a powerful way of how classes work together in Java. 

  

 

 