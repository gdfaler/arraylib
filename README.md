# arraylib

[![CI](https://github.com/gdfaler/arraylib/actions/workflows/ci.yml/badge.svg)](https://github.com/gdfaler/arraylib/actions/workflows/ci.yml)

Динамическая библиотека на **C++17** для работы с массивами `int`. Девять функций вычисляют сумму, произведение, минимум, максимум, среднее, медиану и количество элементов каждого знака.

[Заголовочный файл](include/arraylib.h) · [Реализация](src/arraylib.cpp) · [Пример с результатами забега](examples/variant_04.cpp)

## Пример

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

При чётном числе элементов медиана равна среднему двух центральных значений. Библиотека сортирует копию массива, поэтому исходный порядок сохраняется.

## Сборка и тесты

Нужны **CMake 3.16+** и компилятор с поддержкой C++17. Внешних библиотек нет. Выполните команды из корня проекта.

```sh
cmake -S . -B build
cmake --build build --config Release --parallel
cd build
ctest -C Release --output-on-failure
```

CTest запустит [модульные](tests/test_unit.cpp) и [интеграционные](tests/test_integration.cpp) тесты. В [GitHub Actions](.github/workflows/ci.yml) обе проверки выполняются на Ubuntu.

Из каталога `build` запустите один из примеров.

| Программа | Linux / macOS, Make или Ninja | Windows, Visual Studio |
|---|---|---|
| [Базовые операции](main.cpp) | `./app` | `.\Release\app.exe` |
| [Вариант 4](examples/variant_04.cpp) | `./variant_04` | `.\Release\variant_04.exe` |

Во втором примере заданы результаты десяти спортсменов. Лучшее время — 231 с, худшее — 275 с, среднее — 252,40 с, медиана — 250,50 с. Пять спортсменов уложились в 250 секунд.

## Справочник функций

Все функции принимают `const int* arr` и число элементов `std::size_t n`.

| Функция | Результат | Тип |
|---|---|---|
| `arr_sum`, `arr_product` | Сумма и произведение | `int` |
| `arr_min`, `arr_max` | Наименьший и наибольший элементы | `int` |
| `arr_count_positive`, `arr_count_negative`, `arr_count_zero` | Количество положительных, отрицательных и нулевых элементов | `int` |
| `arr_average` | Среднее арифметическое | `double` |
| `arr_median` | Медиана | `double` |

Передавайте указатель на массив как минимум из `n` элементов. Для минимума, максимума, среднего и медианы требуется `n > 0`. Библиотека не проверяет границы массива и переполнение `int`. Для суммы и произведения в диапазон `int` должны помещаться и промежуточные результаты.
