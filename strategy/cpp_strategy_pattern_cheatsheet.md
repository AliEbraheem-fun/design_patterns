# C++ Strategy Pattern — Cheatsheet

Encapsulate a family of interchangeable algorithms behind a common interface so the algorithm can be **swapped at runtime** without changing the code that uses it.

---

## 1. The problem

You have a class that needs to perform some operation, but the *exact* algorithm depends on the situation. The naive approach is conditional branching:

```cpp
class Sorter {
public:
    enum Algo { Bubble, Quick, Merge };
    void sort(std::vector<int>& v, Algo a) {
        if (a == Bubble)      { /* bubble sort */ }
        else if (a == Quick)  { /* quick sort */ }
        else if (a == Merge)  { /* merge sort */ }
    }
};
```

Problems:
- Adding a new algorithm forces editing `Sorter`.
- Algorithms are tangled inside one class — can't reuse them elsewhere.
- The class accumulates unrelated code paths and dependencies.
- Open/closed principle violated: the class isn't *closed* to modification.

**Strategy flips this:** make the algorithm a separate object that the class *holds*, not a branch it *contains*.

---

## 2. The canonical structure

Three roles:

- **Strategy** — abstract interface for the algorithm.
- **ConcreteStrategy** — one per algorithm.
- **Context** — the class that uses a strategy. Holds a pointer/reference to one and delegates to it.

```cpp
// Strategy interface
class SortStrategy {
public:
    virtual void sort(std::vector<int>& v) = 0;
    virtual ~SortStrategy() = default;
};

// Concrete strategies
class BubbleSort : public SortStrategy {
public:
    void sort(std::vector<int>& v) override { /* ... */ }
};

class QuickSort : public SortStrategy {
public:
    void sort(std::vector<int>& v) override { /* ... */ }
};

// Context
class Sorter {
    std::unique_ptr<SortStrategy> strat_;
public:
    explicit Sorter(std::unique_ptr<SortStrategy> s) : strat_(std::move(s)) {}
    void setStrategy(std::unique_ptr<SortStrategy> s) { strat_ = std::move(s); }
    void sort(std::vector<int>& v) { strat_->sort(v); }
};
```

**Using it:**
```cpp
Sorter s(std::make_unique<QuickSort>());
std::vector<int> v = {3, 1, 4, 1, 5};
s.sort(v);

s.setStrategy(std::make_unique<BubbleSort>());   // swap algorithm
s.sort(v);
```

To add a new algorithm: write a new `SortStrategy`. **`Sorter` doesn't change.**

---

## 3. The key insight: composition over inheritance

Strategy uses **HAS-A**, not **IS-A**. The context *holds* a strategy; it doesn't *inherit* from one.

Compare with Template Method (inheritance-based alternative):

```cpp
// Template Method — inheritance
class Sorter {
    void sort(std::vector<int>& v) { /* prep */ doSort(v); /* finalize */ }
    virtual void doSort(std::vector<int>& v) = 0;
};
class QuickSorter : public Sorter { void doSort(...) override; };

// Strategy — composition
class Sorter {
    std::unique_ptr<SortStrategy> strat_;
    void sort(std::vector<int>& v) { strat_->sort(v); }
};
```

| | Template Method | Strategy |
|---|---|---|
| Variation point | Subclass overrides hook | Inject a strategy object |
| Coupling | Subclass tied to base | Algorithm independent |
| Swap at runtime? | No (type fixed at construction) | Yes |
| Multiple variation axes | Awkward (multiple inheritance) | Easy (multiple strategy fields) |

**Rule of thumb:** if the variation can change at runtime, use Strategy. If it's fixed per type, Template Method is fine.

---

## 4. Modern C++ alternatives

Classic Strategy works, but modern C++ usually does it lighter.

### 4.1 `std::function` — when the strategy is just a callable

```cpp
class Sorter {
    std::function<void(std::vector<int>&)> strat_;
public:
    explicit Sorter(std::function<void(std::vector<int>&)> s) : strat_(std::move(s)) {}
    void setStrategy(std::function<void(std::vector<int>&)> s) { strat_ = std::move(s); }
    void sort(std::vector<int>& v) { strat_(v); }
};

// Use with lambdas, function pointers, anything callable
Sorter s([](std::vector<int>& v){ std::sort(v.begin(), v.end()); });
s.setStrategy([](std::vector<int>& v){ /* bubble sort */ });
```

No interface, no concrete classes, no inheritance. **Use this when the strategy is one operation.**

Cost: small heap allocation + virtual call inside `std::function`. Usually negligible.

### 4.2 Template parameter — when the strategy is fixed per instance

```cpp
template<typename Strategy>
class Sorter {
    Strategy strat_;
public:
    void sort(std::vector<int>& v) { strat_(v); }
};

struct QuickSort  { void operator()(std::vector<int>& v) const { /* ... */ } };
struct BubbleSort { void operator()(std::vector<int>& v) const { /* ... */ } };

Sorter<QuickSort>  qs;
Sorter<BubbleSort> bs;
```

No virtual dispatch — fully inlined. The catch: **you can't swap at runtime**, and `Sorter<QuickSort>` and `Sorter<BubbleSort>` are different types.

This is how the standard library does it: `std::sort` takes a comparator template parameter, `std::priority_queue` takes a `Compare` and `Container`, `std::unordered_map` takes a `Hash` and `KeyEqual`.

### 4.3 Function pointer — minimal, C-style

```cpp
class Sorter {
    void (*strat_)(std::vector<int>&);
public:
    explicit Sorter(void (*s)(std::vector<int>&)) : strat_(s) {}
    void sort(std::vector<int>& v) { strat_(v); }
};
```

No allocation, no template bloat, no captures. Limited (no state).

