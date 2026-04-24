# C-Program-Activity
# C Programming Lab — Decision Making & Branching

## Program 1 — Maximum of Three Numbers

### Question
Write a C program to find the maximum of three numbers without using logical operators.

### Source Code
```c
#include <stdio.h>

int main() {
    int a, b, c, max;
    printf("Enter three integers: ");
    scanf("%d %d %d", &a, &b, &c);

    max = a;
    if (b > max) max = b;
    if (c > max) max = c;

    printf("\nResult: Maximum of (%d, %d, %d) = %d\n", a, b, c, max);
    return 0;
}
```

### Sample Output
```
Enter three integers: 10 25 15

Result: Maximum of (10, 25, 15) = 25
-------------------------------
Enter three integers: 5 5 5

Result: Maximum of (5, 5, 5) = 5
```

---

## Program 2 — Leap Year Checker

### Question
Write a C program to check whether the given year is leap year or not by adding century leap year or non-century leap year in the output (Eg: 2000 is a century leap year, 2024 is a non-century leap year).

### Source Code
```c
#include <stdio.h>

int main() {
    int year;
    printf("Enter a year: ");
    scanf("%d", &year);

    printf("\n--- Leap Year Check ---\n");
    if (year % 400 == 0)
        printf("%d is a Century Leap Year\n", year);
    else if (year % 100 == 0)
        printf("%d is a Century Non-Leap Year\n", year);
    else if (year % 4 == 0)
        printf("%d is a Non-Century Leap Year\n", year);
    else
        printf("%d is Not a Leap Year\n", year);

    printf("Rule: Div by 400 -> leap | Div by 100 -> not | Div by 4 -> leap\n");
    return 0;
}
```

### Sample Output
```
Enter a year: 2000

--- Leap Year Check ---
2000 is a Century Leap Year
Rule: Div by 400 -> leap | Div by 100 -> not | Div by 4 -> leap

Enter a year: 2024

--- Leap Year Check ---
2024 is a Non-Century Leap Year

Enter a year: 1900

--- Leap Year Check ---
1900 is a Century Non-Leap Year

Enter a year: 2023

--- Leap Year Check ---
2023 is Not a Leap Year
```

---

## Program 3 — Character Type Checker
### Question
Write a C program to find whether the entered character is alphabet / digit / special character. If the entered character is an alphabet then say it is vowel or consonant without using built in functions.

### Source Code
```c
#include <stdio.h>

int main() {
    char ch;
    printf("Enter a character: ");
    scanf(" %c", &ch);   /* space before %c skips leftover newline */

    printf("\n=== Character Analysis ===\n");
    printf("Input: '%c'\n", ch);

    if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) {
        printf("Type   : Alphabet\n");
        if (ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U'||
            ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u')
            printf("Sub-type: Vowel\n");
        else
            printf("Sub-type: Consonant\n");
    } else if (ch >= '0' && ch <= '9') {
        printf("Type   : Digit\n");
    } else {
        printf("Type   : Special Character\n");
    }
    printf("==========================\n");
    return 0;
}
```

### Sample Output
```
Enter a character: A

=== Character Analysis ===
Input: 'A'
Type   : Alphabet
Sub-type: Vowel
==========================

Enter a character: b

=== Character Analysis ===
Input: 'b'
Type   : Alphabet
Sub-type: Consonant
==========================

Enter a character: 5

=== Character Analysis ===
Input: '5'
Type   : Digit
==========================

Enter a character: @

=== Character Analysis ===
Input: '@'
Type   : Special Character
==========================
```

---

## Program 4 — ATM Simulation
### Question
Write a C program for simple ATM simulation with operations Check Balance, Deposit, Withdraw, Exit using switch and update balance accordingly.

