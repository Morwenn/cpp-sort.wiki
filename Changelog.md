As of today, **cpp-sort** is not versioned, it might someday become versioned if people actually start using it and feel that versions make it easier. This "changelog" isn't about the difference between the different versions, but between the main branches of the library.

# C++14 branch

This is the main `master` branch. The other branches will be documented as addition/removal of features and changes of behaviour compared to this branch.

**Branch name:** `master`

**Compatible compilers:** g++5, clang++3.8

# C++17 branch

This branch is based on the C++14 branch. There are fewer utility headers (replaced by C++17 features), and the library code has been updated to use more C++17 features for greater good.

**New features:**
* `string_spread_sort` now accepts [`std::string_view`](http://en.cppreference.com/w/cpp/string/basic_string_view) and sometimes `std::wstring_view`
* New [`function_constant`](https://github.com/Morwenn/cpp-sort/wiki/Miscellaneous-utilities#miscellaneous-function-objects) utility to micro-optimize functions pointers and class member pointers
* The function pointer conversion operators of `sorter_facade` are now `constexpr` when possible

**Performance improvements:**
* `merge_insertion_sorter` can be somewhat more performant when libstdc++'s [`bitmap_allocator`](https://gcc.gnu.org/onlinedocs/libstdc++/manual/bitmap_allocator.html) is available

**Removed features:**
* `<cpp-sort/utility/any_all.h>` is gone: [fold expressions](http://en.cppreference.com/w/cpp/language/fold) can be used instead
* `<cpp-sort/utility/logical_traits.h>` is gone: the equivalent [standard logical type traits](http://en.cppreference.com/w/cpp/types) can be used instead
* `<cpp-sort/utility/static_const.h>` is gone: [`inline` variables](http://en.cppreference.com/w/cpp/language/inline) can be used instead
* `utility::void_t` is gone: [`std::void_t`](http://en.cppreference.com/w/cpp/types/void_t) can be used instead

**Branch name:** `c++17`

**Compatible compilers:** g++7, clang++5.0 (SVN)
