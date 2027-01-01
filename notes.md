# C++ Notes — My Learning Journey

> **Started:** 28 December 2026  
> **Format:** Obsidian / GitHub Markdown with clean topic headers and syntax-highlighted C++ code blocks.

---

## DAY 1 — 28 December 2026: Input, Output, and Program Structure

### 1. Headers and the `iostream` Library

`#include <iostream>` adds declarations from the C++ standard library to a program. The `iostream` header provides standard input and output objects, including `std::cout`.

- `main()` is the function where program execution begins.
- `int` before `main()` specifies that the function returns an integer status code.
- `return 0;` indicates successful program completion.
- `std::` specifies the C++ standard namespace.
- Every C++ statement ends with a semicolon (`;`).

```cpp
#include <iostream>

int main() {
    std::cout << "Hello C++!";
    return 0;
}
```

Using `using namespace std;` allows names such as `cout` to be used without the `std::` prefix. Qualifying names explicitly is clearer in larger programs.

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello C++!";
    return 0;
}
```

### 2. Console Input with `cin`

Use `std::cin` and `>>` to read a value from the keyboard. Include `#include <iostream>`.

```cpp
#include <iostream>

int main() {
    int age = 0;

    std::cout << "Enter your age: ";
    std::cin >> age;

    std::cout << "You are " << age << " years old.\n";
}
```

Use `std::getline()` to read a complete line, including spaces:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;

    std::cout << "Enter your name: ";
    std::getline(std::cin, name);
}
```

---

## DAY 2 — 29 December 2026: Numeric Variables and Constants

### 3. Integer and Floating-Point Types

An `int` stores a whole number.

```cpp
int age = 30;
int temperature = -5;
```

Multiple variables of the same type can be declared together:

```cpp
int a = 1, b = 2, c = 3;
```

C++ provides several initialization styles:

```cpp
int score = 0;      // Copy initialization
int score{0};       // Braced initialization
int score(0);       // Constructor initialization
```

A `float` stores a decimal number with single precision, typically about 7 significant digits. A `double` provides double precision, typically about 15–17 significant digits.

```cpp
float price = 99.99f;
double pi = 3.141592653589793;
```

The `f` suffix makes `99.99` a `float` literal. Without the suffix, a decimal literal has type `double`.

To control printed decimal precision, include `<iomanip>`:

```cpp
#include <iomanip>
#include <iostream>

int main() {
    float f = 3.14159265359f;
    double d = 3.14159265359;

    std::cout << f << '\n';
    std::cout << std::setprecision(12) << d << '\n';
}
```

### 4. Type Deduction with `auto`

The `auto` keyword instructs the compiler to deduce a variable's type from its initializer.

```cpp
auto score = 10;       // int
auto price = 9.99;     // double
auto temperature = -5; // int
```

Once deduced, the variable has a fixed type.

### 5. Constants

A `const` variable cannot be changed after initialization. Constants are conventionally named using uppercase letters and underscores.

```cpp
const int MAX_VALUE = 100;
const double PI = 3.141592653589793;

// MAX_VALUE = 200; // Error: a const variable cannot be modified.
```

Use `constexpr` when a value can be known at compile time:

```cpp
constexpr int DAYS_PER_WEEK = 7;
```

---

## DAY 3 — 30 December 2026: Text, Boolean, and Fixed-Type Variables

### 6. Character Types

The `char` type stores a single character. Character literals use single quotation marks.

```cpp
char initial = 'J';
char digit = '7';
char symbol = '@';
```

Character values are case-sensitive.

### 7. String Types

The `std::string` type stores a sequence of characters. Include the `<string>` header before using it.

```cpp
#include <string>

std::string name = "Jane";
std::string greeting = "Hello";
```

Using `using namespace std;` allows the shorter `string` name:

```cpp
#include <string>
using namespace std;

