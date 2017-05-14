# Architecture

```
---+------------------------------
   | * User programmable (Provide SDK / default grpc api) 
 +-┼-------------------+
 |     API Layer       | 
 +-┼--------------┼----+
---┼--------------┼----------------
   |(1)           |
   |Transaction   |Query
   |   builder    |  repository
┌--┼----------┐   |    
|  |sumeragi  |   |
|┌-V---------┐|   |
|| stateless ||(2)|
|├-----------┤|   |
|| stateful  ||(3)|
|└-|-------|-┘|   |
└--┼-------┼--┘   |
   |       |      └----------------------┐
   |       └------------------------┐    |
   |                                |    |
   |consensus building              |(5) |
┌--┼---------┐             ┌--------V----v-┐     ┌-------┐
| connection |(4)          |   repository  |-----| model |
└-----┼------┘             └--------┼------┘     └-------┘
      |                             |
Infra=┼=============================┼===========
      |implement                    |implement
   ┌--┼---┐                      ┌--┼--┐
   | grpc |                      | D B |
   └------┘                      └-----┘
```

# File structure

```
core/
  ┣━ config    // config loader
  ┣━ consensus // sumeragi
  ┣━ cryptos   // sha3 / ed25519, (RSA?) and so on
  ┣━ utils     // datetime / random / exception / logger 
  ┣━ membership_service // view change / add peer
  ┣━ chaincode // chaoncode machine (parser?, lxc?)
  ┣━ runtime   // it had be called executor before. What is best name?
  ┃   ┣━ permission // permission validator
  ┃   ┗━ command    // operate some commands
  ┣━ connection // grpc / (HTTP server?) 
  ┗━ infra     // it contains implements what depend on other library. 
      ┣━ config // loader with json.
      ┣━ crypto // sha3 with keccak lib / ed25519 with orlp
      ┗━ utils  // logger with spdlog
include/generated // flatbuffers generated file      
flatbuffers/    // flatbuffers scheme      
```

# Microservice architecture (*from v1.1*)

We are working on a design for a microservice architecture using **CQRS** (Command Query Responsibility Segregation). The intuition is that because the Iroha distributed ledger is a state machine, we can separate asynchronous components into microservices, that can then run independently from each other as atomic units. With respect to Iroha, these components are:

* stateless validation
* chaincode
* ordering
* stateful validation
* consensus
* query API

This fits in nicely with the [draft proposal of the overall Hyperledger architecture](https://docs.google.com/document/d/1bdr4MdnpUvv_3jN5DYSNp1ctjKGPH7K_yiMSQYcwBBo/edit#heading=h.xtf7kbpfleft), where services like consensus, chaincode, communication, data storage, etc. are separated into different modular layers.