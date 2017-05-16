## Environment
Iroha uses docker, so you have to only ```docker  pull``` 
  
## Language
- **C++14**  
almost code is written in C++14, uses STL, template..., not use boost. 
- **json**  
config data is written in json
- **flatbuffers scheme**  
iroha's datamodel and connection data format is written in flatbuffer scheme  
Could you read it? [flatbuffers_guide_writing_schema](http://google.github.io/flatbuffers/flatbuffers_guide_writing_schema.html)  
  
   
### Dependencies 
Iroha uses this libraries.
- **flatbuffers**  
data format library  [MizukiSonoko/flatbuffers](https://github.com/MizukiSonoko/flatbuffers)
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

## Deploy

When we deploy, use **docker**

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
