# arraylib

[![CI](https://github.com/gdfaler/arraylib/actions/workflows/ci.yml/badge.svg)](https://github.com/gdfaler/arraylib/actions/workflows/ci.yml)

A **C++17** shared library for arrays of `int`. Nine functions compute the sum, product, minimum, maximum, mean and median, and count positive, negative and zero values.

[Public header](include/arraylib.h) · [Implementation](src/arraylib.cpp) · [Race times example](examples/variant_04.cpp)

## Example

```cpp
#include "arraylib.h"
#include <iostream>
#include <iterator>

int main() {
    const int times[] = {248, 261, 239, 252};
    const auto n = std::size(times);

    std::cout << arr_min(times, n) << '\n';     // 239
    std::cout << arr_median(times, n) << '\n';  // 250
}
```

For an even number of elements, the median is the mean of the two middle values. The library sorts a copy of the array, preserving the original order.

## Build and test

You need **CMake 3.16+** and a C++17 compiler. The library has no third-party dependencies. Run these commands from the repository root.

```sh
cmake -S . -B build
cmake --build build --config Release --parallel
cd build
ctest -C Release --output-on-failure
```

CTest runs the [unit tests](tests/test_unit.cpp) and [integration tests](tests/test_integration.cpp). [GitHub Actions](.github/workflows/ci.yml) runs both on Ubuntu.

Run either example from the `build` directory.

| Program | Linux / macOS with Make or Ninja | Windows with Visual Studio |
|---|---|---|
| [Basic operations](main.cpp) | `./app` | `.\Release\app.exe` |
| [Race times](examples/variant_04.cpp) | `./variant_04` | `.\Release\variant_04.exe` |

The second example uses ten runners' finish times. The fastest time is 231 seconds and the slowest is 275 seconds. The mean is 252.40 seconds and the median is 250.50 seconds. Five runners finished in under 250 seconds.

## API reference

Every function takes a pointer (`const int* arr`) and an element count (`std::size_t n`).

| Function | Result | Return type |
|---|---|---|
| `arr_sum`, `arr_product` | Sum and product | `int` |
| `arr_min`, `arr_max` | Smallest and largest values | `int` |
| `arr_count_positive`, `arr_count_negative`, `arr_count_zero` | Counts of positive, negative and zero values | `int` |
| `arr_average` | Arithmetic mean | `double` |
| `arr_median` | Median | `double` |

Pass a pointer to an array of at least `n` elements. The minimum, maximum, mean and median functions require `n > 0`. The library does not check array bounds or detect integer overflow. When computing a sum or product, make sure every intermediate result fits in an `int`.
