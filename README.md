# C++ OOP Projects

Two C++11 console programs that demonstrate classes, inheritance, virtual functions, abstract classes, static members, operator overloading, exceptions, and file input/output. Both save runtime data to files in the **current working directory**, so records persist after the program closes.

Repo: https://github.com/aunhaiderniazi-lab/cpp-oop-projects

## Projects

| Project | Source | Runtime data | Output | What it does |
|---|---|---|---|---|
| **Smart Bank** | `smart-bank/bank.cpp` | `bank.txt` | `bank` / `bank.exe` | Savings + Current accounts, PIN login, deposit, withdraw, transfer, month-end, persistence |
| **Course Registration** | `course-registration/reg.cpp` | `courses.txt`, `students.txt` | `reg` / `reg.exe` | Student registration/drop/schedule, prerequisites, seat limits, 18-credit cap, admin course management, persistence |

## Requirements

- C++11 compiler (MinGW/MSYS2, GCC/Clang, MSVC with compatible flags, or emu-less native C++ environment)
- Git, optional

## Build + run both projects

### macOS / Linux

```bash
git clone https://github.com/aunhaiderniazi-lab/cpp-oop-projects.git
cd cpp-oop-projects

g++ -std=c++11 -Wall -Wextra smart-bank/bank.cpp -o bank
g++ -std=c++11 -Wall -Wextra course-registration/reg.cpp -o reg

./bank
./reg
```

### Windows PowerShell

```powershell
git clone https://github.com/aunhaiderniazi-lab/cpp-oop-projects.git
Set-Location .\cpp-oop-projects

g++ -std=c++11 -Wall -Wextra smart-bank\bank.cpp -o bank.exe
g++ -std=c++11 -Wall -Wextra course-registration\reg.cpp -o reg.exe

& .\bank.exe
& .\reg.exe
```

### Windows cmd

```bat
git clone https://github.com/aunhaiderniazi-lab/cpp-oop-projects.git
cd cpp-oop-projects

g++ -std=c++11 -Wall -Wextra smart-bank\bank.cpp -o bank.exe
g++ -std=c++11 -Wall -Wextra course-registration\reg.cpp -o reg.exe

bank.exe
reg.exe
```

### Run one project only

```bash
# Smart Bank (repo root)
g++ -std=c++11 -Wall -Wextra smart-bank/bank.cpp -o bank
./bank                    # macOS/Linux
```

```powershell
# Smart Bank (Windows PowerShell)
g++ -std=c++11 -Wall -Wextra smart-bank\bank.cpp -o bank.exe
& .\bank.exe
```

```bash
# Course Registration (repo root)
g++ -std=c++11 -Wall -Wextra course-registration/reg.cpp -o reg
./reg                     # macOS/Linux
```

```powershell
# Course Registration (Windows PowerShell)
g++ -std=c++11 -Wall -Wextra course-registration\reg.cpp -o reg.exe
& .\reg.exe
```

Use **one-word names** (use `_` for spaces). At menus, type **numbers only**. Invalid numeric input is rejected; invalid menu choices return to the menu. EOF exits gracefully and destructors still save data.

## Smart Bank

Run: `bank` / `bank.exe`; source `smart-bank/bank.cpp`; data `bank.txt`.

### Features

- **Savings** accounts earn **1% interest** at month-end
- **Current** accounts allow **Rs 5000 overdraft**; **Rs 100 monthly fee** at month-end
- Accounts have ID, name, salted PIN digest, balance, type, month-end status
- **Deposit**, **withdraw**, **transfer**, **balance**, **month-end**, **logout**
- **4-digit PIN**; no PIN is stored in cleartext; random salt + FNV-1a digest is saved
- Month-end is limited to once per calendar month, persisted across restarts
- Invalid amounts / insufficient funds / overdraft / transfer errors print `Error: ...`
- Invalid type, invalid PIN, invalid opening deposit are rejected
- New account IDs use `max(existing IDs) + 1`, starting at `1001`
- Salted digests are **not a production password KDF**; FNV-1a is only used here to avoid cleartext PIN storage in a lab project
- Legacy cleartext PIN records can be migrated on load

### Menus

```text
Main:
1.Open Account
2.Login
3.Exit

Open account:
Name                 (one word)
1                    Savings / 2 Current
4-digit PIN
Opening deposit      (cannot be negative)

Login:
Account ID
PIN

1.Balance
2.Deposit
3.Withdraw
4.Transfer
5.Month-end
6.Logout

Transfer inputs: To ID + Amount
```

### OOP pieces

