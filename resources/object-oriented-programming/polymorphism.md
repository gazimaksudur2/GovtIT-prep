# Polymorphism and abstract classes

[Object-oriented programming](README.md) · [Core resources](../README.md)

## Essential — identify the selection rule

Polymorphism allows one operation to have several implementations. In C++, first determine which declaration the call selects from the visible overloads. For a virtual call through a base reference or pointer, the actual object then supplies the final override.

| Feature | Overloading | Overriding |
|---|---|---|
| Relationship | Same name with distinct parameter lists in an overload set | A derived class replaces an inherited virtual operation |
| Selection | At compile time using argument types and conversions | At runtime for virtual dispatch |
| Example | `show(int)` and `show(double)` | Derived `fee(int) const` implements base `fee(int) const` |

Return type alone cannot distinguish overloads. A missing `const` on a derived member can prevent overriding. Mark the intended override with `override` so the compiler checks it.

## Worked program — two policies, one caller

Use fictional charges in whole units. One policy always charges 5. The other charges one unit per complete hundred for nonnegative inputs.

```cpp
#include <iostream>

struct FeePolicy {
    virtual int fee(int amount) const = 0;
    virtual ~FeePolicy() = default;
};

struct Fixed : FeePolicy {
    int fee(int) const override { return 5; }
};

struct PerHundred : FeePolicy {
    int fee(int amount) const override { return amount / 100; }
};

void show(int x)    { std::cout << "units " << x << '\n'; }
void show(double x) { std::cout << "decimal " << x << '\n'; }

void quote(const FeePolicy& policy, int amount) {
    show(policy.fee(amount));
}

int main() {
    Fixed a;
    PerHundred b;
    quote(a, 850);
    quote(b, 850);
    show(8.5);
}
```

| Call | Runtime implementation | Overload selected | Output |
|---|---|---|---|
| `quote(a, 850)` | Fixed | `show(int)` | `units 5` |
| `quote(b, 850)` | PerHundred | `show(int)` | `units 8` |
| `show(8.5)` | No virtual call | `show(double)` | `decimal 8.5` |

The declared return type of `fee` is int in both cases. The compiler can therefore choose the integer overload even before knowing which policy object will be supplied.

## Important — interface and abstract class

The declaration ending in `= 0` makes `fee` pure virtual. FeePolicy is abstract and cannot be instantiated. A concrete derived class must supply any remaining pure virtual operations. C++ often represents an interface with an abstract base that exposes operations and a virtual destructor. An abstract class can also provide shared data or implemented methods.

A caller depending on the base interface can accept another policy without editing the calculation in `quote`. Compare this with branching on a type code in every caller. Keep the interface narrow so unrelated operations do not burden every implementation.

**Common trap.** Passing a derived object by value to a concrete base parameter copies only the base portion. This is object slicing. A reference preserves the original object's identity. In this example a by-value FeePolicy parameter would be invalid because the base is abstract.

## Original written practice

**Question 1.** Replace the derived signature with `int fee(int) override`. Will the compiler accept it?

**Model answer.** No. The base member is const-qualified. Restore `const` immediately after the parameter list. Removing `override` alone would leave the pure virtual operation unimplemented.

**Question 2.** Write an additional policy that charges zero for an amount below 1000 and 10 otherwise. Give the outputs for 999 and 1000 when passed to `quote`.

**Model answer.** A strict less-than comparison leaves 1000 in the charged group.

```cpp
struct Threshold : FeePolicy {
    int fee(int amount) const override {
        return amount < 1000 ? 0 : 10;
    }
};
```

The output lines are `units 0` and `units 10`.
