# C++ Control Flow & Operators Guide 🚀

A comprehensive guide to C++ control flow statements, operators, and type casting.

## Table of Contents 📚

* Compound Assignment Operators
* Loop Structures
* Control Flow Statements
* Boolean Formatting
* Type Casting
* Unsigned Integers
* Best Practices Summary
* Quick Reference Card

---

## Compound Assignment Operators 🧮

Perform operation and assignment in one step.

### Syntax & Examples

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;
    
    x += 5;  // x = x + 5 → 15
    x -= 3;  // x = x - 3 → 12
    x *= 2;  // x = x * 2 → 24
    x /= 4;  // x = x / 4 → 6
    x %= 5;  // x = x % 5 → 1
    
    cout << "Final x: " << x << endl;
    return 0;
}
```

### Common Operators

| Operator | Equivalent |
| -------- | ---------- |
| a += b   | a = a + b  |
| a -= b   | a = a - b  |
| a *= b   | a = a * b  |
| a /= b   | a = a / b  |
| a %= b   | a = a % b  |

**Benefits:** Concise code, better performance, clear intent

---

## Loop Structures 🔄

### 1. While Loop

Executes while condition is true.

```cpp
#include <iostream>
using namespace std;

int main() {
    int count = 1;
    
    while (count <= 5) {
        cout << "Count: " << count << endl;
        count++;
    }
    
    return 0;
}
```

### 2. Do-While Loop

Executes at least once, then checks condition.

```cpp
#include <iostream>
using namespace std;

int main() {
    int number;
    
    do {
        cout << "Enter positive number: ";
        cin >> number;
    } while (number <= 0);
    
    cout << "You entered: " << number << endl;
    return 0;
}
```

### 3. For Loop

Ideal for known iteration count.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Count 1 to 5
    for (int i = 1; i <= 5; i++) {
        cout << "i = " << i << endl;
    }
    
    // Sum array elements
    int numbers[] = {1, 2, 3, 4, 5};
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += numbers[i];
    }
    cout << "Sum: " << sum << endl;
    
    return 0;
}
```

---

## Control Flow Statements 🎛️

### 1. Break Statement

Exits loop immediately.

```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            break;  // Exit loop when i=3
        }
        cout << i << " ";  // Output: 1 2
    }
    return 0;
}
```

### 2. Continue Statement

Skips current iteration.

```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            continue;  // Skip iteration when i=3
        }
        cout << i << " ";  // Output: 1 2 4 5
    }
    return 0;
}
```

### 3. Switch Statement

Multi-way selection.

```cpp
#include <iostream>
using namespace std;

int main() {
    int day = 3;
    
    switch (day) {
        case 1: cout << "Monday"; break;
        case 2: cout << "Tuesday"; break;
        case 3: cout << "Wednesday"; break;
        case 4: cout << "Thursday"; break;
        case 5: cout << "Friday"; break;
        case 6: cout << "Saturday"; break;
        case 7: cout << "Sunday"; break;
        default: cout << "Invalid day";
    }
    
    return 0;
}
```

**Important:** Always use `break` to prevent fall-through!

---

## Boolean Formatting 🔧

### Boolalpha Manipulator

Displays `true/false` instead of `1/0`.

```cpp
#include <iostream>
using namespace std;

int main() {
    bool isSunny = true;
    bool isRaining = false;
    
    // Default output (1/0)
    cout << isSunny << " " << isRaining << endl;  // 1 0
    
    // With boolalpha
    cout << boolalpha;
    cout << isSunny << " " << isRaining << endl;  // true false
    
    // Turn off
    cout << noboolalpha;
    cout << isSunny << " " << isRaining << endl;  // 1 0
    
    return 0;
}
```

---

## Type Casting 🔄

### Static Cast

Safe compile-time type conversion.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Double to int
    double pi = 3.14159;
    int intPi = static_cast<int>(pi);
    cout << "Double: " << pi << endl;
    cout << "Int: " << intPi << endl;
    
    // Int to double
    int a = 7, b = 2;
    double result = static_cast<double>(a) / b;
    cout << "Division: " << result << endl;
    
    // Char to int (ASCII)
    char letter = 'A';
    int ascii = static_cast<int>(letter);
    cout << "ASCII of A: " << ascii << endl;
    
    return 0;
}
```

---

## Unsigned Integers 🔢

### Why Use Unsigned?

Larger positive range for non-negative values.

```cpp
#include <iostream>
#include <limits>
using namespace std;

int main() {
    cout << "int range: " << INT_MIN << " to " << INT_MAX << endl;
    cout << "unsigned int range: 0 to " << UINT_MAX << endl;
    
    unsigned int age = 25;
    unsigned int distance = 150;
    unsigned int arraySize = 10;
    
    int numbers[5] = {1, 2, 3, 4, 5};
    for (unsigned int i = 0; i < 5; i++) {
        cout << numbers[i] << " ";
    }
    
    unsigned int x = 5, y = 10;
    cout << "\n5 - 10 = " << x - y << endl; // Wrap-around
    
    return 0;
}
```

### When to Use ✅

* Array indices and sizes
* Counters that can't be negative
* Bit manipulation
* Memory addresses

### When to Avoid ❌

* Arithmetic that may produce negatives
* Loop counters that go below zero

---

## Best Practices Summary 📋

**Loop Selection**

* `for`: Known count
* `while`: Unknown count
* `do-while`: Must run once

**Type Safety**

* Use `static_cast`
* Prefer unsigned for non-negative values
* Always initialize variables

**Control Flow**

* Use `break` to exit
* Use `continue` to skip
* Include `default` in `switch`

**Readability**

* Use `boolalpha`
* Meaningful names
* Comment complex logic

---

## Quick Reference Card 🎴

```cpp
// Compound assignment
x += y;

// Loops
while (condition) {}
do {} while (condition);
for (int i = 0; i < n; i++) {}

// Control flow
break;
continue;
switch(var) { case value: break; }

// Type tools
cout << boolalpha;
static_cast<type>(var);
unsigned int;
```

---

## Conclusion 🎉

Master these fundamental C++ concepts to write efficient, readable, and maintainable code. Practice each concept with small programs to build solid understanding!

Happy coding! 💻✨