### Decision table

| Need | Use |
|------|-----|
| Strategy is stateless and one operation | Function pointer or stateless lambda |
| Strategy is a callable, possibly stateful | `std::function` |
| Strategy fixed per type, max performance | Template parameter |
| Strategy hierarchy is rich, multiple methods | Classic interface + concrete classes |
| Strategy must swap at runtime AND has multiple methods | Classic interface — no shortcut |

---

## 5. Strategy vs related patterns

### Strategy vs State

Both swap an object's behavior by holding a polymorphic field. Difference is intent:

- **Strategy** — the *client* picks the algorithm. Strategies don't know about each other.
- **State** — the *current state* picks the next state. States transition between themselves.

A traffic light is State. A sort algorithm is Strategy.

### Strategy vs Command

- **Command** — encapsulates an *action to perform later* (and often: undo, queue, log).
- **Strategy** — encapsulates an *algorithm to use now*.

Both wrap a callable; they differ in lifecycle and intent.

### Strategy vs Policy

"Policy" is the templates flavor of Strategy — same idea via template parameter instead of virtual dispatch (see §4.2). Andrei Alexandrescu's *Modern C++ Design* popularized "policy-based design."

---

## 6. When to use it

- The class would otherwise have an `if`/`switch` over an enum picking an algorithm.
- Multiple variants of an algorithm exist and the choice belongs to the caller.
- Algorithms have **different runtime/space tradeoffs** and the right choice depends on context (small input → bubble; large → quick).
- You want to **test** each algorithm in isolation.
- You want to keep the context class **closed to modification** but **open to extension**.

## 7. When *not* to use it

- Only one algorithm exists and there's no realistic chance of another. Don't add infrastructure for hypothetical variation.
- The "strategies" are trivially different (a single number, a flag) — just pass the parameter.
- You're not actually going to swap at runtime — just use a template parameter.
- The strategy needs deep access to the context's privates — coupling defeats the point.

---

## 8. Real-world examples

- **`std::sort` / `std::stable_sort`** — the comparator is a strategy (template parameter).
- **`std::priority_queue<T, Container, Compare>`** — `Compare` is a strategy.
- **`std::unique_ptr<T, Deleter>`** — custom deleter is a strategy.
- **`std::shared_ptr<T>`** — also takes a custom deleter (type-erased).
- **Allocators** in standard containers.
- **Compression libraries** — pick gzip / zstd / lz4 at runtime.
- **Graphics renderers** — software vs hardware paths.
- **Game AI** — different "personalities" plug into the same enemy class.
- **Validation rules** — each rule is a strategy applied to a form/payload.
- **Pricing strategies** in commerce systems (regular, sale, member, bulk).

---

## 9. Gotchas

| # | Gotcha | Note |
|---|--------|------|
| 1 | Owning the strategy with a raw pointer | Use `std::unique_ptr` (owned) or reference (non-owning) |
| 2 | Shared mutable state across strategies | Each strategy should be self-contained or take state explicitly |
| 3 | Strategy needs context's data | Pass it as method args, don't reach into the context |
| 4 | Swapping strategies mid-operation | Document whether `setStrategy` is safe during a call |
| 5 | `std::function` heap allocation in hot loop | Use template parameter or a small-buffer-optimized callable |
| 6 | Forgetting `virtual ~SortStrategy() = default;` | Missing virtual dtor with `unique_ptr<Base>` deleting derived = UB |
| 7 | Adding methods to the strategy interface | All concrete strategies must implement them — costly for many strategies |
| 8 | One-method strategies with classic structure | `std::function` is almost always lighter |

---

## 10. Strategy with state — a fuller example

```cpp
class CompressionStrategy {
public:
    virtual std::vector<std::byte> compress(std::span<const std::byte> in) = 0;
    virtual ~CompressionStrategy() = default;
};

class GzipStrategy : public CompressionStrategy {
    int level_;
public:
    explicit GzipStrategy(int level) : level_(level) {}
    std::vector<std::byte> compress(std::span<const std::byte> in) override {
        // compress using gzip at level_
        return {};
    }
};

class ZstdStrategy : public CompressionStrategy {
    int level_;
public:
    explicit ZstdStrategy(int level) : level_(level) {}
    std::vector<std::byte> compress(std::span<const std::byte> in) override {
        // compress using zstd at level_
        return {};
    }
};

class Archiver {
    std::unique_ptr<CompressionStrategy> strat_;
public:
    explicit Archiver(std::unique_ptr<CompressionStrategy> s) : strat_(std::move(s)) {}
    void store(std::string_view name, std::span<const std::byte> data) {
        auto compressed = strat_->compress(data);
        // ... write to disk
    }
};

// usage
Archiver a(std::make_unique<ZstdStrategy>(9));
```

Each strategy carries its own configuration (`level_`). The `Archiver` is oblivious to which compressor it holds.

---

## 11. Minimal "I remember Strategy" snippet

```cpp
// Classic
struct Strategy { virtual void run() = 0; virtual ~Strategy() = default; };
struct A : Strategy { void run() override { /* algorithm A */ } };
struct B : Strategy { void run() override { /* algorithm B */ } };

class Context {
    std::unique_ptr<Strategy> s_;
public:
    void set(std::unique_ptr<Strategy> s) { s_ = std::move(s); }
    void run() { s_->run(); }
};

// Modern equivalent — usually preferred
class Context2 {
    std::function<void()> s_;
public:
    void set(std::function<void()> s) { s_ = std::move(s); }
    void run() { s_(); }
};

// Compile-time equivalent — fastest, no runtime swap
template<typename S>
class Context3 {
    S s_;
public:
    void run() { s_(); }
};
```

**Composition over inheritance. Inject the algorithm; don't branch on it.**
