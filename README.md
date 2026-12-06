<p align="center">
    <img src="https://img.shields.io/badge/Redis-Study%20Repo-red?style=for-the-badge&logo=redis&logoColor=white" alt="Redis Study Badge" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="Redis Logo" width="60%" />
</p>
# 📕 Redis Study Repo

Welcome to my **Redis Study Repository**
This repo is dedicated to learning and experimenting with **Redis** — the blazing-fast in-memory data store.  

Here you’ll find:  
-  **Redis Basics** — keys, strings, hashes, lists, sets, sorted sets  
- **Performance Patterns** — caching, rate limiting, session storage  
- **Advanced Features** — pub/sub, streams, queues (BullMQ)  
-  **Integration** — practical examples of using Redis in a laravel backend  

Redis is widely used for **caching, real-time apps, leaderboards, pub/sub systems, and distributed architecture**.  
This repo will grow with hands-on examples and study notes 

---

# Redis data structure map
```
Redis
│
├── String
│      "Hello"
│
├── Hash
│      name -> Marwan
│      age  -> 21
│
├── List
│      Job1
│      Job2
│      Job3
│
├── Set
│      PHP
│      Laravel
│      Redis
│
├── Sorted Set
│      Alice -> 1500
│      Bob   -> 1200
│
├── Stream
│      Event1
│      Event2
│
├── Bitmap
├── Bitfield
├── HyperLogLog
├── Geospatial
└── Redis Stack Types
       ├── JSON
       ├── Vector
       ├── Time Series
       ├── Bloom Filter
       ├── Cuckoo Filter
       ├── Count-Min Sketch
       └── Top-K
```

---

# Redis Basics
## Strings
`name - 'marwan'`
`color - 'red'`
`age - '30'`
- to set a key-value pair we use `SET`
- `set name marwan`
- `set name2 marwan mohamed ` - this is not acceptable
- `set name2 'marwan mohamed`
- to get a value with the key
- `get name`
- to delete we use `del`
- `del name2`
- to set multiple keys we use `mset`
- `mset name2 maro age 21 color red`
- to get multiple kesy we use`mget`
- `mget name2 age color`
- to get a range of chars we use `getrange key start end`
- `getrange name 0 3` - first 4 chars
- to set a range of chars we use `setrange offset string`
- `setrange name 2 abc`
- increase a number by 1 we use `incr key`
- `incr rating`
- decrease a number by 1 we use `decr key`
- `decr rating`
- increase a number by x we use `incrby key number`
- decrease a number by x we use `decrby key number`
### Used for
- Caching API responses
- Sessions
- JWT tokens
- Verification codes
- Counters
- Serialized PHP objects
- JSON
---

## Sets
`names -> {'marwan','marwan','peach'}` - members must be unique
- to add a member in the set we use 'sadd key members'
- `SADD names marwan mohamed zein`
- to remove emembers in the set 'SREM'
- `SREM names marwan`
- to union sets uwe use `sunion`
- `SUNION names allnames`
- to check if an element is the set we use `sismember`
- `SISMEMBER names link`
### Used for
- Tags
- Roles
- Online users
- Permissions
- Followers
- Unique visitors
---

## Lists
`names -> {'marwan','marawan','mohamed'` - members could repeat
- lists are impelemented as linkedlist data structure
- `LPUSH` -> push from left -->
- `RPUSH` -> push from right <---
- `LPOP orders 1` -> pops the first element from the left
- `LPOP orders 2` -> first 2
- `RPOP orders x` pops the first x elements from the right
- `LLEN` -> len of the list
- `LRANGE orders 0 1` -> get the first to2 elements (we can go from end with negative)
- `lpos orders sagat` -> get the position of the sagat member
### Used for
- Queues
	- a queue is a redis listImagine Redis contains

```
queues:emails

----------------------------------------
Job A
Job B
Job C
----------------------------------------
```

Each item is one serialized Laravel Job.

You can inspect one:

```
LRANGE queues:emails 0 -1
```

You'll get something like

```
{
    "uuid":"...",
    "displayName":"App\\Jobs\\SendEmailJob",
    "job":"Illuminate\\Queue\\CallQueuedHandler@call",
    "data":{
        ...
    }
}
```

