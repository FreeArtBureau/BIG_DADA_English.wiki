##Application Programming Interfaces

A series of small programs that use a variety of APIs for scraping and processing data from the Internet. To learn more about APIs, [read on here.](https://en.wikipedia.org/wiki/Application_programming_interface). 
>>> [Searchable resources for finding APIs](http://www.programmableweb.com/);

### a_URL_Connection
How to connect to a web url address and grab content.

### b_Wordnik
The [Wordnik API](http://developer.wordnik.com/) lets you request definitions, example sentences, spelling suggestions, related words like synonyms and antonyms, phrases containing a given word, word autocompletion, random words, words of the day, and much more.
These sketches demonstrate some examples.

### c_Guardian
The Guardian newspaper has an [open platform service](http://open-platform.theguardian.com/) which gives access to all their online content. In these examples, we use a keyword as a search term for finding articles. Content is categorised by tags and sections and there exists a variety of ways to filter this content or gain access to more specific things such as image media. The documentation is clear and they have an active support group too.
- [Guardian_00](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/E_API/C_GUARDIAN/Guardian_00/Guardian_00.pde)
Shows how to connect to API (you will need to sign up and ask for an API key).

- [Guardian_01](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/E_API/C_GUARDIAN/Guardian_01/Guardian_01.pde)
Grabs & displays article titles for a search term.
- [Guardian_02](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/E_API/C_GUARDIAN/Guardian_02/Guardian_02.pde)
Grabs & displays article titles as well as getting full text for each article.
This could be useful if you wanted to do some text analysis on a range of articles on a particular subject.
Note that this sketch also uses [Jsoup](http://jsoup.org/) to parse and clean up the body text.

- [Guardian_03](https://github.com/FreeArtBureau/BIG_DADA_English/blob/master/E_API/C_GUARDIAN/Guardian_03/Guardian_03.pde)
Grabs image media & displays it.

### d_NaturalLanguageProcessing

[AlchemyAPI](https://www.ibm.com/watson/developercloud/natural-language-understanding.html) uses natural language processing technology and machine learning algorithms to extract semantic meta-data from content, such as information on people, places, companies, topics, facts, relationships, authors, and languages.

### e_Twitter
[Twitter4j.org](http://twitter4j.org/en/index.html) is a great Java library for making Twitter queries and grabbing a whole load of interesting data. It is not strictly an API but I put it here for now. 


### f_Weather
[OpenWeatherMap](http://openweathermap.org) is a simple API for getting weather data.