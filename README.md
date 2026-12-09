# C++ OOP Projects

Two small C++ programs that use classes. Both save their data to files, so records stay after the program closes.

## Projects

- **Smart Bank** (`smart-bank/bank.cpp`): accounts with a PIN, deposit, withdraw, transfer, and a month-end step. Savings accounts earn 1% interest. Current accounts allow a Rs 5000 overdraft and a Rs 100 monthly fee. Saves to `bank.txt`.
- **Course Registration** (`course-registration/reg.cpp`): students register for courses. Rules: prerequisites, seat limits and an 18-credit cap. Admin features are enabled by setting the `ADMIN_PASSWORD` environment variable; when it is unset or empty, admin access is disabled. There is no built-in `admin123` password. Saves to `courses.txt` and `students.txt`.

## Run it

```
g++ -std=c++11 smart-bank/bank.cpp -o bank && ./bank
g++ -std=c++11 course-registration/reg.cpp -o reg && ./reg
```

On Windows, use `bank.exe` and `reg.exe` instead of `./bank` and `./reg`.

Use one-word names (use `_` for spaces). Type numbers only at the menus.

## Concepts used

Classes, inheritance, virtual functions, abstract classes, static members, operator overloading, exceptions, and file input/output.

## Author

Aun Haider Niazi, BS Information Engineering Technology, Foundation University Islamabad (FUSST)