### Source Code
```c
#include <stdio.h>

int main() {
    int choice, pin, txn = 0;
    float balance = 5000.00f, amount;

    printf("========== ATM Machine ==========\n");
    printf("Enter PIN: ");
    scanf("%d", &pin);

    if (pin != 1234) {
        printf("Incorrect PIN! Access denied.\n");
        return 0;
    }
    printf("PIN accepted. Welcome!\n");

    do {
        printf("\n---------------------------------\n");
        printf("  1. Check Balance\n  2. Deposit\n");
        printf("  3. Withdraw\n  4. Exit\n");
        printf("---------------------------------\n");
        printf("Choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Balance: Rs. %.2f\n", balance);
                break;
            case 2:
                printf("Deposit amount: Rs. ");
                scanf("%f", &amount);
                if (amount > 0) {
                    balance += amount;
                    txn++;
                    printf("Deposited Rs. %.2f | New Balance: Rs. %.2f\n",
                           amount, balance);
                } else printf("Invalid amount.\n");
                break;
            case 3:
                printf("Withdraw amount: Rs. ");
                scanf("%f", &amount);
                if (amount <= 0)           printf("Invalid amount.\n");
                else if (amount > balance) printf("Insufficient funds!\n");
                else {
                    balance -= amount;
                    txn++;
                    printf("Withdrawn Rs. %.2f | Remaining: Rs. %.2f\n",
                           amount, balance);
                }
                break;
            case 4:
                printf("Transactions: %d | Goodbye!\n", txn);
                break;
            default:
                printf("Invalid choice.\n");
        }
    } while (choice != 4);
    return 0;
}
```

### Sample Output
```
========== ATM Machine ==========
Enter PIN: 1234
PIN accepted. Welcome!


  1. Check Balance
  2. Deposit
  3. Withdraw
  4. Exit

Choice: 1
Balance: Rs. 5000.00

Choice: 2
Deposit amount: Rs. 1500
Deposited Rs. 1500.00 | New Balance: Rs. 6500.00

Choice: 3
Withdraw amount: Rs. 2000
Withdrawn Rs. 2000.00 | Remaining: Rs. 4500.00

Choice: 3
Withdraw amount: Rs. 9000
Insufficient funds!

Choice: 4
Transactions: 2 | Goodbye!
```

---

## Program 5 — Menu-Driven Calculator
### Question
Write a C program for menu driven calculator using switch statement.

### Source Code
```c
#include <stdio.h>

int main() {
    int choice;
    float a, b;

    printf("===== Menu Driven Calculator =====\n");
    do {
        printf("\n1.Add  2.Sub  3.Mul  4.Div  5.Mod  6.Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        if (choice >= 1 && choice <= 5) {
            printf("Enter two numbers: ");
            scanf("%f %f", &a, &b);
        }

        switch (choice) {
            case 1: printf("%.2f + %.2f = %.2f\n", a, b, a + b); break;
            case 2: printf("%.2f - %.2f = %.2f\n", a, b, a - b); break;
            case 3: printf("%.2f * %.2f = %.2f\n", a, b, a * b); break;
            case 4:
                if (b != 0) printf("%.2f / %.2f = %.2f\n", a, b, a / b);
                else        printf("Error: Division by zero!\n");
                break;
            case 5:
                if (b != 0) printf("%.0f %% %.0f = %.0f\n", a, b,
                                    (float)((int)a % (int)b));
                else        printf("Error: Modulus by zero!\n");
                break;
            case 6: printf("Calculator closed.\n"); break;
            default: printf("Invalid choice.\n");
        }
    } while (choice != 6);
    return 0;
}
```

### Sample Output
```
===== Menu Driven Calculator =====

1.Add  2.Sub  3.Mul  4.Div  5.Mod  6.Exit
Enter choice: 1
Enter two numbers: 10 20
10.00 + 20.00 = 30.00

Enter choice: 2
Enter two numbers: 30 10
30.00 - 10.00 = 20.00

Enter choice: 3
Enter two numbers: 5 4
5.00 * 4.00 = 20.00

Enter choice: 4
Enter two numbers: 15 3
15.00 / 3.00 = 5.00

Enter choice: 4
Enter two numbers: 10 0
Error: Division by zero!

Enter choice: 5
Enter two numbers: 17 5
17 % 5 = 2

Enter choice: 6
Calculator closed.
```
