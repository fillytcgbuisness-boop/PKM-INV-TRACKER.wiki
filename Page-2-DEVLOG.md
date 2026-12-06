05/12/2026 AM - Added some more search functionality, i.e search by set and search by category. Quite easy to do as I just used the same search as search by name but changed the name to the respective variable being searched for. I updated the search algorithm to include the new search options. The search options work well, and I added them to the main menu easily. Now that I have done Test 6, I realised that my hash tables won't work in their current state. I went to do some research on how I can fix this and talked about it in my essay because I didn't know about this issue when I first created it. I will need to implement parallel chaining in the hash table. After implementing the change by changing how the insert function works in my hashtable class, I tested it, which can be seen in test 7. During Test 8, I looked at how changing the hash table structure affected the other methods that use it. I realised that my original search method was designed for buckets containing a single entry, whereas separate chaining allows multiple entries in each bucket. I updated the search method to loop through every entry in the selected bucket, check the card name and return the associated products.

05/12/2026 PM - With hash tables now being finished and working, I'm going to move on to the development of the next major feature, updating items. I added the update function using both the main.py script and the inventory.py class to help dev it and make the architecture look better. Next I'm going to be testing it in test log 10. I had to add update method to my hashtable class. I had to get AI to help me a bit for the update function because i didnt really understand how the commands around a hashtable work. 

"

                if not entry[1]:
                    bucket.remove(entry) #if the bucket empty now removes
                                        #empty charizard entry

                if not bucket:
                    self.buckets[old_index] = None  #emptys bucket if its empty
                                                    #empty bucket marked by none

"

This is what AI helped me with. After testing this feature and making sure everything is working smoothly and none of the methods are messing with each other I realised i need to make a delete function to delete records so I started to do that by creating it in inventory function and calling it in main and making a new main menu option.

