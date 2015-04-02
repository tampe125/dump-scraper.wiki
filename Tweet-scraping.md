After [[configuring|Configuration]] your installation of Dump Scraper, you are ready to fetch the tweets posted by Dump Monitor and save the linked dump files from PasteBin.  

The actual command you have to run it's pretty simple:  
`dumpscraper scrape`  

Dump Scraper will fetch the dump files, starting from the last one you already downloaded. If the file was removed by PasteBin, it won't be retrieved; otherwise, it will be saved inside the folder `data/day-of-the-tweet/tweet-id.txt`.

![](https://github.com/tampe125/dump-scraper/blob/master/documentation/tweet_scrape.png)