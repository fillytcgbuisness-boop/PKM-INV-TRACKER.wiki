06/12/2026 - Started working on the hash table deletion method too, as if I remove from my py list, I also need to remove from the hashtable. By working on it, I mean pretty much recreating the deletion part of the update method and then naming the method delete_product. The delete function is done, and now I need to start working on the merge sort class so I can do something like sort by price. The merge function was basically just splitting a list in half and then sorting it and one by one adding the items back to the original list (not the inventory but the original list created locally in the "class") based on which was larger. I will now test it to make sure it works properly. 




During testing i realised i forgot to put sort_by variable in part of the sort algorithm. When trying to use sort algorithm, even though i added 4 items into the inventory i only managed to get 1 out of the sort. After a while of thinking and a depressing coding session i realised that its because we are not adding the remaining products from the two halves of the sort only one side.


"
    # Add any remaining products from the left half
    while left < len(left_half):
        sorted_list.append(left_half[left])
        left += 1

    # Add any remaining products from the right half
    while right < len(right_half):
        sorted_list.append(right_half[right])
        right += 1

    return sorted_list

"

This is the code I added to solve this problem.

With this, the app is done; all that's left to do now is testing, which will be in the test log

Merge sort failed during testing. I added 3 items and tried sorting via quantity, and it only returned 1 item. I added some code to identify where the problem is ( code that tells me how many products there are before, during and after sorting ) and figured out that the merge sort is only receiving one product from inventory.products.  It turns out the items going into the sort are returned as 1 item. For example if two items go into mergesort they come back out as 1 and inventory gets updated to 1 item which obviously we dont want. I added a thing in my merge function that tells me the input of the merge and the output after the merge function is done so i can check if thats where my items are dissapearing, Also in py.main i made something that tells us if its really mergesort_py we are importing.