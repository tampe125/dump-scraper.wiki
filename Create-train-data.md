I won't lie to you: this is the most boring part.  
Sadly this is **the most important**, too.  
We have to provide to our classifier some train data, so it can understand how the score values are distributed.  
Once we have them, we can improve the score of every dump by looking at their neighbors and classify it in a more reliable way. The name of this algorithm is **K Nearest Neighbors**, for more info I suggest you to take a look at its [Wikipedia page](http://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm).  

So back to the business.  
You have to scrape [[some tweets|Tweet scraping]], then manually move them inside the `training` folder, accordingly to their type:

    training
      `- hash
      `- plain
      `- trash

After you collected at least 20 of each type, you can calculate their score:  
`php organize.php --train`  

A file named `features.csv` will be created inside the `training` folder. This is extremely important, since it will be used to guess the correct type of the downloaded dumps.