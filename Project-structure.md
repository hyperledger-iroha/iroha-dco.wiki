# Architecture

```
---+------------------------------
   | * User programable (Provide SDK / default grpc api) 
 +-┼-------------------+
 |     API Layer       | 
 +-┼--------------┼----+
---┼--------------┼----------------
   |(1)           |
   |Transaction   |Query
   |   builder    |  repository
┌--┼----------┐   |    
|  |sumeragi  |   |    * User programable     
|┌-V---------┐|(2)|   ┌-------------┐   
|| stateless ┼┼---┼---┼->           |    
|├-----------┤|(3)|   | chain code  |     
|| stateful <┼┼---┼---┼-(optional)  |     
|└-|-------|-┘|   |   └-┼----┼------┘    
└--┼-------┼--┘   |     |    |
   |       |      └-----┼----┼-----------┐
   |       └------------┼----┼------┐    |
   |                    |    |      |    |
   |consensus building  |    |      |(4) |
┌--┼---------┐          |  ┌-┼------V----v-┐     ┌-------┐
| connection |          |  |   repository  |-----| model |
└-----┼------┘          |  └--------┼------┘     └-------┘
      |                 |           |
Infra=┼=================┼===========┼===========
      |implement        |implement  |implement
   ┌--┼---┐          ┌--┼---┐    ┌--┼--┐
   | grpc |          | JAVA |    | D B |
   └------┘          └------┘    └-----┘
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