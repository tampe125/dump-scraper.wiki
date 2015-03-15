Dump Scraper is not very hard to use, the whole workflow is made by 5 steps:

1. [[Grabbing|Tweet scraping]] the latest dumps tweeted by Dumpmon bot
2. [[Calculate|Dump score]] the score for each dump
  * [[Create train data]] (only the first time)
3. [[Organize|Dump organization]] them using a machine learning algorithm
4. [[Extract|Info extraction]] hashes and plain passwords
5. [[Merge|Plain management]] all plain passwords into a single file, ordered by occurrences (optional)

However, before continuing, Dump Scraper [[needs some setup|Configuration]].  
Do you have any questions? Please take a look at the [[FAQ]].  
The main idea behind Dump Scraper is to work on files saved on the filesystem. Every step (scrape, organize, classify) will create *new files* instead of moving the existing ones. In this way, if anything goes wrong or we improve the algorithm, you'll be able to work again on the same files, you simply have to delete the output.  

All dumps will be stored under the `data` directory:  

    data
      `- organized
        `- hash
          `- YYYY-MM-DD
            `- <tweet id>.txt
        `- plain
        `- trash
      `- processed
        `- hash
          `- YYYY-MM-DD
            `- <tweet id>.txt
        `- plain
      `- raw
          `- YYYY-MM-DD
            `- <tweet id>.txt
            `- features.csv

* `raw` Stores all the dumps downloaded from PasteBin, creating one directory for each day
* `organize` Contains the dumps divided into three categories: Trash (files we don't care), Plain (files with plain passwords) and Hash (files with encrypted passwords)
* `processed` Contains the final result: on each line there will be one hash or plain password, depending by the original type