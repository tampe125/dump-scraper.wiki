* [Do you have any plan to create a GUI?](#user-content-q-do-you-have-any-plan-to-create-a-gui)   
* [How are tweets organized?](#user-content-q-how-are-tweets-organized)
* [PHP is for websites! Why you used it!?](#user-content-q-php-is-for-websites-why-you-used-it)

#####Q: Do you have any plan to create a GUI?
**A:** Yes, I have. However I can't tell you *when* since I work on this project on free time and I don't have a lot of it  

#####Q: How are tweets organized?
**A:** The main idea behind Dump Scraper is to work on files saved on the filesystem. Every step (scrape, organize, classify) will create *new files* instead of moving the existing ones. In this way, if anything goes wrong or we improve the algorithm, you'll be able to work again on the same files, you'll simply have to delete the output.  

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

#####Q: PHP is for websites! Why you used it!?
**A:** Yes, I know it... I used PHP since I'm a web developer and I'm pretty fluent with it. My idea is to rewrite the whole program in Python. I just have to work around this nasty issue about days having only 24 hours..