## Working with data from RSS web links.

RSS (Rich Site Summary) is a web data format that contains textual summarised information, often called a feed or web feed. This format is used predominantly for publishing news headlines or latest blog articles and is a common means for sending and getting updates in real time from a web site as content is modified or added. The standard file format for RSS feeds is XML, (Extensible Markup Language) which basically means that data is stored in a series of customised element tags. Syntax is similar to HTML, using markup '<>' to structure the information. 

<<<<<<< HEAD
In the first sketch, [A_RSS_Reader_01](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/A_RSS_Reader_01.pde), we use Processing's XML class to load a web address (an RSS feed) and then parse the retrieved data using it's various methods. Here's a snippet example of XML from this first sketch. We are looking to retrieve a list of all news headlines. 
=======
###[A_RSS_Reader_01](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/A_RSS_Reader_01.pde) 
In the first sketch, we use Processing's XML class to load a web address (an RSS feed) and then parse the retrieved data using it's various methods. Here's a snippet example of XML from this first sketch. We are looking to retrieve a list of all news headlines. 
>>>>>>> FETCH_HEAD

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
XML is a tree data structure made up of a collection of nodes. That is to say, there is a hierarchical structure with tags denoting a root level, called the parent node followed by subtrees of children. Content is therefore contained in a nested structure of parent and children tags. 

In Processing we use the .getChildren() method to grab all content found within a node and then the .getContent() method for retrieving the specific content.


<<<<<<< HEAD
[B_RSS_Reader_Wikipedia](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/B_RSS_Reader_Wikipedia/B_RSS_Reader_Wikipedia.pde)
=======
###[B_RSS_Reader_Wikipedia](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/B_RSS_Reader_Wikipedia.pde)
>>>>>>> FETCH_HEAD
Retrieves information from Wikipedia, getting data for the latest modifications to articles or for specific articles. 

###[C_RSS_Reader_Delicious](https://github.com/FreeArtBureau/BIG_DADA_English/tree/master/A_FLUX_RSS/C_RSS_Reader_Delicious/C_RSS_Reader_Delicious.pde) 
Delicious is a bookmark management service with a neat API for grabbing data on user's bookmarks and associated tags. All sketches that follow with regards to Delicious develop a specific class for storing and accessing tag data. 

The last four sketches for this chapter on RSS feeds demonstrate Yahoo weather data and grabbing images from XML.  
  

 

 