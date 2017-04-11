# Synchronize Transactions
Synchronize Transactions is an algorithm that synchronizes Transactions held by peers.
Keep in sync with other peers using Ametsuchi's merkle tree.

## # Algoritm Summary
### Rpc service function
- `checkHash (block_id, hash)`
    - send
        - `block_id`: position of block_id indicated by hash
        - `hash`: hash value
    - return
        - `isRoot`: Determine if it is a hash of root
        - `correct`: The same block_id's hash is equal to hash sent
        - `incorrect`: The same block_id's hash is different from the sent hash
        - `notexist`: can not get hash of block_id's position
- `fetchStreamTransaction (block_id)`
    - send
        - `block_id`: Get transaction after` block_id`.
    - resultReceiveFunction (index, tranasction)
        - Call `download (index, transaction)`
        - If you receive `endpoint` call` download_end (index) `.
    - requestReceiverFunction (`block_id`)
        - Return data to the stream from the top transaction of the block specified by `block_id` in the form (id, transaction).
        - After sending the current top block, send endpoint and finish streaming.
### using common function
- `checkHashAll (block_id, hash)`
    - `checkHash (block_id, hash)` to all active peers.
    - The peer who receives it compares it with its own Hash and returns correctness.
    - Correct if the correct response is 2 * f + 1 or more correct otherwise incorrect
- `download (index, transaction)`
    - `transaction` is received and temporarily stored in the form of` temp_transactions_ [index] = transacrtion` in the unordered_map.
    - At this time, if the size of `temp_transactions_` exceeds the allowable amount, delete the oldest saved one.
- `download`
    - Include `temp_transactions_ [current_]` to ametsuchi and increment `current_` as long as` temp_transactions_.count (current_) `is present.
    - transactions that have already been appended are erased each time.
    - Cause `fetchStreamingTrsanasctions` to be aborted and` DOWNLOAD_ERROR` if the `current_` has not changed for a certain period of time and the destination is changed (transaction after current_ exists in temp).
    - When `current_` is updated and a new block is added Throw` chcekHash (current_block_, root_hash) `and return` DOWNLOAD_FINISHED` if `isroot` = true and` correct` comes back
    - Otherwise it returns `DOWNLOAD_ONGOING`.
- `downloading`
    - As long as it is `inactive`, keep calling` download`.
    - When you are currently in `step 4`, do the following operations according to the return value of` download`.
        - `DOWNLOAD_FINISHED`: Go to` step 5`
        - `DOWNLOAD_ERROR`: Go to` step 1`
    - Exit when `active`.
- `clearCache`
        - Erase all contents of `temp_transactions_`.

### main step
1. Perform identical determination of Root Hash
    1. Correct: Terminates Synchronize Transactions.
    12 inCorrect: to `step 5`
2. Make yourself inactive.
    1. If you are already inactive, go to `step 3`
    2. Make yourself inactive.
    3. Issue PeerSetActive (myself, false) Transaction to other peers
    4. Call `downloading`
    5. Call `clearCache`
3. Search where hash to broken
    1. This is a binary search, but it depends on the capacity of the merkle tree's capacity / machine.
    2. Make the same decision of hash by appropriately designating the position of block from Merkle Tree.
    3. If it is correct, check the right side if incorrect to examine the left side of the current position
    4. If it can not be examined further, change the place to 4 as `broken_id`
4. Receive transactions data
    1. Acquire the data after `broken_id` from the leader peer.
    2. Throw the request of `fetchStreamTransaction (broken_id)` to the leader peer
    3. Call `downloading`.
    4. If `fetchStreamTransaction` does not respond, go to` 1`
5. Make yourself active.
    1. Terminate if you are already active
    2. Make yourself active
    3. Issue PeerSetActive (myself, true) Transaction to other peers

### tip
"Time when` current_` was last updated "is touched when the initial value enters` MAX`` ​​step 4`.
`Download` /` donload (index, transaction) `/` downloading` is managed by one class `SynchronizeDownload`