Can't believe that term ends in just a few more weeks.

## April 2

Today and yesterday I spent time resolving a number of memory leaks that valgrind found in the execution of the code. Most of them were turning up while mining the tree for rare itemsets, but as of this morning there are no more memory leaks in executing the program.

Next, I am going to examine the larger datasets with a few different maximum support values, and upload the results to the repository. With these results and the leak-less code I should be able to have the report finished in a relatively short amount of time.

## April 5

I found a bug in the Set::equals method the other day. It only returned true if the items in the set were the same, and occurred in the exact same order. However, for the purposes of this problem it was important that sets containing the same items in a different order were still considered equal. This actually took two attempts to fix properly, as the first ended up always returning true. The second involved searching for each item contained in the first set in the second set, if it is not present, then the sets cannot be considered equal. 

Today, I finished the rough draft of the report. It is far from the final version, however it is more than long enough. I plan on going over the literature review again in the future because I feel like I haven't taken full advantage of the literature available on rare pattern mining. I am proud, however, of my description of the software in the report. There is a great deal of pseudo-code included in it to cover the important parts of the software.

On the subject of the pseudocode, I should mention that I have created a folder in the repository for the pseudocode. I considered adding it directly to the wiki, but my understanding is that it would have to be as an md file, rather than a txt file, which would require adding two spaces at the end of each line of code in sometimes length files.

## April 11

I spent some time refactoring the code and revising the report. The biggest change I made was to stop copying the transaction when inserting it, and instead move whichever item was added to the tree to the front, and incremented the index representing the front of the array. The Set class still seems a little excessive, so I will most likely remove some more functions in the future.

I have also spent some time revising the report. It's definitely more than ten pages, but many of the pseudo code examples I use are large enough to take up most of a page, so I'm not too worried about the report being too long.

I'm not entirely sure when the presentation is going to be, or even if there is going to be one at this point. I don't plan on putting any pseudo code in the PowerPoint, so I think most of what I'll talk about is how I went about mining the rare item-sets. I'm going to start putting some work into the presentation in the next few days, I want it to be fresh if or when I have to give it.

## April 18

I deleted a number of source code files that weren't being used. Also, I removed the Linkable directory, since all the source code files that are left are being linked for the software.

## April 24

There hasn't been much reason to update this journal in the past few days. Most of what I have been doing has been making minor revisions to the report and the software. Nothing substantial. I'll be submitting everything some time in the next few hours.