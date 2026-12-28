
```markdown:C++ Notes - My Learning Journey:cpp_notes.md
# C++ Notes — My Learning Journey

> **Started:** 28 December 2026
>
> **Format:** Obsidian / GitHub Markdown with clean topic headers and syntax-highlighted C++ code blocks.

## DAY 1 — 28 December 2026: Input/Output & Program Structure

### 1. `#include <iostream>` & Headers

`#include <iostream>` adds a header file to your program. A header file declares functions and objects that your program can use—`iostream` provides `std::cout`, which prints text to the terminal.

* `main` is a function: a named block of code where the program starts running.
* `int` before `main()` means the function promises to return a whole number (a status code).
* `return 0;` fulfills that contract with a "no errors" signal.
* `std::` means `cout` comes from the C++ standard library (`std` namespace).
* A statement is one instruction and **must** end with a semicolon (`;`). Without it, you get a compilation error and the program will not run.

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
>
> ```cpp
> using namespace std;
> ```