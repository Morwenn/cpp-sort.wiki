**cpp-sort** uses function objects called *sorters* instead of regular function templates in order to implement sorting algorithms. The library provides two categories of sorters: generic sorters that will sort a collection with any given comparison function, and type-specific sorters which will be optimized to sort collections of a given type, and generally don't allow to use custom comparison functions due to the way they work. Generic sorters may also take an additional projection parameter, allowing the algorithm to "view" the data to sort through an on-the-fly transformation.

While these function objects offer little more than regular sorting functions by themselves, you can use them together with *[[sorter adapters|Sorter adapters]]* to craft more elaborate sorters effortlessly. Every sorter is available in its own file. However, you can also include all the available sorters at once with the following line:

```cpp
#include <cpp-sort/sorters.h>
```

If you want to read more about sorters and/or write your own one, then you should have a look at [[the dedicated page|Writing a sorter]] or at [[a specific example|Writing a bubble_sorter]].

## Generic sorters

The following sorters are available and will work with any type for which `std::less` works and should accept any well-formed comparison function:

### `block_sorter<>`

```cpp
#include <cpp-sort/sorters/block_sorter.h>
```

Implements a [block sort](https://en.wikipedia.org/wiki/Block_sort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | 1           | Yes         | Yes         | Random-access |

**Note:** `block_sorter` is a *buffered sorter* whose default specialization allocates a fixed buffer of 512 elements to achieve O(1) auxiliary memory. This memory complexity may change depending of the *buffer provider* passed to it.

```cpp
template<
    typename BufferProvider = utility::fixed_buffer<512>
>
struct block_sorter;
```

Whether this sorter works with types that are not default-constructible depends on the memory allocation strategy of the buffer provider. The default specialization does not work with such types.

### `default_sorter`

```cpp
#include <cpp-sort/sorters/default_sorter.h>
```

Sorter striving to use a sorting algorithm as optimized as possible. The current implementation defines it as follows:

```cpp
using default_sorter = self_sort_adapter<
    hybrid_adapter<
        small_array_adapter<
            low_comparisons_sorter,
            std::make_index_sequence<14u>
        >,
        merge_sorter,
        rebind_iterator_category<
            quick_sorter,
            std::bidirectional_iterator_tag
        >,
        pdq_sorter
    >
>;
```

### `grail_sorter<>`

```cpp
#include <cpp-sort/sorters/grail_sorter.h>
```

Implements a [Grail sort](https://github.com/Mrrl/GrailSort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| ?           | n log n     | n log n     | 1           | Yes         | Yes         | Random-access |

**Note:** `grail_sorter` is a *buffered sorter* whose default specialization achieves O(1) auxiliary memory by not actualy allocating any additional memomry. The memory complexity may change depending of the *buffer provider* passed to it.

```cpp
template<
    typename BufferProvider = utility::fixed_buffer<0>
>
struct grail_sorter;
```

Whether this sorter works with types that are not default-constructible depends on the memory allocation strategy of the buffer provider. The default specialization works with such types.

### `heap_sorter`

```cpp
#include <cpp-sort/sorters/heap_sorter.h>
```

Implements a [heapsort](https://en.wikipedia.org/wiki/Heapsort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n log n     | n log n     | n log n     | 1           | No          | Yes         | Random-access |

### `insertion_sorter`

```cpp
#include <cpp-sort/sorters/insertion_sorter.h>
```

Implements an [insertion sort](https://en.wikipedia.org/wiki/Insertion_sort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n²          | n²          | 1           | Yes         | Yes         | Forward       |

### `merge_insertion_sorter`

```cpp
#include <cpp-sort/sorters/merge_insertion_sorter.h>
```

Implements the Ford-Johnson merge-insertion sort. I am no researcher and I couldn't find the algorithm's complexity on the internet, so you will have nice interrogation marks instead. This algorithm isn't meant to actually be used and is mostly interesting from a computer science point of view: for really small collections, it has an optimal worst case for the number of comparisons performed; it has been proven that for some sizes, no algorithm can perform less comparisons. That said, the algorithm has a rather big memory overhead and performs many move operations; it is really too slow for any real world use.

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| ?           | ?           | ?           | ?           | No          | Yes         | Random-access |

### `merge_sorter`

```cpp
#include <cpp-sort/sorters/merge_sorter.h>
```

Implements a [merge sort](https://en.wikipedia.org/wiki/Merge_sort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n log n     | n log n     | n log n     | n           | Yes         | Yes         | Bidirectional |
| n log n     | n log n     | n²          | n           | Yes         | Yes         | Forward       |

**Note:** the worst-case complexity of n² for forward iterators may only be reached when no additional memory can be allocated. That means that the sort won't ever have the worst-case memory *and* the worst-case complexity at the same time.

### `pdq_sorter`

```cpp
#include <cpp-sort/sorters/pdq_sorter.h>
```

Implements a [pattern-defeating quicksort](https://github.com/orlp/pdqsort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | log n       | No          | Yes         | Random-access |


### `poplar_sorter`

```cpp
#include <cpp-sort/sorters/poplar_sorter.h>
```

Implements a *poplar sort*, which is a heapsort derivate described by Coenraad Bron and Wim H. Hesselink in *Smoothsort revisited*. It builds a forest of perfect max heaps whose roots are stored on the right, then unheaps the elements to sort the collection.

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n long n    | n log n     | n log n     | log n       | No          | Yes         | Random-access |

**Note:** this sorter is a bit faster or a bit slower than `smooth_sorter` depending on the patterns in the data to sort. I don't think it has any real advantage over `heap_sorter` in production code.

### `quick_sorter`

```cpp
#include <cpp-sort/sorters/quick_sorter.h>
```

Implements a simple median-of-9 [quicksort](https://en.wikipedia.org/wiki/Quicksort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n²          | log n       | No          | Yes         | Forward       |

### `selection_sorter`

```cpp
#include <cpp-sort/sorters/selection_sorter.h>
```

Implements a [selection sort](https://en.wikipedia.org/wiki/Selection_sort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n²          | n²          | n²          | 1           | No          | Yes         | Forward       |

### `smooth_sorter`

```cpp
#include <cpp-sort/sorters/smooth_sorter.h>
```

Implements a [smoothsort](https://en.wikipedia.org/wiki/Smoothsort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | 1           | No          | Yes         | Random-Access |

**Note:** while the complexity guarantees of this algorithm are optimal, this smoothsort isn't actually *performant* in practice. Except for some specific patterns (where `tim_sorter`, `pdq_sorter` or `verge_sorter` are far better anyway), it is always almost twice as slow as `heap_sorter`. Huge collections and/or huge objects may make a difference, but I have yet to see a case where this is the ideal sorting algorithm.

### `std_sorter`

```cpp
#include <cpp-sort/sorters/std_sorter.h>
```

Uses the standard library [`std::sort`](http://en.cppreference.com/w/cpp/algorithm/sort) to sort a collection. While the complexity guarantees are only partial in the standard, here is what's expected:

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | 1           | No          | No          | Random-access |

### `std_stable_sorter`

```cpp
#include <cpp-sort/sorters/std_stable_sorter.h>
```

Uses the standard library [`std::stable_sort`](http://en.cppreference.com/w/cpp/algorithm/stable_sort) to sort a collection. Its complexity depends on whether it can allocate additional memory or not. While the complexity guarantees are only partial in the standard, here is what's expected:

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n log n     | n log n     | n log n     | n           | Yes         | No          | Random-access |
| n log² n    | n log² n    | n log² n    | 1           | Yes         | No          | Random-access |

### `tim_sorter`

```cpp
#include <cpp-sort/sorters/tim_sorter.h>
```

Implements a [timsort](https://en.wikipedia.org/wiki/Timsort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | n           | Yes         | Yes         | Random-access |

**Note:** while the sort is stable and the complexity guarantees are good enough, this sorter is rather slow compared to the some other ones when the data distribution is random.

### `verge_sorter`

```cpp
#include <cpp-sort/sorters/verge_sorter.h>
```

Implements a [vergesort](https://github.com/Morwenn/vergesort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| n           | n log n     | n log n     | n           | No          | Yes         | Random-access |
| n           | n log n     | n²          | n           | No          | Yes         | Bidirectional |

**Note:** while the worst-case complexity is n², I don't even know how to reach such a case: the fallback quicksort tends to have its worst-case complexity for patterns that the vergesort layer typically defeats. Therefore, it *may* be impossible for this sort to have a quadratic behavior. If you ever find a way to trigger a quadratic behavior or to prove that it doesn't have one, don't hesitate to report it.

## Type-specific sorters

The following sorters are available but will only work for some specific types:

### `spread_sorter`

```cpp
#include <cpp-sort/sorters/spread_sorter.h>
```

`spread_sorter` implements a [spreadsort](https://en.wikipedia.org/wiki/Spreadsort).

| Best        | Average     | Worst       | Memory      | Stable      | Projections | Iterators     |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------- |
| ?           | n*(k/d)     | n*(k/s+d)   | n*(k/d)     | No          | No          | Random-access |

It comes into three main flavours (available individually if needed):

* `integer_spread_sorter` works with any type satisfying the trait `std::is_integral`.
* `float_spread_sorter` works with any type satisfying the trait `std::numeric_limits::is_iec559` whose size is the same as `std::uint32_t` or `std::uin64_t`.
* `string_spread_sorter` works with `std::string` and `std::wstring` (if `wchar_t` is 2 bytes). This sorter also supports reverse sorting with `std::greater<>`.

These three sorters are aggregated into one main sorter the following way:

```cpp
using spread_sorter = hybrid_adapter<
    integer_spread_sorter,
    float_spread_sorter,
    string_spread_sorter
>;
```
