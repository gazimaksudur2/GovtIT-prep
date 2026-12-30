# Classes, abstraction and encapsulation

[Object-oriented programming](README.md) · [Core resources](../README.md)

## Essential — turn a rule into a class

A **class** defines a type with data members and operations. An **object** is an instance with its own identity and state. Two accounts can have the same balance and still represent distinct accounts.

Suppose a classroom account starts with a nonnegative balance in whole units. Withdrawals must be positive and may consume the entire balance. Rejected requests must leave the balance unchanged. These are invented exercise rules.

- **Abstraction** exposes a small set of meaningful operations. The caller can request a withdrawal without knowing how the balance is represented.
- **Encapsulation** bundles data with the operations that protect it. Private data prevents ordinary client code from bypassing validation.
- An **invariant** is a condition that must hold after construction and after each public operation. Here it is `balance >= 0`.

## Worked program — protect the invariant

```cpp
#include <iostream>
#include <stdexcept>

class Account {
    int balance;
public:
    explicit Account(int opening) : balance(opening) {
        if (opening < 0) throw std::invalid_argument("negative opening");
    }

    bool withdraw(int amount) {
        if (amount <= 0 || amount > balance) return false;
        balance -= amount;
        return true;
    }

    int available() const { return balance; }
};

int main() {
    Account a(500);
    Account b(500);
    for (int amount : {120, 400, 0, 380}) {
        bool ok = a.withdraw(amount);
        std::cout << ok << ' ' << a.available() << '\n';
    }
    std::cout << b.available() << '\n';
}
```

| Request | Balance before | Decision | Output line |
|---|---|---|---|
| 120 | 500 | Accept | `1 380` |
| 400 | 380 | Insufficient funds | `0 380` |
| 0 | 380 | Invalid amount | `0 380` |
| 380 | 380 | Accept exact balance | `1 0` |

The final line is `500` because b is a different object. A failed constructor throws before an invalid object becomes available. On success the guard ensures that subtracting amount leaves a nonnegative result. Both failure paths return before assignment.

## Important — read a class declaration

A constructor initializes an instance. It has the class name and no return type. The initializer list constructs members before the body runs. The `explicit` keyword here prevents an integer from being implicitly converted to an account. A `const` member function can read ordinary state without changing it.

| Access in C++ | Class itself | Derived class through its own instance | Unrelated caller |
|---|---|---|---|
| public | Yes | Yes | Yes |
| protected | Yes | Yes | No |
| private | Yes | No direct access | No direct access |

This table assumes public inheritance and no friendship. A non-static member belongs to each instance. A static data member is shared across the class. Making the balance static would incorrectly let one account's withdrawal change the amount seen by all accounts.

## Original written practice

**Question 1.** A programmer replaces `withdraw` with a public `setBalance(int)` that accepts any value. Does the private field alone protect the rule?

**Model answer.** No. A caller can pass −1 to the setter. Keep the field private, validate the opening value and expose operations that preserve the invariant on both success and failure.

**Question 2.** Design two tests that distinguish `amount > balance` from `amount >= balance` in the rejection condition and check that rejection leaves state intact.

**Model answer.** Start each test at 500. Withdrawing 500 must succeed and leave zero, exposing the erroneous equality check. Withdrawing 501 must fail and leave 500. Assert both the result and the balance.
