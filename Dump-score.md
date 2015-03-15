Now that you have [[fetched the dump files|Tweet scraping]], you have to separate the interesting stuff from the useless one.  
We're going to do use some (basic) machine learning, however, before doing that, we have to calculate the Trash, Hash and Plain score for each tweet.  

Calculating it is very easy, you simply have to call the following script:  
`php organize.php <arguments>`  

Arguments could be one of the following one:  
 * `since` Starting date in the format YYYY-MM-DD. If the `until` argument is not supplied, Dump Scraper will only process this day
 * `until` Stop date in the format YYYY-MM-DD
 * `train` Use it to calculate the score for the training data, more info [[here|Create train data]]

You have to supply the `since` or `train` one; if you supply the `since` one, you can use the `until` one, too, so you can set a start/stop date.  

A cvs file will be produced, containing the scores of each tweet.