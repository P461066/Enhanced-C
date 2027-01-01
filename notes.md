<img width="3072" height="1856" alt="Screenshot From 2026-12-20 22-42-56" src="https://github.com/user-attachments/assets/e7c987b0-7517-4feb-b030-c2a6f2fb84ea" />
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

Using `using namespace std;` allows names such as `cout` to be used without the `std::` prefix. Qualifying names explicitly is more clear in larger programs.

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello C++!";
    return 0;
}
```

---

## DAY 2 — 29 December 2026: Numeric Variables and Constants

### 2. Integer and Floating-Point Types

An `int` stores a whole number.

```cpp
int age = 30;
int temperature = -5;
```

Multiple variables of the same type can be declared together.

```cpp
int a, b, c;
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

To control decimal precision when printing, include `<iomanip>`:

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

### 3. Type Deduction with `auto`

The `auto` keyword instructs the compiler to deduce a variable's type from its initializer.

```cpp
auto score = 10;       // int
auto price = 9.99;     // double
auto temperature = -5; // int
```

Once the compiler deduces the type, the variable has a fixed type.

### 4. Constants

A `const` variable cannot be changed after initialization. Constants are conventionally named using uppercase letters and underscores.

```cpp
const int MAX_VALUE = 100;
const double PI = 3.141592653589793;

// MAX_VALUE = 200; // Error: a const variable cannot be modified.
```

---

## DAY 3 — 30 December 2026: Text, Boolean, and Fixed-Type Variables

### 5. Character Types

The `char` type stores a single character. Character literals use single quotation marks.

```cpp
char initial = 'J';
char digit = '7';
char symbol = '@';
```

Character values are case-sensitive.

### 6. String Types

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

### 7. Boolean Types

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

### 8. Fixed Types and Variable Reassignment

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

### 9. Identifier Naming Rules

An identifier can contain letters, digits, and underscores.

- It must begin with a letter or underscore, not a digit.
- It is case-sensitive: `myVar` and `myvar` are different identifiers.
- It cannot be a C++ keyword, such as `int`, `float`, or `double`.

Common naming conventions include:

- `camelCase` for variables and functions: `totalAmount`
- `PascalCase` for class names: `MyClass`
- `snake_case` for file names or in codebases that use it: `total_amount`
- `SCREAMING_SNAKE_CASE` for constants and macros: `MAX_SIZE`

Use descriptive names and reserve short names for simple loop counters.

```cpp
int age = 23;
double totalPrice = 150.99;
const int MAX_STUDENTS = 100;

int a = 30;                  // Valid, but unclear outside a small loop
double total_price = 10.5;   // Valid; the style depends on project conventions
```

### 10. Implicit and Explicit Casting

Casting converts a value from one data type to another.

#### Implicit Casting

An implicit conversion happens automatically when C++ can safely apply the conversion.

```cpp
int number = 23;
double decimal = number; // 23 is converted to 23.0
```

Arithmetic follows the types involved. In the following example, `84` and `2` are integers, so `/` performs integer division before the result is assigned:

```cpp
int x = 84;
int integerResult = x / 2; // 42

double decimalResult = x / 2.0; // 42.0
```

To avoid accidental integer division, ensure that at least one operand is floating-point.

#### Explicit Casting

Explicit casting makes a conversion intentional. Modern C++ prefers `static_cast` over C-style casts.

```cpp
double price = 19.99;

int a = (int)price;             // C-style cast: 19
int b = static_cast<int>(price); // Modern C++: 19
```

Casting a decimal value to an integer truncates the decimal portion.

### 11. Converting Numbers and Strings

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

If a conversion cannot complete, `std::stoi()` or `std::stod()` throws an exception. A successful conversion of `"123abc"` may also stop before invalid trailing characters, so input should be validated when strict parsing is required.

--- 

## DAY 5 - 01 January 2027: Arithmetic operators, Increment and decrement operators 

### 12. Arithmetic operators 

Arithmetic operators perform mathematical operations on values.

| **Operator** | **Operation** | **Example** | **Result** |
|:------------:|:--------------|:------------|:----------:|
| `+` | Addition | `2 + 3` | `5` |
| `-` | Subtraction | `3 - 2` | `1` |
| `*` | Multiplication | `2 * 2` | `4` |
| `/` | Division | `4 / 2` | `2` |
| `%` | Modulus (remainder) | `5 % 2` | `1` |

Using arithmetic operators with integers 
```cpp 
int a = 3;
int b = 5;
int c = a + b; // c holds 8
```

Using arithmetic operators with decimal numbers (double)
```cpp 
double x = 3.3;
double y = 4.1;
double z = x + y; // z holds 7.4 
```
The modulo operator `%` gives the remainder of a division 

`result = dividend % divisor;`
Example:    
`result = 10 % 3; // result is 1`
Common use case. Checking if a number is even or odd:
- Even numbers: `number % 2 == 0`
- Odd numbers: `number % 2 != 0` (`-3 % 1` is `-1`, not `1`)

For floating-point numbers, use `fmod()` from `<cmath>`:
```cpp
#include <cmath>

double result = fmod(5.2, 2.0); // result is 1.2
double result2 = fmod(7.8, 3.5); // result2 is 0.8
```
> When the divisor is larger that the dividend,the result equals the the dividend
> This applies to both `%` and `fmod()`.

### 13. Increment and decrement operators 

Increment and decrement operators are used to to increase or decrease the value of a variable by 1.

The increment operator `++` increases the variable by 1:
```cpp 
int count = 10;
count++; // the count i now 11
```

The decrement operator `--` decreases a variable by 1.
```cpp
int value = 4;
value--; // value is now 3
```

The `++` and `--` operators are special shortcuts that ONLY work for adding or subtracting 1. There is no `**` or similar operator for multiplication.
For regular arithmetic operations (like multiplication, division, or adding/subtracting by amounts other than 1), You can use the assignment pattern

```cpp 
int count = 5;
count = count + 2; // Add 2: count is now 7
count = count * 2; // Multiply by 2: count is now 14
count = count - 4; // Subtract 4: count is now 10
```
