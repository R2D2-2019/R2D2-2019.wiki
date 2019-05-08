
# R2D2 2019 - Style guide

## Why a style guide?

The goal of this style guide is two-fold:

-   Create a single coding standard for all teams to create consistency
    
-   Prevent common issues and pitfalls
    

Every coding rule is annotated with "**Rule:**". In the rule description is described whether the rule is always applied or conditionally applied. It's also possible for a rule to describe a general guideline or rule of thumb. Rules are often accompanied with code examples for clarification.

## Rules and guidelines (Python)
For Python, the PEP-8 styleguide is the norm: [https://www.python.org/dev/peps/pep-0008/](https://www.python.org/dev/peps/pep-0008/)

### Error handling (`None` vs `KeyError`)
Generally, the error handling methods of the `dict` type is used:
 - A `get` function will return `None` when the key is not found (or another specified default if applicable). The signature of the `dict.get` function is `dict.get(key, default = None))`
 - The `[]` operator will raise a `KeyError` when the key couldn't be found.

### Line length
The lenght of a Python line must be shorter than 100 characters

## Rules and guidelines (C++)

### Files

**Rule:** files are always *snake_case*.

**Rule:** the following file extensions are always used for the specified file types:

-   .hpp for headers
    
-   .cpp for source
    
  

### Indentation

**Rule:** indents are always 4 spaces.

*Note: many editors can be configured to automatically convert tabs into 4 spaces.*

### Naming and capitals

**Rule:** the following code styles are always used in the given situation:

-   PascalCase:
    -   Template arguments
    
-   snake_case
    -   Classes (with _c postfix)
    -   Structs (with _s as postfix)
    -   Variable names
    -   Function names
    -   Function parameter names
    

  

Example class:

  
```cpp

// stack.hpp

template<typename T, size_t MaxSize>
class stack_c {
private:
    T buffer[MaxSize] = {};  
    size_t top = 0;

public:
    void push(const T &val) {  
        buffer[++top] = val;
    }
  
    void pop() {
        top -= 1;
    }
 
    T &peek() {
        return buffer[top - 1];
    }
   
    size_t size() const {
        return top;
    }
  
    constexpr size_t max_size() const {
        return MaxSize;
    }
};
```

  
  

### Naming:

Use logical and descriptive names, within reason:
```cpp
// Do
int price_count_reader; // No abbreviation.
int num_errors; // "num" is a widespread convention.
int num_dns_connections; // Most people know what "DNS" stands for.
int lstm_size; // "LSTM" is a common machine learning abbreviation.

 
// Don't
int n; // Meaningless.
int nerr; // Ambiguous abbreviation.
int n_comp_conns; // Ambiguous abbreviation.
int wgc_connections; // Only your group knows what this stands for.
int pc_reader; // Lots of things can be abbreviated "pc".
int cstmr_id; // Deletes internal letters.
FooBarRequestInfo fbri; // Not even a word.
```

### Structs vs classes

**Rule:** a type is always declared using struct when it is a [POD-type](https://stackoverflow.com/questions/146452/what-are-pod-types-in-c):

-   All members are public (no private or protected)

-   No constructors or destructors
    
-   No virtual functions or inheritance
    

**Rule:** for all other situations, class is used.

  

### Namespaces

**Rule:** always use the namespace r2d2 as the parent namespace.

**Rule:** specific modules always use their own namespace.

*Example for a “LoRa” module:*
```cpp
namespace r2d2::lora {
    // ...
}
```

### Guards

**Rule:** every header file starts with #pragma once on the first line. This replaces include guards.

*Non-standard compilers (e.g. Jetson) that don't support `#pragma once` are exempt from this rule and will use include guards.*
*More information on pragma once: [https://en.wikipedia.org/wiki/Pragma_once](https://en.wikipedia.org/wiki/Pragma_once)*

### Constructors and initializer list
**Rule:** short initializer lists are put on a new line:
```cpp
class test_c {
protected:
    int x, y, z;
public:
    test_c(int x, int y, int z) 
            : x(x), y(y), z(z) {}
};
```

**Rule:** with long initializer lists, each arguments gets its own line:
```cpp
class test_c {
protected:
    std:array<int, 24> all_data_in_test;
    uint8_t address;
public:
    test_c(std::array<int, 24> all_data_in_test, uint8_t address)
        : all_data_in_test(all_data_in_test),
          address(address) {}
};
```

### Brackets and conditions

**Rule:** brackets always start on the same line as the preceding declaration or control structure. Brackets always end on their own line.

```cpp
class i2c_bus_c {
private:
    void internal_method() {
        // …
    }

public:
    bool external_method() const {
        return  true;
    }
};
```
  

**Rule:** if, else  if  and else statements always use brackets. The short style is disallowed:
```cpp
// Do
if (condition) {
    // ...
}

// Don't
if (condition)
    // ...
```

  
**Rule:** else  if  and else  always have brackets on both sides:
```cpp
if (condition) {

} else  if (other_condition) {

} else {

}
```

**Rule:** There is a single space between the if and the brackets. There are no spaces in the condition block adjacent to the brackets. For example:
```cpp
// Do
if (true) {
    // ...
}

// Don't
if( true ) {
    // ...
}
```
 

### Pointers and references

**Rule:**  no spaces around a dot or arrow:
```cpp
x = *p;
p = &x;
x = r.y;
x = r->y;
```
  

**Rule:** when a pointer or reference variable is declared, the * or & is always directly adjacent to the variable name, not the type.:
```cpp
// Do
char *c;
const string &str;

// Don't
char * c;
const string& str;
```
 

### Output parameters

**Rule:** prefer using return values rather than output parameters.

**Rule:**  if output parameters are used, they should appear after the input parameters in the parameter list declaration:
```cpp
void method(int in1, const std::string &in2, int *out1)
```

### 0, nullptr and NULL

Rules: The following statements are always true:

-   `0` is used for integers
    
-   `0.0` is used for reals
    
-   `nullptr` is used for address values
    
-   `'\0'` is used for the null character
    

  

### Casting

**Rule:** always use C++-style casts:
```cpp
static_cast<long>(x)
dynamic_cast<base_c*>(&derived)
```

### Preprocessor macros

**Rule:** avoid defining macros, especially in headers. The following structures are strongly preferred:

-   inline functions
    
-   enums
    
-   constexpr (static) variables
    


### Math library
**Rule:**  always use the `<cmath>` library. E.g. use `M_PI` for pi.
  
### Watch out for
**Rule:** the following types should be used sparingly. Because of missing hardware support, performance degradations are likely to happen:
 - 64 bits integer types (e.g. `uint64_t`) should be used at little as possible
 - Avoid using `double` or `float` unless absolutely necessary


### Not allowed

**Rule:** never use  mutable global variables:
```cpp
int a;
int b;

int main() {
    // …
}
```

  

*Note: singletons, statics or constexpr definitions are not considered here.*

**Rule:**  `using namespace xyz` is not allowed in headers.

### Doxygen and comments

**Rule:**  every function, no matter the visibility, is described using a comment and annotated appropriately.

**Rule:** classes and variables are annotated with a Doxygen comment, if the name doesn't make clear what functionality the class provides.

Example for the above rules:
```cpp
/**
 * Class x_c provides some function.
 */
class x_c {
private:
   /**
    * This function checks for a thing.
    *
    * @internal
    * @return
    */
    bool check_something() const {
        // …
    }

public:
   /**
    * This function does something with
    * X.
    */
    void do_something() {
        // …
    }
    
   /**
    * This function does something
    * using the template param T.
    *
    * @tparam T
    * @return
    */
    template<typename T>
    T other_function() {
        // …
    }
};
```

### References
[https://google.github.io/styleguide/cppguide.html](https://google.github.io/styleguide/cppguide.html)
