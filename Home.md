<img src="https://github.com/hyperledger/iroha/blob/fix/docs/docs/iroha_header.png" />

***

## Getting started

1. Start with reading [contribution guide](https://github.com/hyperledger/iroha/wiki/How-to-contribute)  
2. Setup Iroha development environment. Follow [the guide](https://hyperledger.github.io/iroha-api/#build). You are suggested to use IDE of your choice, and if you may obtain JetBrains CLion — you'd better use it.
3. Build the system, explore its capabilities with CLI and tests.
4. Communicate with Maintainers team by any means available to resolve your questions.

## Quick navigation

| API | Guides & Tutorials | Architecture | Feature set | Quality Assurance & Benchmarking |
|-----|--------------------|--------------|-------------|----------------------------------|
| [Commands](https://hyperledger.github.io/iroha-api/#commands) | [Hands-on video](https://www.youtube.com/watch?v=Hf_5j0b6TZM&feature=youtu.be)|[Data model](https://soramitsu.atlassian.net/wiki/spaces/IS/pages/165734/Data+model)|||
| [Queries](https://hyperledger.github.io/iroha-api/#queries) |[Launching Iroha on multiple nodes](https://soramitsu.atlassian.net/wiki/spaces/IS/pages/12517377/Create+swarm+network+of+Iroha+nodes)|[Component diagram](https://soramitsu.atlassian.net/wiki/spaces/IS/pages/1725585/Class+diagram+for+v0.95)|||
| | [Debugging Iroha in docker container](https://soramitsu.atlassian.net/wiki/spaces/IS/pages/20480024/On+the+travel+of+remote+debugging+in+the+glory+container)|[Permission model](https://soramitsu.atlassian.net/wiki/spaces/IS/pages/20676636/Permission+model+proposal)|||

## Current state
_Version v0.95 Preview:_
- Transport layer: Google protobuf & gRPC 
- Pluggable consensus layer: YAC consensus algorithm (sunny day scenario)
- Peer service (w/o hot join of peers)
- RBAC permission model (ETA: start of October 2017)
- CQRS (command-query responsibility segregation)
- Builds in Linux, macOS, docker environment
- Interactive and batch mode for C++ CLI (console line interface) client application
- Tracking state of transaction with RxCpp
- Ametsuchi database 
    - blockstore — flat files
    - ledger state (_world state view_) — PostgreSQL
    - block index — Redis


```
                                                  ..|..
                                                 ..*|*..
                                                .>*\*/*<.
             ..|..                              .--*O*--.                
            ..*|*..          ..|..              .>*/*\*<.          *|*   
           .>*\*/*<.        ..*|*..              /.*|*.\          *\*/*  
           .--*O*--.       .>*\*/*<.               ^|^            -*O*-  
           .>*/*\*<.       .--*O*--.                |             */*\*  
            /.*|*.\        .>*/*\*<.                |              *|*           
              ^|^           /.*|*.\                 |               |    
               |              ^|^                                   |    
               |               |                                    |    
               |               |                                    |    
                               |                                    |    
                               |                    
                               |               ::::::::::..       ...       ::   .:   :::.
                                 ━━┬──┏─┓──┬━━ ;;;;;;;``;;;;   .;;;;;;;.   ,;;   ;;,  ;;`;;
                                  ━┼──┗─┛──┼━  [[[ [[[,/[[['  ,[[     \[[,,[[[,,,[[[ ,[[ '[[,
                                   │       │   $$$ $$$$$$c    $$$,     $$$"$$$"""$$$c$$$cc$$$c
                                   │       │   888 888b "88bo,"888,_ _,88P 888   "88o888   888,
                                   ┃       ┃   MMM MMMM   "W"   "YMMMMMP"  MMM    YMMYMM   ""`
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```