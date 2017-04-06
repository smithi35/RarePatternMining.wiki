Can't believe that term ends in just a few more weeks.

## April 2

Today and yesterday I spent time resolving a number of memory leaks that valgrind found in the execution of the code. Most of them were turning up while mining the tree for rare itemsets, but as of this morning there are no more memory leaks in executing the program.

Next, I am going to examine the larger datasets with a few different maximum support values, and upload the results to the repository. With these results and the leak-less code I should be able to have the report finished in a relatively short amount of time.

## April 5

I found a bug in the Set::equals method the other day. It only returned true if the items in the set were the same, and occurred in the exact same order. However, for the purposes of this problem it was important that sets containing the same items in a different order were still considered equal. This actually took two attempts to fix properly, as the first ended up always returning true. The second involved searching for each item contained in the first set in the second set, if it is not present, then the sets cannot be considered equal. 

Today, I finished the rough draft of the report. It is far from the final version, however it is more than long enough. I plan on going over the literature review again in the future because I feel like I haven't taken full advantage of the literature available on rare pattern mining. I am proud, however, of my description of the software in the report. There is a great deal of pseudo-code included in it to cover the important parts of the software.

On the subject of the pseudocode, I should mention that I have created a folder in the repository for the pseudocode. I considered adding it directly to the wiki, but my understanding is that it would have to be as an md file, rather than a txt file, which would require adding two spaces at the end of each line of code in sometimes length files.