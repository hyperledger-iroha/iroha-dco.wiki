# Glossary

This page contains terms, such as names of components, or acronyms.

***

- Iroha — distributed ledger technology
- Ametsuchi — storage component of Iroha, that store blocks, indexes, and latest ledger state (called world state view) 
- Peer — member of decentralised blockchain network 
- Client — external member of the network who sends a transaction containing one or many commands or query to the system or send chaincode transaction, which is translated into program, running in blockchain network and generating one or series of transaction according to rule stated
- Transaction — state-changing request, e.g. to add assets to the account of the user
- Command - a single state-changing action in the system 
- Query — idempotent operation, non state-changing request of data from ledger state (e.g. current balance). 
- Chaincode — code that is running on the peers and is able to generate transactions (e.g. spend 10% of monthly income for charity each month)
- Batch of transactions — ordered set of transactions. The order matters to perform request of changing the state, e.g. user may withdraw portion of assets only after they were added to the account.
- Plain transaction — transaction without chaincode
- Chaincode transaction — transaction with chaincode
- Ledger — a shared log of all applied transactions
- World state view (WSV) — current snapshot of the ledger, which contains state of accounts, states, and other entities in the chain 
- Validation — a process of verifying transaction against business rules
- Stateless validation — performs checks of schema validity and signatures of the transaction.
- Stateful validation — this one more intensively use WSV, therefore slower. Checks the permissions and possibility of the action, business rules (e.g account has enough money for transfer).
- Consensus — agreement of peers on proposal
- Proposal - block, which contains transactions. Peers vote for this block, depending on consensus algorithm.
- Signatory — public key, that is added to the account. Acts as a separate, another identity of the account
- Sumeragi — reputation-based consensus algorithm
- Hijiri — algorithm of the reputation recalculation and leader election
- Torii — data transmission service, entrypoint for transaction and query pipeline
- TLD — top level domain