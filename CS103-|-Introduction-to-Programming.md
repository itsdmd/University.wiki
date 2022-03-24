# 🗃️ Array
## ✨ Initializer
Create a new array with user's input
```c++
void ArrayInit(ARRAY &inp, int &size) {
    do {
        std::cout << "\n" << "Number of elements: ";
        std::cin >> size;
    } while (size < 1);

    for (int i = 0; i < size; i++) {
        std::cout << "\n" << "[" << i << "] = ";
        std::cin >> inp[i];
    }
}
```

## 📥 Insert
Add a new element at a given position
```c++
void ArrayInserter(ARRAY &inp, int &size, int val, int pos) {
    for (int i = size; i > pos; i--)
        inp[i] = inp[i-1];
    
    inp[pos] = val;
    size++;
}
```

## 📤 Remove
Add an element at a given position
```c++
void ArrayRemover(ARRAY &inp, int &size, int pos) {
    for (int i = pos; i < size; i++)
        inp[i] = inp[i+1];

    size--;
}
```

## 📊 Sort
Using bubble sort algorithm
```c++
void ArraySorter(ARRAY inp, int size_in, char mode, ARRAY &outp, int &size_out) {
    size_out = size_in;

    for (int i = 0; i < size_in; i++)
        outp[i] = inp[i];

    switch (mode) {
        case 'i': {                                                     // Increment
            for(int i = 0; i < (size_in - 1); i++) {
                for(int j = 0; j < (size_in - i - 1); j++) {
                    if(outp[j] > outp[j + 1]) {
                        int temp = outp[j];

                        outp[j] = outp[j + 1];
                        outp[j + 1] = temp;
                    }
                }
            }

            break;
        }

        case 'd': {                                                     // Decrement
            for (int i = 0; i < size_out; i++) {
                for (int j = i + 1; j < size_out; j++) {
                    if (outp[i] < outp[j]) {
                        int temp = outp[i];

                        outp[i] = outp[j];
                        outp[j] = temp;
                    }
                }
            }

            break;
        }
    }
}
```
---
# ➕ Miscellaneous

## ✅ Check prime number
```c++
template <typename T>
bool IsPrime(T inp) {
    if (inp < 2)
        return false;

    T checkPnt = 0;
    checkPnt = inp/2;

    for(int i = 2; i <= checkPnt; i++) {
        if(inp % i == 0) {
            return false;
        }
    }

    return true;
}
```

## 🔢 Matrix multiply
```c++
#define MAX_SIZE 200
typedef int MATRIX[MAX_SIZE][MAX_SIZE];

void MatrixMultiplier(MATRIX inp_1, int x_1, int y_1,
                      MATRIX inp_2, int x_2, int y_2,
                      MATRIX &outp, int &x_outp, int &y_outp,
                      bool &valid) {
    (x_1 != y_2) ? valid = false : valid = true;

    if (valid) {
        x_outp = x_2; y_outp = y_1;
        int cur_outp_row = 0, cur_outp_col = 0;
        
        for (int row_1 = 0; row_1 < y_1; row_1++) {
            for (int col_2 = 0; col_2 < x_2; col_2++) {
                for (int col_1 = 0; col_1 < x_1; col_1++) {
                    outp[cur_outp_col][cur_outp_row] += inp_1[col_1][row_1] * inp_2[col_2][col_1];
                }
                
                cur_outp_col++;
            }

            cur_outp_col = 0;
            cur_outp_row++;
        }
    }
}
```

## 🔄 Reverse a number
```c++
template <typename T>
T ReverseNum(T inp) {
    T temp, outp;

    while(inp > 0) {
        temp = inp % 10;
        outp = (outp*10) + temp;
        inp = inp / 10;
    }

    return outp;
}
```

## 📜 Selection menu
```c++
void menu()
{
    cout << endl;
    cout << "==================================== Menu ====================================" << endl;
    cout << "1.                                             3.                             " << endl;
    cout << "2.                                             4.                             " << endl;
}
```