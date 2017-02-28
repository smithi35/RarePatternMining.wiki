# Second Reporting Period

For this period I plan to put some real work into the code of the software prototype, some minor work into the report, and to continue researching rare pattern mining. 

(Feb. 4) I wrote the code to read in the transactional database into an array of Transaction objects, the size of which is determined by the first line in the database. 

(Feb. 6) At this point I am leaning towards working on a modification of the FP-Growth algorithm. This algorithm arranges frequent patterns into a tree data structure, from which the transaction database can be reconstructed. The frequent patterns are then constructed recursively using projections of the FP-tree. I am currently working on proving that an RP-tree can be used to recursively collect rare patterns from a tree data structure, in order to efficiently create a list of rare patterns from a transaction database.

(Feb. 8) I put together a Node class that seems to be doing the job. I'm going to have to put some more thought into how to build the RP-tree. In my notes, I build the tree from the top-down, starting with the most used items. 

(Feb. 11) Yesterday I put some more work into the code. My prototype can now remove all the non-rare items from the transactional database. Only items that are rare should be put into the tree structure. At this point I need to sort the transactions themselves so that the more frequent rare items are put into the tree first. After that I can start building the tree data structure. It does this using an Item class which contains an item and its support in the database, these Items are added to an array stored in the Itemlist class.

(Feb. 13) Today I put some work into the research, adding a couple more sources and adding some content to my report draft. I also wrote some code so that the Header Table for the Tree (the Itemlist class), and the Individual Transactions are both sorted in descending order of support in the database. The items with the most support will then be at the top of the tree. I will also need to continue testing my quick sort in the future. I also created a folder called Linkable so that individual files don't need to be named when compiling and linking the source code that is ready to be linked using separate compilation. One need simply call g++ *.cpp o- Rare

(Feb. 27) I wrote some code for building the Rare Pattern Tree structure from the sorted list of transactions. It works nicely with the very small dataset I've been using thus far. There was a segmentation fault that was caused by the RPTree never actually getting initialized, but that was fixed easily enough. I will be continuing to run tests on the structure before I worry about analyzing it to build a final list of rare patterns.