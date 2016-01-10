# DBS
## Programing language.
For me there is only one language that could address the challenges of CPU, memory IO and networking utilization with providing close integration with needed system API - cxx.

You can argue that c is better choice over c++, and I kind of agree - i do find some of the c++11 extensions to be critical c++ improvements, that made me choose c++.

## Dependencies
A build system should be as simple as possible project with a little to zero dependencies where everything should be written from scratch. ... Who said so?!? Why it seems that people really believe that there is some value in this. No. Build system is an extremely complex project that you should find any help you can get. Of course, having the pendulum in any of the ends is bad - but in dbs we are not afraid to use other open source projects.

## Extensibility
Is not going to provide meta extendable language that could be used for adding build system tools, object etc constructive elements that will require constant parse and interpretation. Instead every new component will be implemented as integrated part of the c++ project where it will be compiled and optimized for best performance from one of the most efficient compilers clang. C++ is a powerful language that should be enough to cover any need.

## Client/Server/Servers
Dbs is designed as 3 main elements. 
The client is responsible to communicate with the user - it is cli, but at some point dbs might have more. The client communicates with the server commands for execution and obtains and structure feedback for the user.

The server loads and maintenance the build objectives. Note that dbs is designed to handle any change in the build objective metadata as part of the incremental builds not only change in the code. Changes in the objective will invalidate task, clear artifacts and every other necessary work for repeatable incremental result. The DBS server observes the development as it goes doing most of the change detection, dependency tracking and other preparation tasks even before they are requested. It will also execute secondary to the main target tasks maintaining the local and the remote cache, consistency tests for the tools, as clang-tidy, clang-formating, iwyu checks, statistic and analytics work, and phonehome.

The servers are optional element that will allow for distributed or simply remote builds.

## Data model
DBS have two document object models. One mutable and one immutable. The mutable data model represents the objectives. As the objectives files are changed the mutable model will be dynamically synched updated to the new state invalidating existing objectives. The immutable part of the models is the one used for defining tasks.

## Thread model - pool, tasks

The dbs thread pool is designed to execute tasks with dynamic priorities. It expects that none of the tasks has locking (which is possible based on immutable data model that is used for them). Every task that is time consuming needs to call the thread pool periodically at convenient check points. At checkpoints the thread might execute task with higher priority from the current task.

When task creates subtasks it makes sure that every subtask has higher priority and join one or more task is active until all task with higher priority are resolved. This way the thread pool will never have dead locks from starvation even if the number of threads is fixed.


