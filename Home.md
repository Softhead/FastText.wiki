Welcome to the FastText wiki

This project looks at the performance of Microsoft's HashSet<> class with the goal to improve upon it for a given use case:  looking up English words in a dictionary.

Several methods are investigated, including:
- HashSet<> baseline.
- List<> unsorted.
- List<> sorted.
- List<> converted to an Array<>.
- List<> converted to an Array<> and sorted.
- List<> converted to an Array<> and sorted, with binary search.
- List<> converted to an Array<> and using Exists().
- A simple 32 bit trie, allocating 26 wide bucket for each node.
- An optimized 32 bit trie, allocating 2 different bucket widths for each node.
- An optimized 64 bit trie, allocating nodes based upon frequency of letter usage in English words.
- An optimized 128 bit trie.

Words are loaded from the source file into the class;  this was not benchmarked.  The benchmark consists of determining if each of the words is contained within the class.

Dictionary of 370,105 actual English words:

|                      Method |     n_ |         Mean |     Error |    StdDev | Allocated | Improvement
|---------------------------- |------- |-------------:|----------:|----------:|----------:|-------------
|          LookupHashSetLatin | 370105 |     28.36 ms |  0.179 ms |  0.150 ms |      28 B | baseline
|       LookupListLatinSorted | 370105 | 47,717.57 ms | 85.157 ms | 75.490 ms |     888 B | ~1,682 times worse
|       LookupListLatinSearch | 370105 |     80.19 ms |  0.402 ms |  0.356 ms |     127 B | ~2.8x
|           LookupTrieLatin32 | 370105 |     44.04 ms |  0.176 ms |  0.156 ms |      74 B | ~1.6x
|  LookupTrieLatin32Optimized | 370105 |     18.05 ms |  0.037 ms |  0.033 ms |      28 B | **~36% better**
| LookupTrieLatin128Optimized | 370105 |     59.54 ms |  0.216 ms |  0.191 ms |      99 B | ~2.1x

Limitations are that only ASCII characters are used.  This allowed taking advantage of the distribution of letters within each node, which allowed the creation of an optimized trie.

Many of the List<> based methods were 2 orders of magnitude slower than HashSet<> and were excluded from the benchmark above.  The 64 bit optimized method could not handle much more than 1,000 words before overflowing and therefore it was also excluded.

Dictionary of 10,000 randomly generated English words:

|                      Method |    n_ |               Mean |           Error |          StdDev |     Gen0 | Allocated | Improvement
|---------------------------- |------ |-------------------:|----------------:|----------------:|---------:|----------:|-------------
|          LookupHashSetLatin | 10000 |    382,906.8778 ns |   2,121.1773 ns |   1,880.3685 ns |        - |         - |
|             LookupListLatin | 10000 | 70,192,141.9643 ns | 458,154.6772 ns | 406,142.1878 ns | 125.0000 |  400111 B |
|       LookupListLatinSorted | 10000 |  9,477,638.9509 ns |  16,866.7909 ns |  14,951.9708 ns |        - |      14 B |
|        LookupListLatinArray | 10000 | 16,761,537.7083 ns |  49,861.6820 ns |  46,640.6482 ns |        - |      28 B |
|  LookupListLatinArraySearch | 10000 |  1,665,983.9543 ns |   4,431.7216 ns |   3,700.6882 ns |        - |       2 B |
|       LookupListLatinSearch | 10000 |  1,682,981.6857 ns |   1,945.0574 ns |   1,624.2110 ns |        - |       2 B |
|       LookupListLatinExists | 10000 | 22,548,744.1964 ns |  51,391.4583 ns |  45,557.1892 ns | 250.0000 |  880028 B |
|           LookupTrieLatin32 | 10000 |    646,308.4766 ns |   4,986.7844 ns |   4,664.6413 ns |        - |       1 B |
|  LookupTrieLatin32Optimized | 10000 |    241,814.4889 ns |   2,300.8491 ns |   2,152.2157 ns |        - |         - | ~37% faster
|  LookupTrieLatin64Optimized | 10000 |          0.6068 ns |       0.0045 ns |       0.0042 ns |        - |         - |
| LookupTrieLatin128Optimized | 10000 |    996,772.0285 ns |   2,596.1435 ns |   2,301.4136 ns |        - |       2 B |

Dictionary of 1,000 randomly generated English words:

|                      Method |   n_ |      Mean |     Error |    StdDev |    Median |    Gen0 | Allocated | Improvement
|---------------------------- |----- |----------:|----------:|----------:|----------:|--------:|----------:|-------------
|          LookupHashSetLatin | 1000 |  29.32 us |  0.585 us |  0.626 us |  29.44 us |       - |         - |
|             LookupListLatin | 1000 | 759.15 us | 14.961 us | 13.995 us | 767.91 us | 12.6953 |   40001 B |
|       LookupListLatinSorted | 1000 | 134.96 us |  2.254 us |  2.506 us | 134.95 us |       - |         - |
|        LookupListLatinArray | 1000 | 189.65 us |  3.666 us |  5.599 us | 190.24 us |       - |         - |
|  LookupListLatinArraySearch | 1000 | 112.60 us |  2.241 us |  2.490 us | 113.47 us |       - |         - |
|       LookupListLatinSearch | 1000 | 110.52 us |  1.606 us |  1.502 us | 111.11 us |       - |         - |
|       LookupListLatinExists | 1000 | 254.89 us |  2.543 us |  2.379 us | 256.06 us | 27.8320 |   88000 B |
|           LookupTrieLatin32 | 1000 |  61.95 us |  1.237 us |  1.889 us |  63.02 us |       - |         - |
|  LookupTrieLatin32Optimized | 1000 |  20.85 us |  0.242 us |  0.226 us |  20.91 us |       - |         - | ~29% faster
|  LookupTrieLatin64Optimized | 1000 |  61.98 us |  1.227 us |  1.638 us |  62.89 us |       - |         - |
| LookupTrieLatin128Optimized | 1000 |  97.32 us |  1.570 us |  1.469 us |  98.10 us |       - |         - |

Future investigation to include Asian words, which are stored as UTF8.  Likely, new optimizations will need to be found to outperform HashSet<> in this case.  Other ideas:  grouping commonly found characters together in a node, which may be somewhat like compression.

All benchmarks on 64 bit Windows 11 with Intel i5-10210U.

