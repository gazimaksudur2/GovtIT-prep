# Inheritance, composition and object lifetime

[Object-oriented programming](README.md) · [Core resources](../README.md)

## Essential — choose a relationship

Public inheritance presents a derived object as an instance of its base type. Check that the derived object can honour the base contract. Composition delegates work to a part owned by the whole. Association simply records a connection.

| Relationship | Question to ask | Example |
|---|---|---|
| Public inheritance | Can it fulfil every promise of the base? | A PDF report can be used wherever a report is expected |
| Composition | Does the whole control the part's lifetime? | A report contains its own header |
| Aggregation | Can the part live independently of the collection? | A team groups employees who can later move teams |
| Association | Does one object know or use another? | An analyst reviews a report |

A loan application has an applicant. Deriving Application from Applicant would allow an application to be passed wherever a person is required. Store an applicant identifier or reference instead.

In single inheritance a derived type has one direct base. Multilevel inheritance forms a chain. Hierarchical inheritance has several types derived from one base. C++ also permits multiple direct bases. Two bases offering the same member name may require explicit qualification.

## Worked trace — initialization and cleanup

```cpp
#include <iostream>

struct Header {
    Header()  { std::cout << "Header "; }
    ~Header() { std::cout << "~Header "; }
};

struct Report {
    Report()          { std::cout << "Report "; }
    virtual ~Report() { std::cout << "~Report "; }
};

struct PdfReport : public Report {
    Header heading;
    PdfReport()  { std::cout << "PDF "; }
    ~PdfReport() override { std::cout << "~PDF "; }
};

int main() {
    {
        PdfReport r;
        std::cout << "Use ";
    }
    std::cout << "Done\n";
}
```

Output is `Report Header PDF Use ~PDF ~Header ~Report Done`.

1. Construct the base Report first. Construct member objects in declaration order. Then execute the derived constructor body.
2. Use the fully formed object.
3. On leaving the inner block, execute the derived destructor body. Destroy members in reverse declaration order, then the base. Only then does the next statement print Done.

A destructor releases resources owned by an object. In C++, tying ownership to an object's lifetime is called **RAII** (Resource Acquisition Is Initialization). For example, a local file stream closes its file during destruction. A base intended for deletion through a base pointer should have a public virtual destructor so the derived cleanup runs.

## Important — copying versus sharing

C++'s ordinary compiler-generated copy operations copy the base and members according to their own copy semantics. A copied integer is independent. Copying a raw pointer copies an address, so both pointers can designate the same storage. If both objects assume exclusive ownership, each might try to release the same memory.

A deep copy duplicates the owned data. A shallow copy preserves a reference to the same underlying data. Prefer value members such as `std::vector<int>` for independently owned lists of integers. Use explicit shared ownership only when sharing is intended.

## Original written practice

**Question.** A base class promises that a withdrawal of any positive amount up to the balance succeeds. A fixed-term product forbids all early withdrawals. Would public inheritance from this base preserve substitutability? Suggest a design.

**Model answer.** No. A client relying on the base promise would see a valid request fail before maturity. Place shared balance information in a component. Expose the withdrawal contract only on types able to satisfy it, or revise the common contract to include a policy decision. This illustrates the Liskov substitution principle.
