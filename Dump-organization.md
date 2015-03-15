This is where the magic happens: we have downloaded our dumps, calculated their score, but how can we effectively know if what we're looking at is an ugly debug file or a juicy hash list?  

Simple, you have to run the classifier:  
`python classify.py`

This script will look at the score of each dump, decide which type belongs to (trash, hash, or plain) and *copy it* under the `organized` folder in the correct section.  

    organized
      `- hash
      `- plain
      `- trash

We are copying the file instead of moving it because we always want the original information. In this way, if we improve the classifier, you can safely run the classifier again, without losing your precious dump files.