string name = "Jane";
```

String literals use double quotation marks, and their contents are case-sensitive:

```cpp
std::string first = "Hello";
std::string second = "hello";
// "Hello" and "hello" are different strings.
```

`std::string::compare()` compares strings lexicographically (by character sequence). It returns a value less than `0` if the left string comes before the right, `0` if they are equal, and a value greater than `0` if it comes after. Do not rely on the exact nonzero return value.

```cpp
std::string left = "apple";
std::string right = "banana";

int result = left.compare(right);
// result is less than 0 because "apple" comes before "banana".

if (left.compare(right) == 0) {
    // The strings are equal.
}
```

For simple equality and ordering checks, comparison operators such as `==`, `!=`, `<`, and `>` are usually easier to read.

### 8. Boolean Types

The `bool` type stores either `true` or `false`.

```cpp
bool is_logged_in = true;
bool has_access = false;
```

By default, `std::cout` displays `true` as `1` and `false` as `0`.

```cpp
#include <iostream>

int main() {
    bool is_active = true;

    std::cout << is_active << '\n'; // 1
}
```

Use `std::boolalpha` to print the words `true` and `false`:

```cpp
#include <iostream>

int main() {
    bool is_active = true;

    std::cout << std::boolalpha << is_active << '\n'; // true
}
```

### 9. Fixed Types and Variable Reassignment

C++ variables have fixed types. Valid reassignment must match the variable's declared type:

```cpp
#include <string>

int age = 25;
std::string name = "Alex";

age = 26;          // Valid: another integer
name = "Jane";     // Valid: another string

// age = "Twenty"; // Error: cannot assign text to an int.
// name = 26;      // Error: cannot assign a number to a string.
```

---

## DAY 4 — 31 December 2026: Identifier Naming, Casting, and Conversions

### 10. Identifier Naming Rules

An identifier can contain letters, digits, and underscores.

- It must begin with a letter or underscore, not a digit.
- It is case-sensitive: `myVar` and `myvar` are different identifiers.
- It cannot be a C++ keyword, such as `int`, `float`, or `double`.

Common naming conventions include:

- `camelCase` for variables and functions: `totalAmount`
- `PascalCase` for class names: `MyClass`
- `snake_case` for file names or codebases that use it: `total_amount`
- `SCREAMING_SNAKE_CASE` for constants and macros: `MAX_SIZE`

```cpp
int age = 23;
double totalPrice = 150.99;
const int MAX_STUDENTS = 100;

int a = 30;                  // Valid, but unclear outside a small loop
double total_price = 10.5;   // Valid; the style depends on project conventions
```

### 11. Implicit and Explicit Casting

Casting converts a value from one data type to another.

#### Implicit Casting

An implicit conversion happens automatically when C++ can perform the conversion.

```cpp
int number = 23;
double decimal = number; // 23 is converted to 23.0
```

#### Explicit Casting

Modern C++ prefers `static_cast` over C-style casts.

```cpp
double price = 19.99;

int a = (int)price;              // C-style cast: 19
int b = static_cast<int>(price); // Modern C++: 19
```

Casting a decimal value to an integer truncates the decimal portion.

### 12. Converting Numbers and Strings

Use `std::to_string()` to convert a numeric value to a `std::string`. Include `<string>`.

```cpp
#include <string>

int number = 789;
std::string text = std::to_string(number); // "789"
```

A `double` is formatted with six decimal places by default:

```cpp
#include <string>

double n = 73.2;
std::string text = std::to_string(n); // "73.200000"
```

Use `std::stoi()` to convert a string to an integer:

```cpp
#include <string>

std::string numberText = "123";
int number = std::stoi(numberText); // 123
```

Use `std::stod()` to convert a string to a double:

```cpp
#include <string>

std::string decimalText = "45.67";
double decimal = std::stod(decimalText); // 45.67
```

Conversion failures throw an exception. Strict input validation may also be needed because `stoi()` can accept an input such as `"123abc"` and stop at the unconverted text.

---

## DAY 5 — 1 January 2027: Operators and Arithmetic Shortcuts

### 13. Arithmetic Operators

Arithmetic operators perform mathematical operations on values.

| Operator | Operation | Example | Result |
|:---:|:---|:---|:---:|
| `+` | Addition | `2 + 3` | `5` |
| `-` | Subtraction | `3 - 2` | `1` |
| `*` | Multiplication | `2 * 2` | `4` |
| `/` | Division | `4 / 2` | `2` |
| `%` | Modulus (integer remainder) | `5 % 2` | `1` |

```cpp
int a = 3;
int b = 5;
int c = a + b; // 8

