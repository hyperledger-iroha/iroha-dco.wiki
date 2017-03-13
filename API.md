Objects:

 - **Currency**
  - value
  - domain
  - owner/issuer (maybe multiple, via multisignature)
  - *applicable commands*
     * add
     * transfer
     * remove (should only work on currency held in the account being applied on, e.g., the creator of the transaction or one of the signatories in the case of a multisignature transaction
     * issue/revoke add permissions
     * issue/revoke remove permissions
     * issue/revoke transfer permissions

 - **complex asset**
  - possible complex object, e.g., struct, list, or key-value map
  - *applicable commands*
     * add
     * transfer
     * remove

 - **message/blob**
  - text or data blob
  - *applicable commands*
     * store

 - **peer**
  - IP
  - public key
  - trust score
  - *applicable commands*
     * add
     * remove
     * change permission