# Modular design, cohesion, coupling and UML

[Software engineering](README.md) · [Core resources](../README.md)

## Essential — assign one clear responsibility

**Cohesion** describes how closely the work inside a module belongs together. **Coupling** describes dependency between modules. Aim for high cohesion and low coupling so a change has a limited effect.

A single function that parses a request, changes an account balance, formats a receipt and prints it must change for unrelated reasons. Separate those responsibilities.

| Part | Responsibility | Dependency |
|---|---|---|
| Teller screen | Collect input and show the result | Withdrawal service |
| Withdrawal service | Coordinate lookup and request processing | Account and account store |
| Account | Enforce the balance invariant | Its own state |
| Account store | Load and persist account data | Storage mechanism |

Passing only the needed account ID to a lookup method limits data coupling. Sharing a writable global record creates common coupling. Passing flags to dictate another module's internal branches creates control coupling. Reaching into another module's private representation creates content coupling.

Functional cohesion means the parts cooperate toward one purpose. Grouping unrelated functions merely because they run at start-up is temporal cohesion. A module of arbitrary unrelated helpers has coincidental cohesion.

## Important — read and draw UML

A use case diagram shows actors and their goals. A class diagram shows static structure. A sequence diagram shows messages over time. An activity diagram shows workflow, decisions and parallel paths. A state machine follows one object's states and transitions.

**Class diagram in compact text form.** The symbols + and − indicate public and private visibility. Multiplicity is read at the opposite end of an association.

```text
+-------------------+          +-------------------------+
| Customer          | 1   0..* | Account                 |
| - customerId: int |----------| - balance: int          |
+-------------------+          | + withdraw(int): bool   |
                               | + available(): int      |
                               +-------------------------+
```

Here each customer can have zero or more accounts and each account has one owner. This simplifying assumption excludes joint ownership. To allow joint accounts change the multiplicity at the Customer end to 1..*. In a drawn UML diagram, generalization uses a hollow triangle pointing to the parent. Composition uses a filled diamond at the whole. See [object relationships](../object-oriented-programming/relationships.md).

**Sequence diagram in text form.** Read downwards. These messages implement [F1 and F2](requirements.md). Assume successful storage operations for this exercise.

```text
Teller  -> Service   : submit(id, amount)
Service -> Store     : load(id)
Store   --> Service  : account
Service -> Account   : withdraw(amount)
Account --> Service  : accepted
alt accepted
    Service -> Store : save(account)
    Store --> Service: saved
    Service --> Teller: success, new balance
else rejected
    Service --> Teller: rejection, unchanged balance
end
```

The service saves only after acceptance. A confirmation before successful storage could report a change that was never recorded. A fuller specification needs a separate path for storage failure.

## Worked redesign — choose a pattern

A new requirement introduces several charge calculations. Scattering a conditional over every screen would duplicate rules. Define a small fee interface, give each rule a separate implementation and supply the chosen one to the service. This is the **Strategy** pattern. The service can switch behaviour by changing its collaborator. The [fee policy program](../object-oriented-programming/polymorphism.md) shows the call.

A **Factory** handles creation or selection of an appropriate object. An **Observer** receives notifications when a subject changes. State the actual problem before naming a pattern.

## Original written practice

**Question.** A report generator reads a global language setting and changes the withdrawal limit when printing a receipt. Identify two problems and propose a redesign.

**Model answer.** Reading a shared global setting makes formatting depend on hidden state. Changing a withdrawal limit mixes policy enforcement with presentation, lowering cohesion. Pass a language preference to the formatter and keep limit changes in a dedicated policy operation. Test that formatting a receipt leaves the account unchanged.
