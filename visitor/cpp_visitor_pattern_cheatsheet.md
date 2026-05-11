# C++ Visitor Pattern — Cheatsheet

A way to add new operations to a class hierarchy **without modifying the classes**. Built on a trick called **double dispatch**.

---

## 1. The problem

Given a hierarchy:

```cpp
class Shape { /* ... */ };
class Circle : public Shape { /* ... */ };
class Square : public Shape { /* ... */ };
```

The naive way to add operations is to put them in the base class:

```cpp
class Shape {
    virtual double area() = 0;
    virtual void render() = 0;
    virtual std::string toJSON() = 0;
    // grows forever
};
```

Problems:
- `Shape` accumulates unrelated concerns (rendering, JSON, …).
- Every new operation forces edits in every subclass.
- Operations are scattered — "how do we render all shapes?" requires reading every subclass.
- Hierarchy gets coupled to rendering libs, JSON libs, etc.

**Visitor flips this:** keep operations *outside* the hierarchy, in their own classes.

---

## 2. The canonical structure

Two parallel hierarchies: **visitable** (data) and **visitor** (operations).

### Visitable side

```cpp
class ShapeVisitor;   // forward-declared

class Shape {
public:
    virtual void accept(ShapeVisitor& v) = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
public:
    double radius;
    void accept(ShapeVisitor& v) override;   // defined below
};

class Square : public Shape {
public:
    double side;
    void accept(ShapeVisitor& v) override;
};
```

### Visitor side

```cpp
class ShapeVisitor {
public:
    virtual void visit(Circle& c) = 0;
    virtual void visit(Square& s) = 0;
    virtual ~ShapeVisitor() = default;
};

// definitions of accept (need the visitor type complete)
void Circle::accept(ShapeVisitor& v) { v.visit(*this); }
void Square::accept(ShapeVisitor& v) { v.visit(*this); }
```

### A concrete visitor

```cpp
class AreaVisitor : public ShapeVisitor {
public:
    double total = 0;
    void visit(Circle& c) override { total += 3.14159 * c.radius * c.radius; }
    void visit(Square& s) override { total += s.side * s.side; }
};
```

### Using it

```cpp
std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>());
shapes.push_back(std::make_unique<Square>());

AreaVisitor a;
for (auto& s : shapes) s->accept(a);
std::cout << "Total area: " << a.total << '\n';
```

To add a new operation: write a new visitor. **Shape classes don't change.**

---

## 3. Double dispatch — the clever bit

C++ virtual calls dispatch on **one** type: `this`. Visitor combines two single dispatches to dispatch on **two** types (the shape *and* the operation).

When you call `shape->accept(visitor)`:

1. **First dispatch (virtual)** — `accept` runs based on the runtime type of `shape`. Inside, we know we're in `Circle::accept` or `Square::accept`.
2. **Second dispatch (overload resolution)** — inside the override, `*this` has a *static* concrete type (`Circle` or `Square`), so the compiler picks `visit(Circle&)` or `visit(Square&)` directly.

End result: the right `visit` overload runs for the right concrete shape. That's double dispatch.

```
shape->accept(v)        ── virtual dispatch on shape's runtime type
   └─ v.visit(*this)    ── overload resolution on *this's static type
                           (which is the concrete shape inside that override)
```

---

## 4. The expression problem

|                  | Add a new type           | Add a new operation       |
|------------------|--------------------------|---------------------------|
| Methods on classes | Easy (write the class) | Hard (edit every class)   |
| Visitor pattern  | Hard (edit every visitor) | Easy (write a visitor)    |

**Use Visitor when operations change more often than types.** Avoid it if your hierarchy is unstable.

---

## 5. Returning values

The base pattern's `visit` returns `void`. Three idioms for returning values:

**(a) Store in the visitor:**
```cpp
class AreaVisitor : public ShapeVisitor {
    double result_ = 0;
public:
    double compute(Shape& s) { s.accept(*this); return result_; }
    void visit(Circle& c) override { result_ = 3.14159 * c.radius * c.radius; }
    void visit(Square& s) override { result_ = s.side * s.side; }
};
```

**(b) Templated visitor base** (returns a typed value via CRTP-ish setup) — verbose, see "Modern C++ Design" or fold into `std::any`.

**(c) Skip the pattern, use `std::visit` over `std::variant`** — see §7.

---

## 6. Variations

### Acyclic Visitor

Classic Visitor has a cycle: `Shape` → `ShapeVisitor` → all concrete shapes. Adding a new shape forces every visitor to update.

Acyclic Visitor breaks the cycle with `dynamic_cast`: each visitor only declares interest in the shapes it cares about. More flexible, slower (RTTI on every call), and you lose the compile-time guarantee that every shape is handled.

