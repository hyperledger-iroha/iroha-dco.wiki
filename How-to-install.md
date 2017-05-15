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

- 4 Node / 4ノードで開発を行う場合

run 4 docker container (hyperledger/iroha-docker) and set /iroha/config/sumeragi.json to like blow json.
```
docker run -it  hyperledger/iroha-docker bash
root@dsa3209432034 /$
root@dsa3209432034 /$ vi /iroha/config/sumeragi.json 
root@dsa3209432034 /$ ./iroha/bin/iroha-main
```
Sorry, In now, use bash

#### Node 1
```
{
  "me":{
    "ip":"172.17.0.2",
    "name":"mizuki",
    "publicKey":"jDQTiJ1dnTSdGH+yuOaPPZIepUj1Xt3hYOvLQTME3V0=",
    "privateKey":"iJy2wzgM0Ffmur2xDNlnhYK7CiAYZoup/045JXJTbUzuE9c6HeUIf7hoqtppEsZQncC1EEw+gGhboLcbMNKadw=="
  },
  "group":[
    {
      "ip":"172.17.0.2",
      "name":"mizuki",
      "publicKey":"jDQTiJ1dnTSdGH+yuOaPPZIepUj1Xt3hYOvLQTME3V0="
    },
    {
      "ip":"172.17.0.3",
      "name":"iori",
      "publicKey":"Ck9+QXOV8Irc4akisnaqyQjXxVWgBLn7oYVmpjzk+uo="
    },
    {
      "ip":"172.17.0.4",
      "name":"natori",
      "publicKey":"+82J26BfmBVWgM25btA1+sRLDrWQch76b17v3tqbQvI="
    },
    {
      "ip":"172.17.0.5",
      "name":"kabohara",
      "publicKey":"GXQ/Gc2Ru3NLKiJ2mqC+ApG2sUWuG/jHJ6joAkuRe+s="
    }
  ]
}
```

#### Node 2
```
{
  "me":{
    "ip":"172.17.0.3",
    "name":"iori",
    "publicKey":"Ck9+QXOV8Irc4akisnaqyQjXxVWgBLn7oYVmpjzk+uo=",
    "privateKey":"+FICnDhwK7uETvzqqhNSsY/9SsXmsQcIWgcn7XWHik42rj4yfXKWbAjjvnbBeHuINSROqiNAaGhlYa5dfQ0gZA=="
  },
  "group":[
    {
      "ip":"172.17.0.2",
      "name":"mizuki",
      "publicKey":"jDQTiJ1dnTSdGH+yuOaPPZIepUj1Xt3hYOvLQTME3V0="
    },
    {
      "ip":"172.17.0.3",
      "name":"iori",
      "publicKey":"Ck9+QXOV8Irc4akisnaqyQjXxVWgBLn7oYVmpjzk+uo="
    },
    {
      "ip":"172.17.0.4",
      "name":"natori",
      "publicKey":"+82J26BfmBVWgM25btA1+sRLDrWQch76b17v3tqbQvI="
    },
    {
      "ip":"172.17.0.5",
      "name":"kabohara",
      "publicKey":"GXQ/Gc2Ru3NLKiJ2mqC+ApG2sUWuG/jHJ6joAkuRe+s="
    }
  ]
}
```

#### Node 3
```
{
  "me":{
    "ip":"172.17.0.4",
    "name":"natori",
    "publicKey":"+82J26BfmBVWgM25btA1+sRLDrWQch76b17v3tqbQvI=",
    "privateKey":"sMj6n2pDorBs1aPgQ1DxmrDWjmnTQ6SUSFrmO3Fy/FBdRFz8r3p4xtRnkhFdZjfIimgSPrLZejjYAtWTv9oL9Q=="
  },
  "group":[
    {
      "ip":"172.17.0.2",
      "name":"mizuki",
      "publicKey":"jDQTiJ1dnTSdGH+yuOaPPZIepUj1Xt3hYOvLQTME3V0="
    },
    {
      "ip":"172.17.0.3",
      "name":"iori",
      "publicKey":"Ck9+QXOV8Irc4akisnaqyQjXxVWgBLn7oYVmpjzk+uo="
    },
    {
      "ip":"172.17.0.4",
      "name":"natori",
      "publicKey":"+82J26BfmBVWgM25btA1+sRLDrWQch76b17v3tqbQvI="
    },
    {
      "ip":"172.17.0.5",
      "name":"kabohara",
      "publicKey":"GXQ/Gc2Ru3NLKiJ2mqC+ApG2sUWuG/jHJ6joAkuRe+s="
    }
  ]
}
```

#### Node 4
```
{
  "me":{
    "ip":"172.17.0.5",
    "name":"kabohara",
    "publicKey":"GXQ/Gc2Ru3NLKiJ2mqC+ApG2sUWuG/jHJ6joAkuRe+s=",
    "privateKey":"MHOhD2wbk/qZikko08nxvkbrRuWgUN02hi6oy6ASOEGz92DkaNXu3fOsw8plAsrdrFaq02iMKxIKPvRaVXRibQ=="
  },
  "group":[
    {
      "ip":"172.17.0.2",
      "name":"mizuki",
      "publicKey":"jDQTiJ1dnTSdGH+yuOaPPZIepUj1Xt3hYOvLQTME3V0="
    },
    {
      "ip":"172.17.0.3",
      "name":"iori",
      "publicKey":"Ck9+QXOV8Irc4akisnaqyQjXxVWgBLn7oYVmpjzk+uo="
    },
    {
      "ip":"172.17.0.4",
      "name":"natori",
      "publicKey":"+82J26BfmBVWgM25btA1+sRLDrWQch76b17v3tqbQvI="
    },
    {
      "ip":"172.17.0.5",
      "name":"kabohara",
      "publicKey":"GXQ/Gc2Ru3NLKiJ2mqC+ApG2sUWuG/jHJ6joAkuRe+s="
    }
  ]
}
```

And 