Laravel stores

- class name
- constructor parameters
- attempts
- timeout
- uuid
- queue name

Everything needed to recreate the Job object.


- Task processing
- Notifications
- Recent searches
- Chat history
```zsh
flushdb # removes all keys in redis
DEL key_name # remoes only the key name
```

---
## Hashes
- multiple types
- `HSET books:1 key:value`
- `HSET books:1 rating:8`
- `HGET books:1 rating` -> gets the rating property of the books hash
- `HGETALL books:1` -> get the property names amd the keys
- `HEXESISTS books:1 title` -> check if books hash has title property
- `HKEYS books:1` -> get all the keys of books:1 hash
- `HVALS books:1` -> get all the values of books:1 hash
- `HDEL books:1 author` -> delete the key author from books:1 hash
- `DEL books:1` -> delete the entire hash
### Used for
- User profiles
- Product information
- Configuration
- Metadata
---

## Sorted Sets (Z-Sets)
- every member has a score
- `ZADD leaderboard 1400 alice`
- `ZRANGE leaderboard 0 -1 WITHSCORES` - get all members with their scores
- `ZREVRANGE leaderboard 0 9` - get top 10
### Used for
- Leaderboards
- Ranking
- Search suggestions
- Priority queues
- Scheduled jobs
- Trending posts
---

## Stream
- Streams are append-only logs.
```
Order Created

↓

Payment Received

↓

Item Packed

↓

Shipped

↓

Delivered
```
- Nothing is deleted automatically.
- New events are appended.
### Used for
- Event sourcing
- Messaging
- Kafka-like systems
- Audit logs
- IoT devices
---
## Bitmap
- Stores millions of true/false values efficiently.
Instead of
```
User1 -> true
User2 -> false
User3 -> true
```
Redis stores
```
101001101101...
```
- `SETBIT login:2026-07-24 125 1` -> user 125 logedin today

### Used for
- Daily login tracking
- Active users
- Feature flags
- Attendance
---
# Bitfield
Stores multiple integers inside one string.
Useful when memory matters.
### Used for
- Device registers
- Packed counters
- Game state
- IoT
---
## HyperLogLog
Suppose
```
1 billion visitors
```
You don't care exactly who visited.
You only need
```
How many unique visitors?
```
Redis answers using only around 12 KB of memory.

### Used for
- Unique visitors
- Analytics
- Counting distinct IPs
Example
```
PFADD visitors ip1 ip2 ip3

PFCOUNT visitors
```

---
## Geospatial
Stores coordinates.

```
Restaurant A

Latitude
Longitude
```
Redis can answer
```
Show restaurants within 5 km.
```
### Used for

- Nearby restaurants
- Ride sharing
- Delivery
- Maps
- Store locator

Example

```
GEOADD stores 31.2001 29.9187 alex
```
---


# Performance Patterns
When people talk about **Redis performance patterns**, they mean **common ways of using Redis to make applications faster, more scalable, and more efficient**. They're not specific Redis features, but proven design patterns.

# 1. Cache-Aside (Lazy Loading)
**Most common pattern.**

The application checks Redis first.

If the data isn't there, it loads it from the database, stores it in Redis, and returns it.
```
Request
    |
    ▼
Redis?
    |
 ┌──┴──┐
 │ Hit │────────► Return data
 └─────┘
    │
    ▼ Miss
Database
    │
    ▼
Save in Redis
    │
    ▼
Return data
```
**Use when:**
- Product pages
- User profiles
- Expensive queries
---
# 2. Write-Through Cache
Whenever you write to the database, you also update Redis immediately.
```
Application
     |
     ▼
Database
     |
     ▼
Redis
```
### Pros
- Cache always fresh.
### Cons
- Every write updates two systems.

---
# 3. Write-Behind (Write-Back)

Application writes to Redis only.
Redis writes to the database later.

```
Application
      |
      ▼
Redis
      |
 (later)
      ▼
Database
```
Used when writes are extremely frequent.
Examples:
- Analytics
- Counters
- Gaming
---
# 4. Read-Through Cache

