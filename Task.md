# Task:
1. Implement scraper function --> return a list of URL that is associate with that page

Also, we need to answer  the following question 

How many unique pages did you find? Uniqueness for the purposes of this assignment is ONLY established by the URL, but discarding the fragment part. So, for example, http://www.ics.uci.edu#aaa and http://www.ics.uci.edu#bbb are the same URLs. Even if you implement additional methods for textual similarity detection, please keep considering the above definition of unique pages for the purposes of counting the unique pages in this assignment.

What is the longest page in terms of the number of words? (HTML markup doesn’t count as words)

What are the 50 most common words in the entire set of pages? (Ignore English stop words, which can be found, for example, here (Links to an external site.)) Submit the list of common words ordered by frequency.

How many subdomains did you find in the ics.uci.edu domain? Submit the list of subdomains ordered alphabetically and the number of unique pages detected in each subdomain. The content of this list should be lines containing URL, number, for example:
http://vision.ics.uci.edu, 10 (not the actual number here)

## Implementation
1. To implement how many unique pages, longest page, common word, and subdomains, we need a database to store all this information
   Every time the scraper function call, the scraper function will update the database with its associate data structure
   
   Implement a database class that has containers to store the information of unique page, longest page, common word and subdomains

   implement a function write to write the report automatically after the frontier scrap all the URLs

2.  Implement a class to scrape all the text from the URL
    
    Keep in mind that duplicate website information should not be updated into the database. 
    
    Implement a function to keep track all the text by using hashing.  