- `Account` abstract base class; `Savings`, `Current`, `Bank`
- `virtual` `withdraw`, `type`, `applyMonthEnd`; pure virtual abstract methods
- `Account::total` static member
- `operator+=` deposit operator
- `deposit`, `withdraw`, `check`, `hashPin`, `makeSalt`, `sameHash`, `save`, `show`, `monthEnd`
- `string` exceptions for invalid amounts, insufficient funds, overdraft, transfer, month-end, date errors
- `ifstream` / `ofstream` persistence in `bank.txt`

### Sample tested session

```text
Smart Bank - by Aun Haider Niazi
Account created! Your ID: 1001
[Savings] #1001 Aun_Test | Balance: Rs 100.00
Total accounts: 1
```

## Course Registration

Run: `reg` / `reg.exe`; source `course-registration/reg.cpp`; data `courses.txt`, `students.txt`.

### Features

- Student login / new student / admin / exit
- Courses list with code, name, credits, seats remaining, prerequisite
- Register / drop / schedule
- **Prerequisites** (`none` or course code that must be completed)
- **Seat limits**; cannot register full, duplicate, completed, unknown, or invalid courses
- **18-credit cap**; currently registered course credits + new course credits must be `<= 18`
- Default courses seeded when no `courses.txt` / empty course list:
  - `CS101 Programming 3 30 none`
  - `CS102 OOP 3 25 CS101`
  - `CS201 DataStructures 3 25 CS102`
  - `CS301 Database 3 20 CS201`
  - `MT101 Calculus 3 40 none`
- New student IDs use `max(existing IDs) + 1`, starting at `2001`
- Completed courses (`done`) and registered courses (`regd`) persist per student
- Malformed `students.txt` records are rejected safely; null course lookups are checked; stale/malformed entries don't cause dereference

### Menus

```text
Main:
1.Student login
2.New student
3.Admin
4.Exit

Student:
1.Courses
2.Register
3.Drop
4.My schedule
5.Back

Admin (only if ADMIN_PASSWORD is set):
1.Add course
2.Mark completed
3.View courses
4.Back

Add course inputs:
Code Name(one word) Credits Seats Prereq(or none)

Mark completed inputs:
Student ID + Course code   (student must currently be registered in course)
```

### Admin access

Admin features are **disabled** unless environment variable `ADMIN_PASSWORD` is set to a non-empty value. There is **no built-in `admin123` password**.

```powershell
# PowerShell
$env:ADMIN_PASSWORD = "choose_a_password"
& .\reg.exe
```

```bat
REM cmd
set ADMIN_PASSWORD=choose_a_password
reg.exe
```

```bash
# macOS/Linux
export ADMIN_PASSWORD="choose_a_password"
./reg
```

Do not commit real passwords. To disable admin again, unset `ADMIN_PASSWORD` or set it to empty.

### OOP pieces

- `Person` abstract base class; `Student`, `Course`, `University`
- `virtual` `role`; pure virtual abstract method
- `Student::MAX` static `18`-credit cap
- `Student::has`, `Course::full`, `University::course`, `University::student`, `University::credits`
- `string` exceptions for invalid courses, prerequisites, credits, seats, full/duplicate/completed, schedule errors, admin course creation
- `ifstream` / `ofstream` persistence in `courses.txt`, `students.txt`

### Sample tested session

```text
Course Registration System - by Aun Haider Niazi
Account created! Your ID: 2001
Registered in Programming
Student: Aun_Test (#2001)
Completed:
Credits: 3/18
```

## Runtime files

These are created in the **current working directory**, not necessarily repo root:

```text
bank.txt        Smart Bank saved accounts
courses.txt     Course Registration saved courses
students.txt    Course Registration saved students
```

They are safe to delete to reset data. Built binaries are `bank`, `bank.exe`, `reg`, `reg.exe`.

## Verification

Built + ran both from repo source in isolated temp directories. Both compile with `-std=c++11 -Wall -Wextra`; output binaries run. Runtime checks passed; `git diff --check` passes.

**Smart Bank tested:** create Savings + Current; PIN; deposit; withdraw; transfer; Savings 1%; Current Rs 100 monthly fee + Rs 5000 overdraft; month-end; persistence; no PIN in cleartext; printed balances.
**Course Registration tested:** new/login; list/register/drop; schedule; prerequisites; `CS101`/`CS102`; seat limits; 18-credit cap; admin disabled; `ADMIN_PASSWORD`; admin add course; admin list + mark completed; persistence; no built-in `admin123`.
**Admin tested:** `ADMIN_PASSWORD` enabled + disabled; add course; mark completed; list courses.

## Author

Aun Haider Niazi, BS Information Engineering Technology, Foundation University Islamabad (FUSST)
