# Third Reporting Period

##  March 6

I'm having a tough time coming up with the code I need to recursively examine my RPTree data structure. As I understand the concept from my notes, I need to traverse to the bottom of the tree repeatedly. Each node, on its own, will be a rare itemset, for starters. It gets a good deal more complicated with sets containing 2 or more items. I could just combine the different sets provided they are connected in the tree, but that would just be a bastardization of the apriori algorithm, one that is decidedly less efficient than what I have in mind. 

The function in the Node class should be similar to this. First, there will be a public method to prime the recursion, and return the final itemset array. This function will ensure that there are no duplicates as well, and potentially sort it in some way for the sake of the readability of the final product. This public function will be reponsible for calling the private recursive function which will also return an array of itemsets containing an itemset for itself, and any of the sets containing it, as well as the support for each of those sets. The base case of this function will be when it has no more children to examine, in order to avoid a NULLPointerException.

From this description, I can tell that the Itemset array itself is going to be a bit of a problem. But an ItemSetSet class would just be ridiculous, so each time the recursive function receives an itemset it will call a method which will combine the new itemsets with the one it already has.

##March 12

I spent a fair bit of time today fixing my quick sort algorithms. To do that I ended up having to start from scratch, but I ended up getting it right eventually. After that I revised the way that transactions are added to the tree. It was already done recursively, but now the order of items in the transaction(s) is no longer relevant. This should significantly reduce the size of the tree. 

Next I need to take another look at examining the tree itself. I think I'm getting the right size of the tree from my recursive count method, so I just need to find a good way to find all the rare itemsets in the tree. I think I'm going to put together a linkedlist class to do so. That way I don't need to try to predict the number of itemsets.

In the future it might also be worthwhile to put together a versatile linkedlist class that'll be able to store different kinds of subclasses of an abstract class.

## March 13

I confirmed that the way transactions were being added to the tree was correct, though not as efficient as it could have been. So I changed it to add the transactions with the most items first.

I also did some refactoring. I found the Transaction arrays to be a bit cumbersome, so I wrote a TransactionList class that will put the longest transaction at the front of the list, and handle most of the code that deals with the old Transaction array.

Next I am going to take another look at examining the tree structure.

## March 17

I am working on refactoring the code so that I can add a more general Set class that I will be using to return all the rare patterns as a set. 

## March 19

The examine method now returns all the rare singleton sets as a single set. The next step is to combine those singleton sets into successively larger sets according to the RPTree.

I've also successfully refactored the code to use a base ListItem class that both the Item and Set classes are derived from. 

Thirdly, I've taken care of the general valgrind errors, but I'm still working on the memory leaks.

## March 22

I've got the examine() method working the way I want it to. It returns a collection of rare patterns, though not their correct support values. Additionally, the -1 I have been using as a placeholder value for the root of the tree is showing up in the list of rare patterns. In order to fix this I am going to replace the single root node with a linkedlist of root nodes.

## March 26
It turned out that replacing the single root node for the tree with a linkedlist was not feasible, because it would require two different kinds of node to be used in the same data structure, and the nodes for the linked list would have needed to also manage the tree nodes themselves. 

Instead I used an array of tree nodes to work as the roots for the tree. The functionality is almost exactly the same, there is just a loop that goes through each of the roots in all the methods. For example, adding a transaction to the tree searches for the most appropriate root to add the transaction to, or adds a new root, and then adds the rest of the transaction to the children of that root. Mining or determining the size of the tree is done recursively except for the first step, where the roots are examined iteratively. In the case of the mining method, that means that each loop returns a set of rare itemsets, and then these sets are added to the one that is returned for the tree in its entirety.