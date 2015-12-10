# DBS
## Programing language.
For me there is only one language that could address the challenges of CPU, memory IO and networking utilization with providing close integration with needed system API - cxx.

You can argue that c is better choice over c++, and I kind of agree - i do find some of the c++11 extensions to be critical c++ improvements, that made me choose c++.

## Extensibility
Is not going to provide meta extendable language that could be used for adding build system tools, object etc constructive elements that will require constant parse and interpretation. Instead every new component will be implemented as integrated part of the c++ project where it will be compiled and optimized for best performance from one of the most efficient compilers clang. C++ is a powerful language that should be enough to cover any need.

## Client/Server
Unlike most of the build systems - (with exception of scons interactive) dbs is a client server project. Of course the server could live in the same machine as the client and have direct access to the source files, but it also could be remote where the changed files are send from the client for build in distributed system.

The main point on the server part is persistency. DBS is able to observe the development as it goes doing most of the change detection, dependency tracking and other preparation task even before they are requested. It will also execute secondary to the main target tasks uploading to the cache, consistency tests for the tools, as clang-tidy, clang-formating, iwyu checks, statistic and analytics work, and call phone.

## Data model
DBS have two document object models. One mutable and one immutable. The mutable data model 