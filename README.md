# Dictionary

[![C++ build](https://github.com/Vasar007/Dictionary/actions/workflows/cpp.yml/badge.svg?branch=master)](https://github.com/Vasar007/Dictionary/actions/workflows/cpp.yml)

Repository with simple dictionary implementation and tests.

Build with CMake 3.16 or later and a 64-bit C++17 compiler. To update an existing checkout, run `git submodule sync` and then `git submodule update --init`.

Concurrent dictionary sources:

- [concurrent_dictionary.hpp](https://github.com/Vasar007/Dictionary/blob/master/Source/concurrent_dictionary.hpp);
- [concurrent_dictionary.inl](https://github.com/Vasar007/Dictionary/blob/master/Source/concurrent_dictionary.inl).

Usage example:

- [main.cpp](https://github.com/Vasar007/Dictionary/blob/master/Source/main.cpp).

Tests:

- [concurrent_dictionary_tests.cpp](https://github.com/Vasar007/Dictionary/blob/master/Tests/concurrent_dictionary_tests.cpp).
