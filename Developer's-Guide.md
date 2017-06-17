## Architecture

The architecture for v1.0 is as follows. v0.95 is the same, only there is no chaincode in v0.95.

![architecture](https://github.com/hyperledger/iroha/raw/develop/docs/architecture.png)

## Transaction flow

The transaction flow for the v1.0 architecture is shown below. For v0.95, this is mostly the same, however only chaincode is not used.

![transaction flow](https://github.com/hyperledger/iroha/raw/develop/docs/tx_flow.png)

## Environment
Iroha uses docker and docker hub, so you have to only ```docker  pull```   
[DockerHub](https://hub.docker.com/r/hyperledger/iroha-docker)
   
### Language
What should I know language?     
- **C++14**  
almost all code is written in C++14, using STL and templates. We try not to use boost. 
- **json**  
config data is written in json
- **protocol buffers schema**  
iroha's datamodel and connection data format is written in the [protocol buffer format](https://github.com/hyperledger/iroha/tree/develop/schema).
  
   
### Dependencies 
Iroha uses this libraries.
- **protocol buffers**  
data format library  [google/protobuf](https://github.com/google/protobuf)
- **grpc**  
connection library [grpc/grpc](https://github.com/grpc/grpc)  
- **ametsuchi**   
database library(forked by maintainer) [hyperledger/iroha-ametsuchi](https://github.com/hyperledger/iroha-ametsuchi)  
- **ed2519**  
public encryption library(forked by maintainer) [MizukiSonoko/ed25519](https://github.com/MizukiSonoko/ed25519)   
- **KeccakCodePackage**  
sha3 hash library [gvanas/KeccakCodePackage](https://github.com/gvanas/KeccakCodePackage)
- **spdlog**  
logger library [gabime/spdlog](https://github.com/gabime/spdlog)
- **json**  
json library [nlohmann/json](https://github.com/nlohmann/json)
- **thread_pool**  
thread pool library(forked by maintainer) [Warchant/thread-pool-cpp](https://github.com/Warchant/thread-pool-cpp)
- **GoogleTest**  
unit test library [google/googletes](https://github.com/google/googletest)
  
## Build project

```bash
$ git clone https://github.com/hyperledger/iroha
$ cd iroha
$ mkdir build && cd build && cmake .. && make
```
  
## Test  
We use google test. so to test is very simple.

```
$ ctest
```

and test code is like  
```
#include <gtest/gtest.h>
TEST(FunctionName, behaviorName) {
  ASSERT_STREQ(retNameF(), "mizuki");
}
```

## Prepare  
set config file in $IROHA_HOME/config
- config.json
basically iroha's config.

## Run
A execution file will be in iroha/build/bin. so  
```
./bin/iroha-home
```
**You should set config.json and sumeragi.json before.**

### If It happens ```/tmp/ametsuchi/data.mdb already exists.```
Remove ```/tmp/ametsuchi/data.mdb```
  
  
### v0.75
```
$ curl -O https://github.com/hyperledger/iroha/releases/tag/v0.75
$ cd iroha-0.75/docker
$ ./build.sh
```

## Codestyle

We prefer [google codestyle](https://google.github.io/styleguide/cppguide.html). 
We strictly recommend to use it. Also see the [isocpp guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines).
To save your time, we prepared [.clang-format](https://rogeriodossantos.github.io/MainPage/Clang_-_Automate_Cpp_Google_Style_format_using_Clang-Format/) for tool [clang-format](http://clang.llvm.org/docs/ClangFormat.html) 
and [CPPLINT.cfg](https://github.com/google/styleguide/tree/gh-pages/cpplint) for tool [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint), 
which can be easily integrated into your favourite IDE. 
For consistent line endings, source file encodings and similar issues, we use [editorconfig](http://editorconfig.org/).

These tools help us to not make stupid mistakes and keep our code clean and readable.

## flatbuffer creator example.
```
  flatbuffers::FlatBufferBuilder xbb;

  const auto assetBuf = flatbuffer_service::asset::CreateCurrency(
      "IROHA", "Domain", "Ledger", "Desc", "31415", 4
  );

  const auto add = ::iroha::CreateAddDirect(xbb, "AccPubKey", &assetBuf);

  std::vector<flatbuffers::Offset<iroha::Signature>> signatures;
  std::vector<uint8_t> blob = {}; // data 
  signatures.push_back(
      iroha::CreateSignatureDirect(xbb, "SIG'S PUBKEY", &blob, 9999)
  );

  std::vector<uint8_t> hash = {}; // hash data
  std::vector<uint8_t> data = {}; // extended data 

  const auto stamp = 9999999;
  const auto attachment = iroha::CreateAttachmentDirect(xbb, "MIME", &data);
  const auto txoffset = iroha::CreateTransactionDirect(
      xbb, "TX'S CREATOR", iroha::Command::Add,
      add.Union(), &signatures, &hash, stamp, attachment);
  xbb.Finish(txoffset);

  auto txflatbuf = xbb.ReleaseBufferPointer();
  auto txptr = flatbuffers::GetRoot<Transaction>(txflatbuf.get());
  
```

## Versioning policy

Releases are numbered according to [semantic versioning](http://semver.org/).

## Branch policy

We use [GitHub flow](https://guides.github.com/introduction/flow/) with [squash-and-merge pull requests](https://help.github.com/articles/about-pull-request-merges/#squash-and-merge-your-pull-request-commits).

## Which of the branches is your best / 各ブランチの詳細
- **release** : 安定板
- master : 基本
- develop : 次期バージョン用ブランチ
- feature/** : 機能追加用ブランチ
- hotfix/**  : 修正用ブランチ