Instead of your application managing cache misses, the cache layer automatically loads data from the database.

```
Application
     |
     ▼
Redis
     |
 Database
```

Your application doesn't know whether the data came from Redis or the database.

This pattern is common in some caching systems but isn't built into Redis itself; applications or libraries implement it.

---
# 5. Distributed Locking

Prevent multiple processes from doing the same work.

Example:

Two workers receive:

```
Generate monthly report
```

Without locking:

```
Worker A
Worker B

↓

Both generate it.
```

With Redis:

```
SET report-lock "locked" NX EX 30
```

Only one worker gets the lock.

---
# 6. Rate Limiting

Count requests using Redis.

```
User

↓

Redis Counter

↓

1
2
3
4
5
```

After

```
100 requests
```

Reject.

Laravel:

```
RateLimiter::attempt(...)
```

Internally Redis performs operations like:

```
INCR
EXPIRE
```

---
# 7. Session Store

Instead of saving sessions on disk:

```
PHP

↓

Redis

↓

session:abc123
```

Benefits:

- Fast
- Shared between servers
- Easy expiration

---
# 8. Queue Pattern

Workers pull jobs from Redis.
- datastructure used: Lists , ZSET ,hashes

```
Application

↓

Redis Queue

↓

Worker 1

Worker 2

Worker 3
```

Laravel:

```
SendEmailJob::dispatch();
```

Worker:

```
php artisan queue:work
```
---
# 9. Pub/Sub

Applications communicate through channels.

Publisher:

```
publish

↓

Redis

↓

Subscribers
```

Useful for

- Notifications
- Chat
- Live updates
---
# 10. Leaderboards

Sorted Sets.

```
Alice  900
Bob    700
John   300
```

Get Top 10 instantly.

---

# 11. Counters

Instead of SQL

```
UPDATE page_views
SET count = count + 1
```

Use

```
INCR page_views
```

Redis handles millions of increments per second.

Used for

- Likes
- Downloads
- Views
- Votes

---

# 12. Sliding Window

Rate limiting over time.

Instead of

```
100 requests/hour
```

Track timestamps in a sorted set.

```
Request

↓

Sorted Set

↓

timestamp
timestamp
timestamp
```

Delete entries older than one hour.

---

# 13. Delayed Queue

Run work later.

Store jobs in a sorted set.

Score

```
Current Time + Delay
```

Worker checks:

```
score <= now
```

and executes the job.

Used for

- Reminder emails
- Scheduled notifications
- Retry logic

---

# 14. Caching Computed Results

Instead of recalculating:

```
Sales Report

↓

5 seconds
```

Compute once.

Store:

```
report:2026-07
```

Later:

```
GET report:2026-07
```

Returns instantly.

---

# 15. Deduplication

Prevent duplicate work.

Example:

```
Send Email

↓

Redis Set

↓

Already Sent?

Yes

↓

Skip
```

---
# Integration (Laravel)
## Caching

```php
interface CacheServiceInterface
{
	public function get(array $keyData):mixed;
	public function put(array $keyData , array $data , int $ttlseconds):void;
		
}
```

```php
class CacheService implements CacheServiceInterface {
    private const PREFIX = 'feature_name:';
	// always consider adding a private function to generate the key from the given array data , let accountId , platform , username , kind all to be $keyData
	
	private function generateKey(int $accountId, string $platform, string $username, ?string $kind = null): string

    {
        $platform = $this->normalizePlatform($platform);
        $username = $this->normalizeUsername($username);
        $base = self::PREFIX."{$accountId}:{$platform}:{$username}";

        if ($kind === null || trim($kind) === '') {
            return $base;
        }

        return "{$base}:".$this->normalizeKind($kind);

    }
    
    public function get(array $keyData){
	    $result = Cache::get(
		    $this->generateKey(...$keyData)
	    );
	    return is_array($result)? $result:null;
    }
    
    public function put(array $keyData , array $data,int $ttl){
	    try{
		    Cache::put($this->generateKey(...$keyData),$data,$ttl);
	    }
	    catch(Throwable $e){
		    Log::warning("Failed to cache data");
	    }
    }
    
    
}
```
---
# **3. Common Redis Caching Usage Patterns**