### Hierarchical Visitors

Useful for trees/ASTs. Visitor calls `accept` on children inside `visit`, optionally before/after work — pre-order vs post-order traversal.

```cpp
void visit(BinaryOp& n) override {
    n.lhs->accept(*this);   // visit left
    n.rhs->accept(*this);   // visit right
    /* combine */
}
```

---

## 7. Modern C++ alternative — `std::variant` + `std::visit`

If the type set is **closed** (known at compile time), C++17 makes Visitor mostly unnecessary:

```cpp
#include <variant>

struct Circle   { double radius; };
struct Square   { double side; };
struct Triangle { double base, height; };

using Shape = std::variant<Circle, Square, Triangle>;

// helper: combine lambdas into one overload set
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;   // C++17 CTAD

double area(const Shape& s) {
    return std::visit(overloaded{
        [](const Circle& c)   { return 3.14159 * c.radius * c.radius; },
        [](const Square& s)   { return s.side * s.side; },
        [](const Triangle& t) { return 0.5 * t.base * t.height; },
    }, s);
}
```

Trade-offs vs classic Visitor:

| | Classic Visitor | `std::variant` + `std::visit` |
|---|---|---|
| Type set | Open (runtime polymorphism) | Closed (compile-time) |
| Boilerplate | High (`accept`, parallel hierarchy) | Low (one `using` + lambdas) |
| Adding a type | Edit every visitor | Edit the `variant` and every call site |
| Performance | Virtual dispatch | Jump table / function pointer (often faster) |
| Heap allocation | Usually (via `unique_ptr<Shape>`) | None — values stored in-place |

**Default to `variant` + `visit` for closed sets.** Reach for classic Visitor when the hierarchy is genuinely open (plugins, runtime-loaded types).

---

## 8. When to use it

- Hierarchy is **stable** but operations keep being added.
- Operations **span multiple types** and you want them grouped (e.g. a single "PrettyPrint" visitor over all AST nodes).
- AST traversal — compilers, interpreters, linters.
- Operations need **state** — a visitor can carry counters, output buffers, accumulators across visits.

## 9. When *not* to use it

- Hierarchy is unstable — every new type forces edits in every visitor.
- Only one or two operations — boilerplate isn't worth it.
- Type set is closed and operations are simple — use `std::variant`.
- You'd need to break encapsulation — visitors only see public state.

---

## 10. Real-world examples

- Clang's AST visitor (`clang::RecursiveASTVisitor`).
- GCC's tree walks.
- `javac`'s `TreeVisitor`.
- Linters / static analyzers (each rule is a visitor over an AST).
- DOMs — XML/HTML/JSON tree walks.
- Scene graphs in graphics (render visitor, collision visitor, bounding-box visitor).
- `std::visit` itself.

---

## 11. Gotchas

| # | Gotcha | Note |
|---|--------|------|
| 1 | Forgetting `accept` in a new derived class | Compiler won't catch it if the base has a default — make `Shape::accept` pure |
| 2 | Forward-declaration order | `Shape` needs `ShapeVisitor` declared; visitor needs all concrete shapes. Declare visitor base, define `accept`s after the visitor's full declaration |
| 3 | Adding a shape forces every visitor to add a `visit(NewShape&)` overload | This is the cost of compile-time exhaustiveness |
| 4 | `void visit(Shape&)` overload silently catches a missing override | Don't add a generic fallback unless you really mean to |
| 5 | Visitors can only see **public** members | Add `friend class XxxVisitor` if needed, but that re-couples the types |
| 6 | Returning values is awkward | Use a member variable in the visitor, or switch to `std::variant` |
| 7 | Cycle: changing `Shape` rebuilds everything that includes `ShapeVisitor`, and vice versa | Acyclic Visitor breaks this at the cost of `dynamic_cast` |
| 8 | `accept` should usually be `non-const` and `const` overloads | Decide whether the visitor mutates the visited object |

---

## 12. Minimal "I remember the Visitor pattern" snippet

```cpp
class V;                              // visitor forward decl

struct Shape          { virtual void accept(V&) = 0; virtual ~Shape() = default; };
struct Circle : Shape { double r; void accept(V&) override; };
struct Square : Shape { double s; void accept(V&) override; };

struct V {
    virtual void visit(Circle&) = 0;
    virtual void visit(Square&) = 0;
    virtual ~V() = default;
};

void Circle::accept(V& v) { v.visit(*this); }
void Square::accept(V& v) { v.visit(*this); }

struct Area : V {
    double total = 0;
    void visit(Circle& c) override { total += 3.14159 * c.r * c.r; }
    void visit(Square& s) override { total += s.s * s.s; }
};
```

Two virtual hierarchies, `accept` does double dispatch, visitors carry state.
