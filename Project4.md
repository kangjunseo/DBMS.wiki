# Project4 - `Lock Table`

## hash table

``` cpp
std::map<std::pair<int,int64_t>,std::pair<lock_t *,lock_t *>> hash;
```

I used `std::map` as a hash table implementation.  
The key of hash table is pair of `table_id : int` and `pagenum : int64_t`.  
The value of hash table is tail and head, which points first lock and last lock.  
If there is no locks, each pointer became `nullptr`.


## lock_t structure

``` cpp
struct lock_t {
    lock_t * prev;
    lock_t * next;
    std::pair<int,int64_t> key;
    pthread_cond_t * cond;
};

```

Each lock has previous and next lock pointer.  
To access to hash table at each lock, I used pair of `table_id` and `pagenum` as a key.  
At same hash key, all the locks have same condition varibale `*cond`.

## lock_acquire

### Default

```cpp
pthread_mutex_lock(&lock_table_latch);
/*
 *
 --- other implementations ---
 *
 */
pthread_mutex_unlock(&lock_table_latch);
return new_lock;
```

All the implementation is protected by first mutex.  
Then, the lock is returned after other implementations.  

``` cpp
lock_t * new_lock = new lock_t;
if(new_lock==nullptr){
    std::cout<<"alloc error";
}
new_lock->key = hashkey;
new_lock->next = nullptr;

```
Allocate new lock and initiate the common part of every case.  

<br/>

### Case 1 : key not in hash table entry

``` cpp
pthread_cond_t * new_cond = new pthread_cond_t;
if(new_cond==nullptr){
    std::cout<<"alloc error";
}
*new_cond = PTHREAD_COND_INITIALIZER;
        
new_lock->prev = nullptr;
new_lock->cond = new_cond;
        
hash[hashkey]=std::pair<lock_t *,lock_t *>(new_lock,new_lock);

```

First, allocate new condition variable for this key, and initiate it.  
Then, initiate the remain part of lock.  
Before returning the lock, push the lock into hash table.  

<br/>

### Case 2-1 : key exists in hash table, but empty

``` cpp
new_lock->prev = nullptr;
new_lock->cond = new pthread_cond_t;
if(new_lock->cond==nullptr){
   std::cout<<"alloc error";
}
*(new_lock->cond) = PTHREAD_COND_INITIALIZER;

hash.at(hashkey) = std::pair<lock_t *,lock_t *>(new_lock,new_lock);
```

Allocate new condition variable, and update the hash table.  
Then return lock right away.  

<br/>

### Case 2-2 : key exists, also the remaining locks exists

``` cpp
new_lock->prev = value.second;
new_lock->cond = value.second->cond;
value.second->next = new_lock;
hash.at(hashkey) = std::pair<lock_t *,lock_t *>(value.first,new_lock);
pthread_mutex_lock(&mutex); //protected by second mutex
while(new_lock->prev!=nullptr){
    pthread_cond_wait(new_lock->cond,&mutex);
}
pthread_mutex_unlock(&mutex);
```

If the previous lock exists, wait until previous lock give a signal.  
Waiting is implemented by another mutex.  

<br/>

## lock_release

``` cpp
pthread_mutex_lock(&lock_table_latch);
auto prev_value = hash.at(lock_obj->key);
    
if(lock_obj->next != nullptr){
   lock_obj->next->prev = nullptr;
   pthread_cond_signal(lock_obj->next->cond);
   hash.at(lock_obj->key)=std::pair<lock_t *,lock_t *>(lock_obj->next,prev_value.second);
}else{
    hash.at(lock_obj->key)=std::pair<lock_t *,lock_t *>(nullptr,nullptr);
}
delete lock_obj;
pthread_mutex_unlock(&lock_table_latch);
return 0;
```

If there is next lock, give it to signal and update the hash.  
If not, make hash value `nullptr`.  
In both case, free the lock.  