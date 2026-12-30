# C++ Notes — My Learning Journey

> **Started:** 28 December 2026  
> **Format:** Obsidian / GitHub Markdown with clean topic headers and syntax-highlighted C++ code blocks.

---

## DAY 1 — 28 December 2026: Input/Output & Program Structure

### 1. `#include <iostream>` & Headers
`#include <iostream>` adds a header file to your program. A header file declares functions and objects that your program can use—`iostream` provides `std::cout`, which prints text to the terminal.

- `main` is a function: a named block of code where the program starts running.
- `int` before `main()` means the function promises to return a whole number (a status code).
- `return 0;` fulfills that contract with a "no errors" signal.
- `std::` means `cout` comes from the C++ standard library (`std` namespace).
- A statement is one instruction and **must** end with a semicolon (`;`). Without it, you get a compilation error and the program will not run.

```cpp
#include <iostream>

// The program starts here
int main() {
    // Prints Hello C++!
    std::cout << "Hello C++!";

    // The program ends without errors
    return 0;
}
```

> **Tip:** Some programs write only `cout` instead of `std::cout`. That works when you add `using namespace std;` near the top of the file:
> ```cpp
> using namespace std;
> ```
---
## DAY 2 - 29 December 2026: Fundamental Data Types and Variable Initialization

### 2. Integer, Floating-Point, and Auto Type Inference 
`int` is used for whole numbers 
```cpp 
int age == 30;
int temperature = -5
```
- Multiple variables of the same type can be declared in one line
```cpp
int a, b, c;
// Alternative initialization styles:
int score{0};  //brace initialization 
int num(0);  // constructor initialization 
```
- We can use `auto` to let the compiler deduce the type automatically
```cpp 
auto score = 10; // deduced as int
auto price = 9.99 //deduced as double
```

- Decimal numbers are initialized with `float` and `double`
- `float` stores decimal numbers withe single precision (typically 7 decimal digits)
```cpp 
float price = 99.99f;
```
- The `f` suffix explicitly tells the the compiler to treat the number as a float.
- `double` stores decimal numbers with double precision (typically 15-17 decimal digits)
```cpp
float f = 3.14159265359;
double d = 3.14159265359;

count << f << endl; // Prints: 3.14159 (6 significant digits by default)
count << d << endl; // Prints: 3.14159 
count << setprecision(12) << d << endl; // Prints :3.14159265359
```

---
## DAY 3 - 30 December 2026: Character, String, and Boolean Data Types

### 3. Character and String Types
`char` is a single character
`string` is a sequence of characters 
- A char is a single character data type that stores one character (letter, digit, symbols, etc.)
- To declare a char variable,use single quotation marks:
```cpp
char c1 = 'h';
```
- To use a string in c++ we include the string header
```cpp 
#include <string> 
```
- Handle the namespace in one of the ways
### - Method 1 - Using name space
```cpp
#include <string>
using namespace std;

string s1 = "Hello";
```
### - Method 2 - Using std:: prefix
```cpp 
#include <string> 

std::string s1 = "Hello";
```
- String use double quotation  marks and are case sensitive

### 4. Boolean
- A boolean type has only 2 possible values: `true` or `false`
- To declare a boolean variable, use the keyword bool:
```cpp
bool variable_true = true;
bool variable_false = false;
```
- When printing boolean values with count,`true` displays as `1` and `false` displays as `0`
### 4. Constant 
- A constant cannot be changed after initialization. Use `const` followed by the type:
```cpp 
const int MAX_VALUE = 100;
const double PI = 3.14159;

```
- By convention, constant are named in ALL_CAPS.Attempting to modify a constant causes an error:
``` MAX_VALUE = 200; // Error - cannot change constant value```

In C++, variables have fixed types and can only hold values of that specific type:
```cpp
int age = 25; // Can only hold whole numbers 
string str = "abc" // Can only hold text
``` 
- Type mismatches cause errors 
```cpp 
age = "defg" // Error: can't put text in an in variable\
string s = 26; // Error: can't initialize a string with a number
```
- Valid reassignments must match the original type:
```cpp 
age = 26; // Okay: assigning a new integer 
str = "Jane"; // Okay: assigning a new text string
```
