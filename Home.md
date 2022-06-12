# ❔ What is this?
**A collection of code snippets from coding-related courses**

# 📚 List of courses

| Branch                                               	| Course code                                                  	| Course name                 	|
|:------------------------------------------------------:|:--------------------------------------------------------------:|:-----------------------------:|
| [1.1](https://github.com/itsdmd/University/tree/1.1) 	| [CS103](https://github.com/itsdmd/University/tree/1.1/CS103) 	| Introduction to Programming 	|
| [1.2](https://github.com/itsdmd/University/tree/1.2) 	| [CS104](https://github.com/itsdmd/University/tree/1.2/CS104) 	| Data Structures             	|

***

# 📐 Personal convention
> 🛈 _Will be fully implemented from 12-Jun-2022_

#### Below is a human-friendly summary. For full-fledged formatting style, check out my [.clang-format](https://github.com/itsdmd/Dotfiles/blob/ff5dcf62ed3bc0beee58490c7530838d94f1b1f1/vs-code/.vscode/.clang-format) file.

## 📃 Header
* Use `#ifndef` guard.
* Order of libraries inclusion:
  1. C
  2. C++
  3. Additional/External
  4. Project's
* Templates and inline functions (≤ 10 lines) will have their definition within header file.

## 🔎 Scoping
* Only use `using std::string` format.
* Place non-member functions inside a namespace.
* If non-member function is for internal usage only (no need for external referece), declare it as `static`.
* Always give local variable initialize value when possible.

## 📦 Class
* Constructors should never call virtual functions.
* Terminate the program if an error occurs in the constructor.
* Use a struct only for passive objects that **carry data**; everything else is a class.

## 🦾 Function
* Prefer using return values rather than output parameters (eg. `convert(int const in, int &out)`).
* If output parameters are used, they must appear after (their respective) input parameters.
* Input parameters should be passed-by-reference and a constant.

## 🪪 Naming
| **_Category_**   | **_Convention_**                                            |  **_Example_** |
|------------------|-------------------------------------------------------------|:--------------:|
| **Source File**  | Lower, dash                                                 |  `w01-02.cpp`  |
| **Class/Type**   | Pascal                                                      |  `ComplexInt`  |
| **Function**     | Camel                                                       |   `readFile`   |
| **Constant**     | Upper-Snake                                                 |   `MAX_RANGE`  |
| **Global Var**   | `g_` prefix, Camel                                          | `g_systemName` |
| **Member Const** | `m_` prefix, upper-snake                                    | `m_PI_ROUNDED` |
| **Member Var**   | `m_` prefix, Camel                                          |  `m_userName`  |
| **Local Var**    | Camel, with underscore before index                         | `vectorSize_1` |
| **Iterator**     | Starts with `i` for 1st level<br>and `j` for 2nd level etc. |                |
| **Namespace**    | Lower, underscore                                           | `custom_nmspc` |
| **Enumerate**    | Pascal                                                      |  `EmptyInput`  |

## 📝 Comment
* **File:** broadly describe the contents of the file.
* **Include:** list of namespace that being used from a non-apparant libraries and elaborate on its usage if needed.
* **Class:** describes what it is and how it should be used.
* **Function:** ditto, but be more explanatory for complex functions.
  * _Exceptions:_ Constructor, destructor and straightforward operator overload.
* **Member data:** describes the purpose, and describes the existence and meaning of sentinel values (eg. `nullptr` or `-1`) when they are not obvious.
* **Variable:** describes what it's used for, and why it needs to be global if any.

## 📏 Format

### 🛈 **Region vs. Group**
* **Region**: A collection of subject-related functions
  * _Example_: a class' functions
* **Group**: A collection of functionality-related functions
  * _Example_: a class' calculation-related functions

### ⇰ Indentation
* Use 4-space wide tab indent for source file and 2-space indent for header.
* Access specifier should be at the same indent level with class declaration.
* Multi-line declaration (eg. variables of same type, functions' parameters) should be horizontally aligned with the first member (might use whitespace if needed).
```cpp
void function(int const &i1,
              int const &i2) {
    // ...
}
```

### ⇔ Spacing
* **Space between:**
  * closing parenthesis and open curly bracket.
  * operands and operators.

* **No space between:**
  * between function name and open parenthesis.
    * _Exception:_ operator overload.
  * between parameters and parenthesis.
  * between operands and parenthesis.
  * parenthesis.
  * pointer period or arrow.
  * type and pointer's asterisk.
  * pass-by-reference symbol `&` and variable name.

* **Blank line:**
  * Single:
    * Include guard.
    * `#include` group.
    * Function declaration within the same group and region.
    * Relating classes
    * Access specifiers' blocks.
    * Conditional clause.
    * Loop.
  * Double:
    * `using <...>::<...>`.
    * First function declaration of a different group within the same region.
    * Un-relating classes.
    * `return`
      * _Exception:_ when it's the only line
  * Triple:
    * First line after `#include` or `using`
    * First function of a different group and region
    * Class declaration and implementation block (for header files that also contain implementation).

* The open curly brace is always on the end of the last line of the function declaration.
* The close curly brace is either on the last line by itself or on the same line as the open curly brace.

## 📌 Example
```cpp
#ifndef CALCULATOR_H
#define CALCULATOR_H

#include <math.h>        // std::pow, std::sqrt (take square root)

#include <string>
#include <vector>


using std::string;
using std::sqrt;
using std::pow;
using std::vector;



// Contains user-defined arithmetic operations
template <class T>
class Calculator {
private:
  T m_data = 0;

public:
  T& calculate(const T* &this, const T* &that);
};

// A collection of multiple Calculator objects for complex arithmetic equation calculation
class Calculators {
private:
  vector<Calculators> m_calcs;
};


// Formats the output and print it to the terminal
class DisplayUnit {
private:
  string m_msg = "";
};



// A special operation to retrieve a number to use for seeding
template <class T>
T& preSeedOperation(T const &inp_1, T const &inp_2) {
  T res = sqrt(inp_1 + pow(this->m_dat, inp_2));

  if (((res == 0) || (res == 7)) && (res < 20)) {
    return -1;
    
    
  return res;
}

#endif
```