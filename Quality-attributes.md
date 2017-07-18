## Performance efficiency 
### Capacity
_Is it capable of handling the imposed load?_ 

| Name | PE-001 |
|------|--------|
|Quality Attribute | Capacity | 
|Stimulus | Have a throughput that allows to execute the system in business environment|
|Source of stimulus | Service provider |
|Environment | Runtime|
|Artifacts | System |
|System response | System handles transactions within defined range of throughput |
|Measure(s) | Throughput of the system (number of committed valid transactions) is not less than 100'000 transactions per second |

### Time-behavior
_How quickly does the software respond?_

| Name | PE-002 |
|------|--------|
|Quality Attribute | Time-behaviour | 
|Stimulus | Know the status of transactions|
|Source of stimulus | User |
|Environment | Runtime, wireless (cellular) networks are used by user to connect to the system|
|Artifacts | System, client application |
|System response | System tells the user about current state of transaction, if it is completed or failed |
|Measure(s) | Latency between sending a transaction from client device and receiving a response containing the status of transaction is less than 3 seconds |

## Reliability
### Availability

_description_

| Name | R-001 |
|------|--------|
|Quality Attribute | Availability | 
|Stimulus | Cause a crash in the node of the system (such as runtime exception) |
|Source of stimulus | Internal to the system |
|Environment | Runtime |
|Artifacts | System, Iroha node |
|System response | The system stops interoperating with failed node and uses another node to communicate with. |
|Measure(s) | No more than F nodes can be failed at the same time, where 3F+1 is a total number of nodes.|
| Notes | What if F is exceeded? There should be crash-tolerant behaviour, there might be a solution to run two networks (active redundancy), to create subnetwork within a system to work like a fail-switch.|

## Portability
### Insatiability

_description_

| Name | R-001 |
|------|--------|
|Quality Attribute | Insatiability | 
|Stimulus | To install and run the system on hardware |
|Source of stimulus | Service provider |
|Environment | System is deployed and installed, runtime |
|Artifacts | System |
|System response | The system is installed and runs without failures related to hardware. |
|Measure(s) | System utilised not more than 16GB of ram, and requires at least 4 cores in CPU. |

