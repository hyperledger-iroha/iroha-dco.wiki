The basic goal of the system is to maintain different balances of digital assets via processing transactions. Transactions define changes in state for different accounts so this could be a change of assets that an account has, or creation of new assets. There are other different subgoals, such as to be able to add some metainformation along with asset transfers – text messages, attachments. 

## Stakeholders
**Client** – regular person, who want to create transactions of digital assets, or other features 
**Service provider** (financial institutions, insurance companies, governments etc.) – they provide services to their clients (end-users) 

_to be extended_

## Epics

|#|Title|Epic user story|
|---|---|---|
|1|[Domains, accounts](https://github.com/hyperledger/iroha/wiki/Domains-&-accounts-user-stories)|As a client, I want to have domains and accounts in the system|
|2|[Assets](https://github.com/hyperledger/iroha/wiki/Assets-user-stories)|As a client, I want to use assets in the system|
|3|[Peers](https://github.com/hyperledger/iroha/wiki/Peers-user-stories)|As a service provider, I want to store data in distributed network of nodes, so that I will lower expenses for the infrastructure regarding safety concerns|
|4|[Permissions](https://github.com/hyperledger/iroha/wiki/Permissions-user-stories)|As a client, I want to have permissions which cover domains, assets, and accounts in the system|
|5|API|As a service provider, I want to have external interface in the system which lets clients to use my services provided in the system so that I would have a bigger number of clients overall|
|6|[Validation](https://github.com/hyperledger/iroha/wiki/Validation-user-stories)|As a user, I want to be sure that no other user in the system can store fake data on the ledger, so that I trust the system|
|7|Interledger communication|As a client, I want to use the Iroha and other ledgers seamlessly|
|8|Smart contracts|As a standalone developer or company, I want to be able to write, save, update, delete, and execute smart contracts in the system, so that I can meet my business goals|