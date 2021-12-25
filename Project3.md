# Project3 - `BufferManager`
This wiki will provide some naive implementations of `BufferManager`.

## Buffer Control Block

``` cpp
struct ControlBlock {
    int64_t table_id;
    pagenum_t page_num;
    uint32_t is_dirty;
    uint32_t is_pinned;
    int next_idx;
    int prev_idx;
    void * frame;
};

```

Buffer block structure follows the spec.  

For Physical frame, I used `void * frame` and global variable `Frames` to carry buffer pool.  
This will be explained right away.  

## Globals

``` cpp
ControlBlock * buf_CB;
Page * Frames;
std::map<std::pair<int64_t,pagenum_t>,int> hash;
std::vector<int> unused_buf;
int recent_buf_idx, buffer_num;
```

`ControlBlock * buf_CB` is the array of `ControlBlock` struct above.  
The size of array is as same as `int num_buf` in `init_db()`.  

<br/>

`Page * Frames` is the array of `Page` struct which will use at `IndexManager`. 
This contains up-to-date contents of a target page.  

<br/>  

`std::map<std::pair<int64_t,pagenum_t>,int> hash` is the hash table to find the index of buffer in constant time.  
Key of the hash table is pair of `table_id` and `page_num`.  
Then the value of the hash table will be the index of buffer(`buf_CB`).

<br/>

`std::vector<int> unused_buf` is used before the buffer is full.  
Also we check whether buffer is full or not, by checking the size of it.  

<br/>

`int recent_buf_idx` is the recently used buffer's index.  
This is needed to implement LRU linked list.  
<br/>
`int buffer_num` follows exactly same number with `int num_buf` in `init_db()`.  
This is used when the size of buffer is needed.  

## Buffer APIs

### buffer_alloc & buffer_free

These function a kind of wrapper function of `file_alloc` and `file_free`.  
Then, check if header or other related pages are on the buffer already.  
If those pages are on the buffer pool, updated them and mark it clean.  (keep buffer updated)

<br/>

### buffer_read & buffer_write  

In case of read, first, find the pair of {table_id, pagenum} in the hash.  
If it is in hash table, plus the pin and return the page to dest.  
If not, get a new buffer pool by reading page from disk.  
In here, you may need to choose a victim for LRU policy.  

<br/>
In case of write, check if the pair of {table_id, pagenum} in the hash.  
If not, it means buffer is broken, so print error message and shutdown the db.  
In normal case, just make it dirty and keep the buffer updated.  

<br/> 

### LRU policy

``` cpp
void control_read_LRU(int buf_index){
    if(recent_buf_idx == buf_index) { return; }
    
    int next = buf_CB[buf_index].next_idx;
    int prev = buf_CB[buf_index].prev_idx;
    
    if(next != -1 && prev != -1){
        buf_CB[next].prev_idx = prev;
    }
    
    buf_CB[prev].next_idx = next;
    buf_CB[buf_index].next_idx = recent_buf_idx;
    buf_CB[buf_index].prev_idx = -1;
    
    recent_buf_idx = buf_index;
}
```

`control_read_LRU` function controls the LRU linked list which is implemented by `next_idx` and `prev_idx` in the `ControlBlock` struct.  
It is as same as doubly linked list implementation.  

<br/>
If `recent_buf_idx` is same as currently read buffer, we don't have to change anything.  
If not, keep the implementation of doubly linked list.  
Currently read buffer becomes the most recent buffer.  

## Current issue

``` cpp
dest =  std::make_shared<Page>(*reinterpret_cast<Page*>(buf_CB[buf_index].frame));
```
This is the main code of `buffer_read`, but it doesn't work at all.  
It means that if I comment out that code, the same result occurs...  
I think I can't solve this issue right away.  

+ <2021/11/01>  
I tried various ways (such as changing types of parameters...), but I failed to debug that part.