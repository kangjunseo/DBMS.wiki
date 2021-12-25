# Project2 - Milestone2 &nbsp;&nbsp; `FileIndexManager`

This wiki will provide possible call path of the insert/delete operation, detail flow of the structure modification, and Naive designs of my `FileIndexManager`.

## Original BPT

### `INSERT`

#### Duplicate keys

In this implementation we don't permit "duplicate keys". So, we check it first is there any duplicate key using `find()`. If there is duplicate key, `return root` with no other operations.
<br/>
#### Start Tree

If there is no root, we have to make a new tree. In this case, we call `start_new_tree()` to initiate the tree.
<br/>

#### Normal Insert

If there is root already, first find the leaf node according to the key.  
If there is enough space in the leaf, then we will start normal insert.  
Call `insert_into_leaf()` to insert.
<br/>
#### `ADVANCED INSERT` - SPLIT

If there is no enough space in the leaf, leaf must split.
<br/>
Call `insert_into_leaf_after_splitting()` to split the leaf.  
This function will split the leaf to 2 nodes. Then reflect it to parent.  
By calling `insert_into_parent()`, we can update the parents.  
<br/>
If there is no parent above, make a new root calling `insert_into_new_root()`.  
If there is parent, and there is enough space, add the key into parent calling `insert_into_node()`.  
If there is parent, but no space, you have to split that parent node.  
This will executed by calling `insert_into_node_after_spliting()`.  
If you call this function, you have to update the parent again, because there was a split.  
So you call the `insert_into_parent()` again.  

![image](uploads/04792a5c3f59a3cd50f9772656fca1b4/image.png)
<br/>

### `DELETE`

Before you delete, you have find that the target key is in the tree.  
If checked, then call actual master delete function `delete_entry()`.  

#### delete_entry

Delete starts from leaf.  
First delete the key anyway, calling `remove_entry_from_node()`.  
<br/>
If the node where deletion happen was a root, we have to call `adjust_root()`.  
This function checks if root is empty by the deletion.  
If root became empty, and but there is still childs, make a new root.  
If it is real empty, free the root.  
<br/>
If checking about root is end, check again about it has enough key to keep bpt properties.  
If enough, just return root, but if not, it's time to merge.

#### `ADVANCED DELETE` - MERGE

If it is the case to merge, first find the target neighbor index.  
Then here is two case, merge(coalescence) or redistribute.  
<br/>
If target neighbor has enough space to merge, do the merge, calling `coalesce_nodes()`.  
In this case, there is deletion of node, so we need to update the parent.  
Call `delete_entry()` again to the parent node, which kills the merged node.  
<br/>
If target neighbor has no space to merge, you just have to redistribute to keep bpt properties.  
Call `redistribute_nodes()`, and this case, there is an update for the change of `k_prime` key.  
`k_prime` key is the middle key of neighbor node and deletion node.  
<br/>

## FileIndexManager design

Some designs are newly designed for myself, so these points needs some extra explains.  

### Handling variable size value

In my code, there is tons of `memcpy` because of the variable size value. (Actually this made code undebuggable)  
To handle the offset, I used the char[] inside of the page_t struct.  
With adding the size of bytes, I handled the pointer one by one.  
Here is the example code.  
``` cpp
    //set offset
    pointer->offset = 12*leaf.keys+leaf.free_amount-pointer->val_size;
    memcpy(leaf.free_space+insertion_point*12,pointer,12);
    leaf.keys++;
    memcpy(leaf.free_space+pointer->offset,value,pointer->val_size);
```

Actually I'm not sure it is possible to handle all of these pointers.  

### INSERT - SPLIT LEAF

Spliting internal page is almost same as bpt above, but I have to make new design for leaf.  
Because the spliting point is not half of keys number, half of the page size.  
Here is the picture of my implementation.  
<br/>  
![image](uploads/be8b5406f9f412d113e9f0aef76e12ad/image.png)
Here is one point to see. If there is no space to insert extra (actually overflowed) slot, db will die.  
To prevent it, I change the situation of split occurs. This reserves extra 12 bytes for extra slot.  

### Slight different Internal page - at `insert_into_node_after_splitting()`

In bpt implementation above, we have to change last pointer when splitting.  
Example - in original bpt code - `insert_into_node_after_splitting()`  (See the last line!)
``` cpp
for (i = 0; i < split - 1; i++) {
        old_node->pointers[i] = temp_pointers[i];
        old_node->keys[i] = temp_keys[i];
        old_node->num_keys++;
    }
old_node->pointers[i] = temp_pointers[i]; //this is what I'm saying.
```

But in page_t, we have "next" instead of it, and "next" is first pointer.  
So I change the implementation like picture.  
![image](uploads/76464cd943539fb27ae8c4878142637f/image.png)
<br/> 
The point is, we have to control the each "next" and also update the key in parent with "k_prime".  

### Keep values compacted - at `redistribute_nodes()`  

If neighbor page give some values to target page, the neighbor page will have vacants.  
To fill it, the following code is used.  

``` cpp
     //keep neighbor compacted
            page_t page;
            file_read_page(table_id,neighbor,&page);
            page.keys = 0;
            page.free_amount = 3968;
            
            for(int i=0;i<neighbor_info.keys;i++){
                slot_t temp;
                memcpy(&temp,neighbor_info.free_space+i*12,12);
                uint16_t old_offset = temp.offset;
                temp.offset = 12*page.keys + page.free_amount - temp.val_size;
                memcpy(page.free_space,&temp,12);
                memcpy(page.free_space+temp.offset,neighbor_info.free_space+old_offset,temp.val_size);
                
                page.keys++;
                page.free_amount-=(12+temp.val_size);
            }
            
            file_write_page(table_id,neighbor,&page);
```

I though it is impossible to fill all the vacants, because if deleted value is big, 2,3 key-value have to move.  
In that case it is not easy to fill all the holes. So, I just make a new in memory page.  