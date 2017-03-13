# Objects:

 - **Currency**
  - name
  - value
  - domain
  - owner/issuer (maybe multiple, via multisignature)
  - *applicable commands*
     * add
     * transfer
     * remove (should only work on currency held in the account being applied on, e.g., the creator of the transaction or one of the signatories in the case of a multisignature transaction
     * multisignature add
     * multisignature transfer
     * multisignature remove
     * issue/revoke add permissions
     * issue/revoke remove permissions
     * issue/revoke transfer permissions

 - **complex asset**
  - possible complex object, e.g., struct, list, or key-value map
  - *applicable commands*
     * add
     * transfer
     * remove
     * multisignature add
     * multisignature transfer
     * multisignature remove

 - **message/blob**
  - text or data blob
  - *applicable commands*
     * store
     * multisignature store

 - **peer**
  - IP
  - public key
  - trust score
  - *applicable commands*
     * add
     * remove
     * change permission
     * multisignature add
     * multisignature remove
     * multisignature change permission

 - **domain**
 	- name
 	- *applicable commands*
 	   * add
 	   * changeName
 	   * remove
 	   * mutlsignature add
 	   * multsignature changeName
 	   * multisignature remove

- **chaincode**
	- name
	- .class (for java, stored as blob?)
 	- *applicable commands*
 		* add
 		* update
 		* remove
 		* execute (given some object?)