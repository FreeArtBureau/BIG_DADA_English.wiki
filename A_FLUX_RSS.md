## Working with data from RSS web links.

RSS (Rich Site Summary) is a web data format that contains textual summarised information, often called a feed or web feed. This format is used predominantly for publishing news headlines or latest blog articles and is a common means for sending and getting updates in real time from a web site as content is modified or added. The standard file format for RSS feeds is XML, (Extensible Markup Language) which basically means that data is stored in a series of customised element tags. Syntax is similar to HTML, using markup '<>' to structure the information. 

*NB 2017 > RSS is being used less and less. Many companies now provide APIs for grabbing data. I'll eventually port some of these sketches to APIs. I've started with Yahoo Weather. I'll keep the sketches as documentation and write a list with links to all new sketches below. 

### [A_RSS_Reader_01](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/A_FLUX_RSS/A_RSS_Reader_01/A_RSS_Reader_01.pde) 
In the first sketch, we use Processing's XML class to load a web address (an RSS feed) and then parse the retrieved data using it's various methods. Here's a snippet example of XML from this first sketch. We are looking to retrieve a list of all news headlines. 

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
 