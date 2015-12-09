# Welcome to the dbs wiki!

I am going to put some random thoughts here that I will systemize with the project going forward.

## General

1. Why development build systems - as software developer with more than 2 decades of experience it always stuns me how easy it is for build engineers to put the developers needs on a second plan and focus on the release and other needs. Build systems even today 2015 that do not have IDE integration, reliable incremental builds, fast and efficient dependency checking are not only common but dominant in the industry. With this project even from the name I would like development to be clear priority.

## Build system language

DBS language is going to be extremely simple focused on what you want to achieve. For example:

    cpp_library Foo {
        cpp_code {
            file1.cpp
        }
        cpp_header {
            file1.h
        }
    }

    gtest Foo {
        cpp_code {
            main-gtest.cpp
            file1-gtest.cpp
        }
        cpp_library {
            Foo
        }
    }

    cpp_program Foo {
        cpp_code {
            main.cpp
        }
        cpp_library {
            Foo
        }
    }

1. How a goal is achieved is implementation detail for the build system. Dbs has very ambitious goals. It is illusion that they could be met right from the first try. Having the ability to change algorithms without affecting existing installations is going to be a big factor.

2. When focused on what is the final goal without creating intermittent meta dependencies to achieve the same goal could be used more than one algorithms. Different algorithms might demonstrate different performance in different environment. This will allow dbs to have more than one algorithm to achieve the same goal and pick the most performant one.

3. Meta language over script language - for many years I was straggling with build system scripting languages that are limited with bad development ecosystem. Everything you might need to add that is not in the mainstream of the build system is ridiculously hard. This was making me believe if there is some day a build system that uses a real scripting language it is going to be a real hit. Then I saw scons. I was unable to believe what unmaintainable, overcomplicated, dysfunctional result you could generate from scripting build system (note I do not talk about scons itself, but about one instance, based on scons). You might say it is not the knife fault that is used to kill a person instead of cutting bread. Partially true, but I think the instruments could add a level of safety to limit the possibilities of misuse.     

## Features

### Supported programing languages

Dbs supports all the humanly known and unknown languages - considering the expectations it creates to the compilers, code generators, test executors and any other tools that might be involved in the development process. I will start with cpp because it seems as the most challenging for a build system programing language. 

### Distribution

Nowadays almost anything that does not assume a need that exceeds one machine is outdated before it is born. Dbs provides distributed service where though the developers will benefit from the infrastructure equally as any other build engineering need.

### IDE integration

Dbs provides what is necessary to translate its targets in IDE projects where developers is able to enjoy code completion and other nowadays goodies provided from the IDEs - without necessarily targeting completely functional projects.

### Componentization

Dbs is designed to support multi-component projects that will be easy to develop together or separate. Dbs supports tracking dependencies between different components. It supports top-to-bottom and bottom-to-top dependency track to assure the best performance.




 