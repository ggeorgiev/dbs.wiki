# C++ File layout
Dbs is designed to support any kind of file layout. It is important to know though that it actually has features that could impact your layout.

## Public headers
A lot of c++ projects are structured to create an independent location for the public headers from the private. This very often is based on having include or public directory where the directory structure is repeated. This makes it clear which headers are public and provides a safety private headers to not be included by mistake. It also though reduces the development efficiency forcing developers to navigate in multiple places when working on a single semantic.

Dbs eliminates this need with requiring the header files to be listed and marked as public or private in the project metadata. This allows the dependency checker to detect if private headers are included from public headers or other libraries.

With this control in place a layout:

    src -> foo -> include -> foo -> bar.h
               -> bar.cpp
               -> baz.h
               -> baz.cpp

Could be structured:

    src -> foo -> bar.h
               -> bar.cpp
               -> baz.h
               -> baz.cpp

Keeping the header and cxx files in the same directory, which is a big performance boost.







  