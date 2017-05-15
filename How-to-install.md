## How to setup environment / 環境設定
Basically iroha uses docker. / 基本的にdockerを使います
- install docker [docker docs](https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository)

## How to install / インストール方法
There is image contains iroha binary in [DockerHub](https://hub.docker.com/r/hyperledger/iroha-docker/).  
so you have to only ```docker pull``` 'v'

```
$ docker pull hyperledger/iroha-docker 
```
 
## Easy run iroha / 最速インストール方法
- 1 Node (for develop) / 1ノードでいろはを使う場合
```
$ docker run -u iroha -d -p 50051:50051 hyperledger/iroha-docker sh  -c "/iroha/scripts/run.sh"
```
  
and test(example)
```
$ docker run -it --rm  hyperledger/iroha-docker sh -c "/iroha/bin/test_sumeragi $TARGET"
IP:172.17.0.3
RPC response: OK!!
```
