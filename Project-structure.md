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
┌--┼---------┐             ┌--------V----v-┐     ┌------------┐
| connection |(4)          |   runtime     |-----| permission |
└-----┼------┘             |    ┌----------┤     └------------┘
      |                    |    |repository| 
      |                    └----┴---┼------┘
Infra=┼=============================┼===========
      |implement                    |implement
   ┌--┼---┐                   ┌-----┼-----┐
   | grpc |                   | Ametsuchi |
   └------┘                   └-----------┘
```

# File structure

```
.
├── benchmark // code for benchmark 
├── cmake     // code for benchmark 
├── config    // sample config file
├── core
│   ├── ametsuchi // repository.  wrapper of ametsuchi.   
│   ├── chaincode // In now, only directory. ;(
│   ├── consensus // sumeragi's implementation
│   ├── crypto    // public encryption / sha3 interfaces
│   ├── infra     // code depend on other library implementation
│   │   ├── ametsuchi // In now, ametsuchi is embedded
│   │   │   ├── include
│   │   │   │   └── ametsuchi
│   │   │   │       ├── generated
│   │   │   │       └── merkle_tree
│   │   │   └── src
│   │   │       └── ametsuchi
│   │   │           └── merkle_tree
│   │   ├── config           // config loader using json library.
│   │   ├── connection       // grpc connection 
│   │   ├── crypto           // sha3 with keccak lib / ed25519 with orlp
│   │   └── service
│   │       └── flatbuffers  // flatbuffers suppert service
│   ├── membership_service   // peer service implementation 
│   ├── runtime              // after consensus algorithm.
│   ├── service              // other important function 
│   └── utils                // logger, random, datetime and so on.
├── docker      // docker file and build script
├── docs        // document but, this wiki is better in now ;)
├── peer        // contains int main(){}
├── schema      // flatbuffers scheme 
├── test        // test code
│   ├── ametsuchi // ametsuchi's test
│   │   ├── ametsuchi
│   │   ├── generator
│   │   └── module
│   ├── ametsuchi_iroha 
│   ├── module    // unit test
│   │   ├── config
│   │   ├── connection
│   │   ├── crypto
│   │   ├── expected
│   │   ├── membership_service
│   │   ├── service
│   │   ├── utils
│   │   └── vendor
│   └── scenario // integrate test
└── tools // tool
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