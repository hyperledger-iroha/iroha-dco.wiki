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
├── benchmark
│   └── crypto
├── config
├── core
│   ├── consensus
│   │   └── connection
│   ├── crypto
│   ├── infra
│   │   ├── config
│   │   ├── connection
│   │   ├── crypto
│   │   ├── protobuf
│   │   ├── repository
│   │   │   └── consensus
│   │   ├── server
│   │   ├── service
│   │   └── virtual_machine
│   │       └── jvm
│   ├── repository
│   │   ├── consensus
│   │   └── domain
│   │       └── instance
│   ├── server
│   ├── service
│   ├── transaction_builder
│   │   ├── add
│   │   ├── helper
│   │   ├── remove
│   │   ├── transfer
│   │   ├── type_signatures
│   │   │   └── commands
│   │   └── update
│   ├── util
│   ├── validation
│   └── virtual_machine
├── docker
│   ├── build
│   │   ├── config
│   │   └── scripts
│   ├── config-discovery
│   └── dev
│       └── scripts
├── docs
├── jvm
├── peer
├── protos
├── smart_contract
│   ├── SampleCurrency
│   ├── Test
│   ├── java_tests
│   └── repository
├── test
└── tools
```