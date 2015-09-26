2015-09-26T11:02:XX-05:00 [America/Chicago]

- 1975 IBM, System R: original relational DB system
- 2008 NoSQL
- 2012 NewSQL[?]

- But, really, it's pretty much all about the transactional guarantees of these DBs
- ACID: "more mnemonic than precise" (Brewer, 2012)
  * Durability: originally meant you write your redo log to an archive tape, later you fsync to disk, and even later replication
  * Consistency
    - First, the 'C' in ACID is *not* the 'C' in the CAP theorem
    - 'C' is "tossed in to make the acronym work" (Hellerstein)
    - Now is thought to mean that the transaction moves the DB from one state to another while maintaining whatever invariants the DB is supposed to maintain
  * Atomicity
    - not about concurrency
    - about handling faults (crashes): you get either all or none of the writes that happen in a transaction
    - so, transactions are about operations on *multiple objects* while being able to roll back whatever partial operations you've made
    - speaker would call this instead "abortability"
    - nice thing about aborts: all sorts of failures (deadlocks, network faults, power failures, constraint violations) can all be considered aborts
  * Isolation
    - textbook definition: serializability, that transactions appear to execute one after the other; each appears to have the whole DB to itself
    - in practice, there are various levels of isolation (which date back to System R)
    - and, in fact, the names we've given them (e.g., "read committed," "repeatable read", etc.) reflect implementation decisions of a 1970s IBM system, which is why no one understands them

- Read committed: two anomalies are not allowed: dirty reads and dirty writes
  * dirty reads: reading uncommitted data
  * dirty writes: 
  * does *not* disallow read skew: allows a reader to see different parts of the DB at different points in time
- Repeatable read: meant to prevent read skew
  * usually implemented as snapshot isolation / MVCC
    - MySQL: repeatable read
    - SQL Server: snapshot
    - Oracle: serializable (even though it's not)
- Serializability: meant to prevent write skew
  * write skew:
    - read something
    - make decision
    - write decision to DB
    - by the time the write is committed, the premise of the decision is no longer true
  * how do you implement serializability?
    - original technique is 2-phase locking: take a shared lock on everything you read; doesn't prevent others from reading, but it does prevent them from writing; you need to hold this lock until the end of the transaction
      * this can cause some serious slowdown
    - newer techniques
      * literally execute everything in a serial order
        - this only works if each txn is really fast
        - so locality of data is important
      * detect conflicts and abort (serializable snapshot isolation, postgres 9.1)
        - similar to 2-phase locking, but you don't prevent competing writes, you just record everything and, at the end of the transaction, you look at the possible conflicts and determine if serializability would be violated (and if so, abort)

- Okay, but how do transactions work when you don't have everything in one DB (microservices, stream processing)?
- What people actually do is draw a transactional boundary around each service and don't try to get transactions *across* services.
  * And there's a good reason for this, because if you want serializability across services, you tend to amplify failure. (You need consensus among the services involved in the transaction, so when one service goes down...)
  * Even harder if your services are geographically distributed
- So what might you do instead?
  * You might have compensating transactions
    -  commit a transaction in one service, try and fail a xaction in a second service, then go back to the first and try to undo the original xaction
  *  Or you might just apologize and fix up the data afterwards
- Really, you're just (poorly) implementing transactions over again
- So what else might you do?
  - Right now we have (or could have) eventual consistency
  - We probably can't get serializability without giving up the very properties we like in distributed services
  - So *maybe* we can achieve causal consistency efficiently. It's not currently known.
