`cppsort::sort` has several overloads. Some take a [[sorter|Sorters]] to sort the given iterable while others call the library's default sorter instead. It is designed so that it is possible to pass either a collection to sort or a pair of iterators, and to specify a comparison function and/or a projection function.

### Overloads calling `default_sorter`

```cpp
template<typename Iterable>
auto sort(Iterable& iterable)
    -> void;

template<typename Iterable, typename Compare>
auto sort(Iterable& iterable, Compare compare)
    -> void;

template<typename Iterable, typename Projection>
auto sort(Iterable& iterable, Projection projection)
    -> void;

template<typename Iterable, typename Compare, typename Projection>
auto sort(Iterable& iterable, Compare compare, Projection projection)
    -> void;

template<typename Iterator>
auto sort(Iterator first, Iterator last)
    -> void;

template<typename Iterator, typename Compare>
auto sort(Iterator first, Iterator last, Compare compare)
    -> void;

template<typename Iterator, typename Projection>
auto sort(Iterator first, Iterator last, Projection projection)
    -> void;

template<typename Iterator, typename Compare, typename Projection>
auto sort(Iterator first, Iterator last, Compare compare, Projection projection)
    -> void;
```

These overloads take an `Iterable` or a pair of `Iterator` and sort the corresponding collection in-place in ascending order using `cppsort::default_sorter` to perform the sort. If provided, the comparison function `compare` and the projection function `projection` are used instead of the default [`std::less<>`](http://en.cppreference.com/w/cpp/utility/functional/less_void) and [`utility::identity`](https://github.com/Morwenn/cpp-sort/wiki/Miscellaneous-utilities#miscellaneous-function-objects).

### Overload calling a user-provided sorter

```cpp 
template<typename Iterable, typename Sorter>
auto sort(Iterable& iterable, const Sorter& sorter)
    -> decltype(auto);

template<typename Iterable, typename Sorter, typename Compare>
auto sort(Iterable& iterable, const Sorter& sorter, Compare compare)
    -> decltype(auto);

template<typename Iterable, typename Sorter, typename Projection>
auto sort(Iterable& iterable, const Sorter& sorter, Projection projection)
    -> decltype(auto);

template<typename Iterable, typename Sorter,
         typename Compare, typename Projection>
auto sort(Iterable& iterable, const Sorter& sorter,
          Compare compare, Projection projection)
    -> decltype(auto);

template<typename Iterator, typename Sorter>
auto sort(Iterator first, Iterator last, const Sorter& sorter)
    -> decltype(auto);

template<typename Iterator, typename Sorter, typename Compare>
auto sort(Iterator first, Iterator last, const Sorter& sorter, Compare compare)
    -> decltype(auto);

template<typename Iterator, typename Sorter, typename Projection>
auto sort(Iterator first, Iterator last, const Sorter& sorter, Projection projection)
    -> decltype(auto);

template<typename Iterator, typename Sorter,
         typename Compare, typename Projection>
auto sort(Iterator first, Iterator last, const Sorter& sorter,
          Compare compare, Projection projection)
    -> decltype(auto);
```

These overloads take an `Iterable` or a pair of `Iterator` and sort the corresponding collection in-place in ascending order using the given sorter. If provided, the comparison function `compare` and the projection function `projection` are used instead of the default [`std::less<>`](http://en.cppreference.com/w/cpp/utility/functional/less_void) and [`utility::identity`](https://github.com/Morwenn/cpp-sort/wiki/Miscellaneous-utilities#miscellaneous-function-objects). The returned value corresponds to the value returned by the sorter when given the other parameters.

Note that there is some heavy SFINAE wizardry happening to ensure that none of the `sort` overloads are ambiguous. This magic has been stripped from the documentation for clarity but may contribute to unreadable error messages. However, there is still some ambiguity left: the overload resolution might fail if `sort` is given an object that satisfies both the `Compare` and `Projection` concepts.
