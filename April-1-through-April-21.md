Can't believe that term ends in just a few more weeks.

## April 2

Today and yesterday I spent time resolving a number of memory leaks that valgrind found in the execution of the code. Most of them were turning up while mining the tree for rare itemsets, but as of this morning there are no more memory leaks in executing the program.

Next, I am going to examine the larger datasets with a few different maximum support values, and upload the results to the repository. With these results and the leak-less code I should be able to have the report finished in a relatively short amount of time.