double x = 3.3;
double y = 4.1;
double z = x + y;
```

Integer division discards the decimal portion:

```cpp
int result = 7 / 2;       // 3, not 3.5
double value = 7.0 / 2.0; // 3.5
```

The modulo operator gives the remainder from integer division:

```cpp
int remainder = 10 % 3; // 1

bool isEven = (number % 2 == 0);
bool isOdd = (number % 2 != 0);
```

For floating-point remainders, use `std::fmod()` from `<cmath>`:

```cpp
#include <cmath>

double remainder = std::fmod(5.2, 2.0); // 1.2
```

Modulo and `fmod()` may return a negative result depending on the dividend's sign:

```cpp
-7 % 3; // -1
```

The `%` operator works only with integer types.

### 14. Comparison Operators

Comparison operators compare two values and produce a `bool` result (`true` or `false`).

| Operator | Meaning | Example |
|:---:|:---|:---|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `<` | Less than | `a < b` |
| `>` | Greater than | `a > b` |
| `<=` | Less than or equal to | `a <= b` |
| `>=` | Greater than or equal to | `a >= b` |

```cpp
int age = 20;
bool isAdult = (age >= 18); // true
bool sameAge = (age == 20); // true
```

Use `==` to compare values for equality; a single `=` assigns a value. Strings can also be compared with these operators. `std::string` comparisons are lexicographical and case-sensitive.

```cpp
std::string first = "apple";
std::string second = "banana";

bool comesFirst = (first < second); // true
bool sameText = (first == second);  // false
```

### 15. Assignment and Compound Assignment Operators

A compound assignment operator performs an arithmetic operation and assigns the result back to the variable.

| Full form | Shortcut | Effect |
|:---|:---|:---|
| `x = x + y` | `x += y` | Add `y` to `x` |
| `x = x - y` | `x -= y` | Subtract `y` from `x` |
| `x = x * y` | `x *= y` | Multiply `x` by `y` |
| `x = x / y` | `x /= y` | Divide `x` by `y` |
| `x = x % y` | `x %= y` | Replace `x` with the remainder |

```cpp
int count = 5;

count += 2; // 7
count -= 4; // 3
count *= 3; // 9
count /= 3; // 3
count %= 2; // 1
```

The assignment operator `=` copies or calculates a value and assigns it to the variable:

```cpp
int total = 10;
total = total + 5;
```

### 16. Increment and Decrement Operators

`++` increases a variable by 1, and `--` decreases it by 1:

```cpp
int count = 10;
count++; // 11

int value = 4;
value--; // 3
```

Both operators can be written before or after the variable:

| Form | When the value changes | Example |
|:---|:---|:---|
| Prefix: `++x` | Value changes before use | `y = ++x` |
| Postfix: `x++` | Value is used before it changes | `y = x++` |
| Prefix: `--x` | Value changes before use | `y = --x` |
| Postfix: `x--` | Value is used before it changes | `y = x--` |

```cpp
int x = 5;
int prefix = ++x; // x becomes 6; prefix is 6

int y = 5;
int postfix = y++; // postfix is 5; y becomes 6
```

Use prefix or postfix carefully in expressions. For clarity, write standalone increments on their own line:

```cpp
count++;
--value;
```

### 17. Operator Precedence and Parentheses

C++ evaluates expressions according to operator precedence. Parentheses make the intended order explicit.

```cpp
int a = 5 + 3 * 2;       // 11: multiplication occurs first
int b = (5 + 3) * 2;     // 16: parentheses occur first
int c = 20 / 5 * 2;      // 8: division and multiplication are left-associative
```

Use parentheses to improve readability, even when they are not required:

```cpp
bool inRange = ((score >= 50) && (score <= 100));
```