## **3.1 Cache-Aside (Lazy Loading)**

Most popular pattern

- The **application is responsible for managing the cache**.
    
- When a client requests data:
    
    1. The application checks Redis first.
        
    2. If the data exists (**Cache Hit**), Redis returns it immediately.
        
    3. If the data doesn't exist (**Cache Miss**), the application fetches it from the database.
        
    4. The application stores (backfills) the retrieved data in Redis for future requests.
        
    5. The application returns the data to the client.
        
    

**When should you use it?**

- Read-heavy applications.
    
- Data that doesn't change frequently.
    
- Product details, user profiles, and configuration settings.
    
- When you want full control over what gets cached and when.
    

**Important:** When updating the database, you should invalidate or update the corresponding Redis key. Otherwise, users might receive stale data.

## **3.2 Read-Through Cache**

- The **caching layer is responsible for loading missing data** from the database.
    
- The application always requests data through the cache.
    
- If the requested data exists, the cache returns it.
    
- If there is a cache miss, the caching layer fetches the data from the database, stores it in the cache, and returns it to the application.
    

**When should you use it?**

- When you want to simplify application-level caching logic.
    
- When multiple services use the same caching abstraction.
    
- When your caching infrastructure supports automatic cache loading.
    

**Important Redis distinction:** Redis itself does NOT automatically implement read-through caching. You need an application-side caching library or a custom cache wrapper to implement this behavior.

**Key difference from Cache-Aside:** Both use lazy loading, but the responsibility for handling cache misses differs:

- Cache-Aside → Application loads missing data.
    
- Read-Through → Caching layer loads missing data.
    

## **3.3 Write-Through Cache**

- The **caching layer is responsible for handling writes**.
    
- The application sends the updated data to the caching layer.
    
- The caching layer:
    
    1. Writes the data to the database synchronously.
        
    2. Updates the cached data in Redis.
        
    3. Returns a success response to the application only after the required writes succeed.
        
    

**When should you use it?**

- When cached data must be updated immediately after writes.
    
- When read-after-write consistency is important.
    
- User profiles, account settings, and frequently accessed configuration.
    

**Disadvantages:**

- Every write involves both the cache and the database.
    
- Higher write latency because the application waits for the database operation.
    
- Partial failures can cause inconsistencies if one write succeeds and the other fails.
    
- Requires failure-handling and retry mechanisms.
    

## **3.4 Write-Behind (Write-Back) Cache**

- The **caching layer handles writes and persists them to the database asynchronously**.
    
- The application sends the updated data to the caching layer.
    
- The caching layer:
    
    1. Writes the data into Redis (or its internal write queue).
        
    2. Immediately acknowledges the write to the application.
        
    3. Asynchronously batches and persists the changes to the database later.
        
    

**When should you use it?**

- Write-heavy applications with high write throughput.
    
- When reducing database write load is important.
    
- When eventual consistency is acceptable.
    
- Analytics, counters, metrics aggregation, and high-volume event processing.
    

**Disadvantages:**

- The database might temporarily contain outdated data.
    
- If cached writes are lost before persistence, data can be lost.
    
- Requires reliable background processing, retries, and recovery mechanisms.
    
- More complicated consistency and failure management.
    

**Important:** Write-behind introduces a durability risk. Redis should not be treated as a reliable write queue by itself unless its persistence and recovery guarantees meet your requirements. For critical data, use a durable queue or log, such as Kafka.

## **Visual comparison of the four patterns**

![Is your caching strategy holding you back?](https://images.openai.com/static-rsc-4/_gZQo8Gcw8ssjzcMeVo_7jUdGr77gA3OVHWPBFRHZg6_R2EvqeE7LIANNQw0EpGws9Fi3pqnkmUX7-F37Vazjk1RSdmoSZnqHMuJqgQGTyrmIc61a94EdfGuleDRhjtskqEHMLwj9rWZ-mIIrP_ukdbkcn0VVx3dPjEcbDn-eTc?purpose=inline)
