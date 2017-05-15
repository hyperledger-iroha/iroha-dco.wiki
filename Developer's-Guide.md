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
