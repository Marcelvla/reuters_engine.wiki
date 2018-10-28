# Loading the files:

The Reuters21578 database consists of 21 XML-files with each 1000 news articles (except the last one which only has 578). To parse these files we used the BeautifulSoup python library. Every document has a tag for the date, topic, place, people, orgs, exchanges, companies, title and text. A lot of documents have no information except title, date and text. We do index this information, because it adds a little specificity to the articles that have this info. 
Also notable about this database is that there are 1261 articles that contain the text 'Blah blah blah'. We have chosen to not filter these articles out of the database, because you can find them based on the title and date. Should you want to know if the article with that title has existed, you can still check it using this search engine. 

# Data cleaning

When parsing the files with BeatifulSoup, the items still have their XML tag. So to remove that we used the XML library. Apart from that all the "'" in the text had to be removed, else they would end the text-string in the JSON file too early.
Because all the articles are from the same year (1987), we removed the year and kept only the day and the month. 
Some articles were about multiple places, so when this is why the places are always in a list. 

# Final data index

Elastic search needs the index to be in a very specific JSON format. The final form of our data index looks like this:

{"index": {"_id": "string"}}
{"orgs": "string", "companies": "string", "place": "list of strings", "people": "string", "date": "string", "topic": "string", "text": "string", "exchanges": "string", "title": "string"}

Where the first item in a pair is the information and the second the type of the information. Indexing the entire database takes about 46 seconds. 