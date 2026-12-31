# C++ Notes — My Learning Journey

> **Started:** 28 December 2026  
> **Format:** Obsidian / GitHub Markdown with clean topic headers and syntax-highlighted C++ code blocks.

---

## DAY 1 — 28 December 2026: Input/Output and Program Structure

### 1. Headers and the `iostream` Library

`#include <iostream>` adds declarations from the C++ standard library to your program. The `iostream` header provides standard input and output objects such as `std::cout`.

- `main()` is the function where program execution begins.
- `int` before `main()` specifies that the function returns an integer status code.
- `return 0;` indicates that the program completed without errors.
- `std::` specifies the C++ standard namespace.
- Statements end with a semicolon (`;`).

```cpp
#include <iostream>

int main() {
    std::cout << "Hello C++!";
    return 0;
}
```

> **Tip:** Using `using namespace std;` allows unqualified names such as `cout`, but `std::cout` is generally more explicit and avoids name conflicts.

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello C++!";
    return 0;
}
```

---

## DAY 2 — 29 December 2026: Numeric Types and Variable Initialization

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

C++ supports several initialization styles:

```cpp
int score = 0;      // Copy initialization
int score{0};       // Braced initialization
int score(0);       // Constructor initialization
```

Braced initialization is recommended because it helps prevent narrowing conversions.

### 3. Floating-Point Types

Use `float` or `double` to store decimal numbers:

- `float` provides single precision, typically about 7 significant digits.
- `double` provides double precision, typically about 15–17 significant digits.

```cpp
float price = 99.99f;
double pi = 3.141592653589793;
```

The `f` suffix makes `99.99` a `float` literal. Without it, a decimal literal is a `double`.

To control printed precision, include `<iomanip>`:

```cpp
#include <iomanip>
#include <iostream>

int main() {
    float f = 3.14159265359f;
    double d = 3.14159265359;

    std::cout << f << '\n';                          // 3.14159
    std::cout << std::setprecision(12) << d << '\n'; // 3.14159265359
}
```

### 4. Type Deduction with `auto`

The `auto` keyword lets the compiler deduce a variable's type from its initializer.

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

---

## DAY 3 — 30 December 2026: Character, String, Boolean, and Type Safety

### 6. Character Types

The `char` type stores a single character:

```cpp
char initial = 'J';
char digit = '7';
char symbol = '@';
```

Character literals use single quotation marks. Character values are case-sensitive.

### 7. String Types

The `std::string` type stores a sequence of characters. Include the `<string>` header before using it.

```cpp
#include <string>

std::string name = "Jane";
std::string greeting = "Hello";
```

Alternatively, `using namespace std;` allows the shorter `string` name:

```cpp
#include <string>
using namespace std;

string name = "Jane";
```

String literals use double quotation marks, and strings are case-sensitive:

```cpp
string first = "Hello";
string second = "hello";
// "Hello" and "hello" are different strings.
```

### 8. Boolean Types

The `bool` type stores either `true` or `false`.

```cpp
bool is_logged_in = true;
bool has_access = false;
```

By default, `std::cout` displays booleans as `1` for `true` and `0` for `false`.

```cpp
#include <iostream>

int main() {
    bool is_active = true;

    std::cout << is_active << '\n'; // 1
}
```

Use `std::boolalpha` to print the words `true` and `false`:

```cpp
std::cout << std::boolalpha << is_active << '\n'; // true
```

### 9. Type Safety and Variable Reassignment

C++ variables have fixed types. Valid reassignment must match the variable's declared type:

```cpp
#include <string>

int age = 25;
std::string name = "Alex";

age = 26;           // Valid
name = "Jane";      // Valid

// age = "Twenty";  // Error: cannot assign text to an int.
// name = 26;       // Error: cannot assign a number to a string.
```
---

## DAY 4 - 31 December 2026: Naming rules, Casting, Convert numbers to strings,

### 10. Naming rules

C++ rules can 
- Name can contain letters, digits and underscores
- Name must begin with letter or underscore
- Name are case-sensitive (`myVar` != `myvar`)
- Name cannot be C++ keywords (e.g, `int`, `float`)

Common naming conventions:
- camelCase: variables and functions: `totalAmount`
- PascalCase: class names: `MyClass`
- snake_case: file names / other languages: `total_amount`
- SCREAMING_SNAKE_CASE: constants and macros: `MAX_SIZE`
- Be descriptive, avoid short or unclear names (prefer `numberOfStudents` over `n`)
- Single-letter names only acceptable for simple counters(`i`, `j`, `k`)

```cpp
int age = 23; // good 
double totalPrice = 150.99; // camelCase
const int MAX_STUDENTS = 100; // SCREAMING_SNAKE_CASE

int a = 30; // bad: unclear 
double TOTAL_PRICE // bad: uppercase for a non-constant 
```

### 11. Casting

Type casting converts values from one data type to another 
implicit (automatic) casting: happens automatically:

```cpp
int number = 23;
double decimal = number; // automatically becomes 5.0

int x = 84;
double results = x / 2.0; // results is 3.4 (int/int discards decimal)
```

The type of variable on the left does not change the division.
`double half == 7 / 2;` divides two `int` values first,gets `3` and then stores `3.0`

Explicit (manual) casting: C-style and modern `static_cast`

```cpp
double price = 19.99;

int a = (int) price;  //  C-style: becomes 19
int b = static_cast<int>(price); // modern c++ preferred: becomes 19
```
> *Note*: Casting a `double` to `int` truncates (drops) the decimal part.
> `static_cast<>()`  is preferred in modern C++ for clarity and compiler safety

### 12. Converting numbers to strings 

Convert number to strings using `std:to_string()` :
```cpp 
int number 789;
string text = to_string(number); // becomes "789"
```

Converting doubles shows 6 decimal places by default:
```cpp
double n = 73.2;
string text = to_string(n); // becomes "73.200000"
```

Convert string to integers using `stoi()`
```cpp
string numberText = "123";
int number = stoi(numberText); // becomes 123
```

Convert string to double using `stod()`:
```cpp
string decimalText = "45.67";
double decimal = stod(decimalText); // becomes 45.67
```
> Note: converting invalid string to numbers will throw an error.
