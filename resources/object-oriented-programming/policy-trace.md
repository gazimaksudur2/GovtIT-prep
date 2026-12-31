# Trace a withdrawal through a fee policy

[Object-oriented programming](README.md) · [Account invariant](classes.md) · [Virtual dispatch](polymorphism.md)

## Important — separate the two decisions

Reuse the [C exercise batch](../structured-programming/batch-trace.md). Now compare two fictional pricing rules. One waives fees and one charges five whole units per successful request. The account must cover both amount and fee. A rejection changes nothing.

```text
Account ── borrows for one call ──► Policy
                                      △
                                      │ implements
                                ┌─────┴─────┐
                               Free        Flat
```

An account owns its balance. A policy supplies a quote without changing that balance. The caller owns the policies. A reference parameter lets the account use either policy without storing a pointer after the call.

## Worked C++17 program

```cpp
#include <iostream>
#include <stdexcept>

struct Policy {
    virtual int fee(int amount) const = 0;
    virtual ~Policy() = default;
};
struct Free : Policy {
    int fee(int) const override { return 0; }
};
struct Flat : Policy {
    int fee(int) const override { return 5; }
};

class Account {
    int cash;
public:
    explicit Account(int opening) : cash(opening) {
        if (opening < 0) throw std::invalid_argument("opening");
    }
    bool withdraw(int amount, const Policy& p) {
        if (amount <= 0 || amount > cash) return false;
        int charge = p.fee(amount);
        if (charge < 0 || charge > cash - amount) return false;
        cash -= amount + charge;
        return true;
    }
    int available() const { return cash; }
};

void run(Account& a, const Policy& policy) {
    int batch[] = {120, 400, 0, 380};
    for (int amount : batch) {
        bool ok = a.withdraw(amount, policy);
        std::cout << ok << ' ' << a.available() << '\n';
    }
}

int main() {
    Free freePolicy;
    Flat flatPolicy;
    Account a(500), b(500);
    run(a, freePolicy);
    run(b, flatPolicy);
    std::cout << a.available() << ' ' << b.available() << '\n';
}
```

### Predict the output before reading the table

Read the Free column from top to bottom, then the Flat column. Each pair gives the printed decision and remaining balance.

| Amount | Free | Flat | Reason |
|---:|---|---|---|
| 120 | 1 380 | 1 375 | Both accept, only Flat deducts five extra |
| 400 | 0 380 | 0 375 | Both fail before requesting a quote |
| 0 | 0 380 | 0 375 | A zero amount fails the first guard |
| 380 | 1 0 | 0 375 | Only the free account has enough cash |

The last line is `0 375`. The parameter type is always const Policy&, but the actual policy object determines which fee implementation runs. See the [C++ virtual function rules](https://www.cppreference.com/cpp/language/virtual).

**Why check the difference first?** After the first guard, cash − amount is representable and nonnegative. The second guard proves amount + charge ≤ cash before the program evaluates that sum. Adding two unchecked positive integers first could overflow a signed int.

## Original written practice 1 — find a missing test

Does the printed trace prove the fee is included in the affordability check? Supply two independent Flat tests with opening balance 100.

**Model answer.** No. The final Flat request already exceeds 375 before the fee. Request 95 should succeed and leave 0. Request 96 should fail and leave 100 because only four units would remain for a five-unit fee. The latter exposes a missing fee check.

## Original written practice 2 — copy or reference

Replace `Account& a` in run with `Account a`. Predict the output change. Would passing Policy by value work?

**Model answer.** The eight loop lines stay identical because each call changes its local copy throughout the loop. The final line becomes `500 500`. Policy is abstract, so a by-value parameter in the function definition would be invalid.

## Original written practice 3 — add a policy

Charge one unit per complete hundred. Implement only the new class. With 500 units, test independent amounts 495 and 496.

**Model answer.**

```cpp
struct PerHundred : Policy {
    int fee(int amount) const override { return amount / 100; }
};
```

Both fees are 4. Debits of 499 and 500 both fit, leaving 1 and 0 respectively. The caller and withdrawal method need no changes.

**Revision.** Track object identity, check whether the guard reaches the virtual call, then record the return value and stored balance separately.
