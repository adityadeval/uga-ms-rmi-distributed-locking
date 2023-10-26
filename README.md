# Distributed String Array with Concurrency Control (Java RMI)

***Distributed String Array*** is a client-server system in Java. The server exposes an array of strings as a remote object, many clients read and change its elements at the same time over Java RMI, and a fair read/write lock on every element keeps concurrent updates consistent.

- **Course:** CSCI 8780 Advanced Distributed Systems, University of Georgia (UGA), Fall 2023 (Project 1), part of my M.S. in Computer Science
- **Stack:** Java, Java RMI, Gradle, JUnit
- **Team:** two people, with [Rajat Mhetre](https://github.com/mhetrerajat)

## How it works

```mermaid
flowchart LR
    A[Client A] -- "fetch element 3 for reading" --> S
    B[Client B] -- "fetch element 3 for reading" --> S
    C[Client C] -- "fetch element 3 for writing" --> S
    S["RMI server<br/>RemoteStringArrayImpl"] --> L["One lock per element:<br/>many readers, or one writer"]
    L --> E[("String array")]
```

Every element of the array has its own lock, and the server alone decides who holds it:

- Two or more clients can hold a read lock on the same element at the same time.
- Only one client can hold the write lock on an element, and then no other client can read or write it.
- A client that holds the write lock also holds the read lock.
- While a read lock is held on an element, no client can take its write lock.
- A client can write an element back to the server only while it holds that element's write lock. Otherwise the server refuses the write.

Two things keep a lock from being held for ever:

- **Automatic release on the server.** A lock that is not released is taken back after a timeout that is set in the server's configuration (default 10 minutes). A client that crashes cannot block the others.
- **Release on exit.** A client that ends normally gives back every lock it holds.

## What a client can do

- Ask for the capacity of the array.
- Fetch an element for reading, or for reading and writing.
- Print the string of an element, and append text to it locally.
- Write an element back to the server, and see whether the server accepted it.
- Release its lock on an element.
- List the read and write locks it holds.

## Sample session

One server (`array.initValue=string1,string2,string3`) and two clients, in the order the steps were typed. The output column is what the client printed.

| # | Client | Menu choice | Output |
|---|---|---|---|
| 1 | 1 | `3` fetchElementWrite, index 0 | `[Success]: Client[1] fetched string1 to localArray[0] with read/write permission` |
| 2 | 2 | `2` fetchElementRead, index 0 | `[Failure]: Client[2] does not have the permission to fetch 0th element from remote array` |
| 3 | 2 | `3` fetchElementWrite, index 0 | `[Failure]: Client[2] does not have the permission to fetch 0th element with write permission from remote array` |
| 4 | 2 | `2` fetchElementRead, index 1 | `[Success]: Client[2] fetched string2 to localArray[1] with read permission` |
| 5 | 1 | `2` fetchElementRead, index 1 | `[Success]: Client[1] fetched string2 to localArray[1] with read permission` |
| 6 | 2 | `3` fetchElementWrite, index 1 | `[Failure]: Client[2] does not have the permission to fetch 1st element with write permission from remote array` |
| 7 | 1 | `5` concatenate, index 0, `-edited` | `[Success]: Client[1] 0th string after concatenation operation: string1-edited` |
| 8 | 1 | `6` writeback, index 0 | `[Success]: Client[1] write back localArray[0] value string1-edited to server.` |
| 9 | 1 | `11` check my locks | `[DEBUG]: Read Locks: [1] \| Write Locks: [0]` |
| 10 | 1 | `7` releaseLock, index 0 | `[Success]: Client[1] releases all locks for 0th element` |
| 11 | 2 | `2` fetchElementRead, index 0 | `[Success]: Client[2] fetched string1-edited to localArray[0] with read permission` |
| 12 | 2 | `5` concatenate, index 0, `-again` | `[Success]: Client[2] 0th string after concatenation operation: string1-edited-again` |
| 13 | 2 | `6` writeback, index 0 | `[Failure]: Client[2] does not have the permission to write back 0th element to remote array` |

- Steps 2 and 3: while client 1 holds the write lock on element 0, client 2 can neither read nor write it.
- Steps 4 to 6: both clients read element 1 at the same time, and the write lock on it is refused while it is being read.
- Steps 10 and 11: after the release, client 2 reads the value client 1 wrote back.
- Step 13: a change made under a read lock stays local; the server refuses the write.

## Build and test

Needs Java 17 (the included Gradle 7.6 wrapper runs on Java 8 to 19).

```bash
./gradlew clean build
./gradlew test
```

The 13 functional tests start several clients against one server and check the lock rules:

```
rmiproject.EndToEndTest
  Test testReadWriteReadMultiClient() PASSED
rmiproject.ReadLockTest
  Test testFetchElementReadLockFailure() PASSED (2.5s)
  Test testFetchElementReadSuccess() PASSED
  Test testLockAcquisitionSuccess() PASSED
  Test testMultipleClientsReadingSameLock() PASSED
rmiproject.RemoteArrayTest
  Test testRemoteArrayCapacityPostInsert() PASSED
rmiproject.WriteLockTest
  Test testWriteLockAcquisitionSuccess() PASSED
  Test testWriteReadLockConflict() PASSED
  Test testWriteBackElementMultiClient() PASSED
  Test testWriteLockAlreadyTakenBySameClient() PASSED
  Test testReadWriteLockConflictSameClient() PASSED
  Test testReadWriteLockConflictDifferentClient() PASSED
  Test testWriteLockAlreadyTakenByDifferentClient() PASSED

SUCCESS: Executed 13 tests in 7.1s
```

The Gradle test report of the same 13 tests from October 2023:

![Gradle test report: 13 tests, 0 failures](./docs/test-report-2023.png)

## Run it

Start the server, then one or more clients, each in its own terminal:

```bash
./gradlew runRMIServer
./gradlew runRMIClient --console=plain
```

Both read a configuration file. Examples are in the repository:

```bash
./gradlew runRMIServer -Pconfig="$PWD/server-config-example.properties"
./gradlew runRMIClient --console=plain -Pconfig="$PWD/client-config-example.properties"
```

| Setting | Meaning |
|---|---|
| `remoteObjectBindName` | Name under which the array is registered. |
| `server.host`, `server.port` | Where the RMI registry runs. |
| `array.capacity` | Number of elements. |
| `array.initValue` | Starting strings, separated by commas. |
| `lock.timeout` | Time after which the server takes a lock back. |

## Key takeaways

- Java RMI: remote interfaces, the registry, and designing for calls that can fail on the network.
- The assignment left the locking rules open, so they were written down first and coded after.
- The server is the only authority: a client that believes it holds a lock proves nothing.
- A lock needs a timeout in a distributed system, because its holder can disappear without notice.
- Concurrency is tested with several clients at once, not one client at a time.
