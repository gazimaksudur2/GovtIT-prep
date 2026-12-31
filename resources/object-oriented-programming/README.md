# Object-oriented programming

[Core resources](../README.md)

An object combines state and behaviour. The useful design question is who should enforce each rule. A balance rule belongs in the account. The choice of receipt format can be delegated to another object.

The examples use C++17. For a complete block with `main`, save it as `example.cpp` and run `g++ -std=c++17 -Wall -Wextra -pedantic example.cpp -o example && ./example`.

## Study sequence

- [ ] [Classes, abstraction and encapsulation](classes.md) — enforce a rule even when a request fails.
- [ ] [Inheritance, composition and object lifetime](relationships.md) — choose a relationship and trace construction and destruction.
- [ ] [Polymorphism and abstract classes](polymorphism.md) — distinguish overload selection from virtual dispatch.
- [ ] [Trace a withdrawal through a fee policy](policy-trace.md) — distinguish copies from references and test a fee boundary.

## Quick revision

| Prompt | Key idea | Example |
|---|---|---|
| Abstraction | What operation is available? | Withdraw a specified amount |
| Encapsulation | Who can change the state? | Only account operations can change a private balance |
| Inheritance | Can one type stand in for another? | A fixed-fee policy is a fee policy |
| Composition | Who owns a part? | A report owns its header |
| Polymorphism | Which implementation responds? | A fee calculation depends on the actual policy object |

For comparison questions, give a definition, the point of distinction and a small example. For output questions, write the declared type of each expression alongside the actual type of the object it refers to.

## Further reading

Bjarne Stroustrup, *A Tour of C++*, second edition, chapters 4–5, on classes, class hierarchies and essential operations.
