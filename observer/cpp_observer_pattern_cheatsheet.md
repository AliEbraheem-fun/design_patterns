# C++ Observer Pattern — Cheatsheet

Define a **one-to-many** dependency: when a *subject* changes, all registered *observers* are notified automatically — without the subject knowing concrete observer types. The foundation of every event system, signal/slot library, MVC framework, and reactive UI.

---

## 1. The problem

A value or an entity changes, and *N* other parts of the system need to react. The naive approach hard-codes the reactions:

```cpp
class Temperature {
    double value_ = 0;
public:
    void set(double v) {
        value_ = v;
        logger.log(v);           // ← knows about Logger
        display.refresh(v);      // ← knows about Display
        alarm.checkThreshold(v); // ← knows about Alarm
    }
};
```

Problems:
- `Temperature` is **coupled** to every consumer.
- Adding a new consumer means editing `Temperature`.
- Can't reuse `Temperature` in a different app — it drags `Logger`, `Display`, etc. with it.
- Can't easily unit-test `Temperature` in isolation.

**Observer flips this:** the subject keeps a list of *interested* observers (any object implementing a known interface) and notifies them generically. The subject doesn't know who or what they are.

---

## 2. The pattern in 15 lines — strip it down to the core

Forget interfaces, lifetimes, and threading for a moment. The whole idea of Observer is just: *a subject holds a list of callbacks and calls them all.*

```cpp
#include <functional>
#include <iostream>
#include <vector>

class Bell {
    std::vector<std::function<void()>> listeners_;
public:
    void onRing(std::function<void()> fn) { listeners_.push_back(std::move(fn)); }
    void ring()                           { for (auto& f : listeners_) f(); }
};

int main() {
    Bell bell;
    bell.onRing([]{ std::cout << "Cat looked up\n"; });
    bell.onRing([]{ std::cout << "Dog ran over\n";  });
    bell.onRing([]{ std::cout << "Door opened\n";   });

    bell.ring();
    // Cat looked up
    // Dog ran over
    // Door opened
}
```

**That's the whole pattern.** Three observers reacted to one event. `Bell` has zero knowledge of cats, dogs, or doors — it just calls everyone on its list.

Everything else in this cheatsheet is *engineering* on top of this idea:
- A formal `Observer` interface (§3) instead of raw lambdas — when observers are rich, named objects.
- Passing data along with the event (§4) — push vs pull.
- Handling **unsubscription** safely (§5) — what if the cat dies before the bell?
- Surviving **re-entry** (§6) — what if "Dog ran over" causes another listener to detach?
- Thread safety (§13) — what if `ring()` and `onRing()` happen from different threads?

Read on with that mental model: the rest is just plugging holes in this minimal version.

---

## 3. The canonical structure

Two roles:

- **Subject** (a.k.a. **Observable**, **Publisher**) — maintains a list of observers; calls `notify` on changes.
- **Observer** (a.k.a. **Listener**, **Subscriber**) — has a callback method invoked by the subject.

```cpp
class Observer {
public:
    virtual void onUpdate(double newValue) = 0;
    virtual ~Observer() = default;
};

class Temperature {
    double value_ = 0;
    std::vector<Observer*> observers_;
public:
    void attach(Observer* o) { observers_.push_back(o); }
    void detach(Observer* o) {
        observers_.erase(std::remove(observers_.begin(), observers_.end(), o),
                         observers_.end());
    }
    void set(double v) {
        value_ = v;
        for (auto* o : observers_) o->onUpdate(v);   // notify
    }
};

class Display : public Observer {
public:
    void onUpdate(double v) override { std::cout << "Display: " << v << '\n'; }
};

class Alarm : public Observer {
public:
    void onUpdate(double v) override {
        if (v > 100) std::cout << "Alarm!\n";
    }
};
```

**Using it:**
```cpp
Temperature t;
Display d;
Alarm a;
t.attach(&d);
t.attach(&a);
t.set(42);    // Display: 42
t.set(120);   // Display: 120, Alarm!
```

To add a new reaction: write a new `Observer`. **`Temperature` doesn't change.**

> This naive version has a serious lifetime bug — see §4. Real code does not look like this.

---

## 4. Push vs pull

When the subject notifies, how much data should it send?

**Push** — subject sends the new state in the call:
```cpp
class Observer { public: virtual void onUpdate(double newValue) = 0; };
```
Simple, but the interface is rigid: changing what to push forces every observer to update.

**Pull** — subject sends only "something changed"; observer queries:
```cpp
class Observer { public: virtual void onUpdate(Subject& s) = 0; };
// inside onUpdate: double v = s.getValue();
```
Flexible, but observers become coupled to the subject's interface.

**Hybrid (most common in practice)** — pass an event object describing what changed:
```cpp
struct TempEvent { double oldValue; double newValue; };
class Observer { public: virtual void onUpdate(const TempEvent&) = 0; };
```

---

## 5. The killer problem: observer lifetime

The naive `std::vector<Observer*>` design has a fatal bug. What happens here?

```cpp
{
    Display d;
    t.attach(&d);
}                  // d destroyed, but t still has the pointer
t.set(42);         // calls into a destroyed object — UB
```

This is the bug Observer is famous for. **Solutions, roughly in order of preference:**

### 4.1 RAII subscription token

Observer's *destructor* unsubscribes. Subscription returns an owning handle.

```cpp
class Subject;

class Subscription {
    Subject* s_ = nullptr;
    size_t id_ = 0;
public:
    Subscription() = default;
    Subscription(Subject* s, size_t id) : s_(s), id_(id) {}
    Subscription(const Subscription&) = delete;
    Subscription(Subscription&& o) noexcept : s_(o.s_), id_(o.id_) { o.s_ = nullptr; }
    Subscription& operator=(Subscription&& o) noexcept {
        if (this != &o) { reset(); s_ = o.s_; id_ = o.id_; o.s_ = nullptr; }
        return *this;
    }
    ~Subscription() { reset(); }
    void reset();  // detaches via s_->detach(id_); see below
};

class Subject {
    std::unordered_map<size_t, std::function<void(double)>> obs_;
    size_t next_ = 0;
public:
    [[nodiscard]] Subscription subscribe(std::function<void(double)> fn) {
        auto id = next_++;
        obs_.emplace(id, std::move(fn));
        return {this, id};
    }
    void detach(size_t id) { obs_.erase(id); }
    void notify(double v) { for (auto& [_, fn] : obs_) fn(v); }
};

void Subscription::reset() {
    if (s_) { s_->detach(id_); s_ = nullptr; }
}
```

Usage:
```cpp
Subject s;
{
    auto sub = s.subscribe([](double v){ std::cout << v << '\n'; });
    s.notify(42);
}   // sub destroyed → automatically detaches
s.notify(43);  // no observers
```

**This is the modern C++ idiom.** No raw pointers, lifetime is automatic, no leaks if the observer dies first.

### 4.2 `std::weak_ptr` observers

Observers are managed by `shared_ptr`; subject holds `weak_ptr`. On notification, lock each weak_ptr and drop expired ones.

```cpp
class Subject {
    std::vector<std::weak_ptr<Observer>> obs_;
public:
    void attach(std::shared_ptr<Observer> o) { obs_.push_back(o); }
    void notify(double v) {
        std::erase_if(obs_, [](auto& w){ return w.expired(); });   // C++20
        for (auto& w : obs_)
            if (auto o = w.lock()) o->onUpdate(v);
    }
};
```

Good when observers are already managed by `shared_ptr`. Avoids dangling pointers, but every notify pays for `lock()` and cleanup.

### 4.3 Self-detaching observer base class

Observer holds a back-pointer to the subject and detaches in its destructor.

```cpp
class Observer {
protected:
    Subject* s_ = nullptr;
public:
    explicit Observer(Subject& s) : s_(&s) { s_->attach(this); }
    virtual ~Observer() { if (s_) s_->detach(this); }
    Observer(const Observer&) = delete;
    Observer& operator=(const Observer&) = delete;
    virtual void onUpdate(double) = 0;
};
```

Simple — but only works if every observer derives from this base, and copying is forbidden.

---

## 6. The other killer problem: iterator invalidation during notify

What if an observer *unsubscribes itself* (or another observer) while you're iterating? Or what if `notify` adds a new observer? Standard `vector::erase` invalidates iterators.

```cpp
void notify(double v) {
    for (auto* o : observers_) o->onUpdate(v);
    // if onUpdate called detach(), observers_ is now mutated — UB
}
```

**Fixes:**

1. **Copy the list before iterating:**
   ```cpp
   auto snapshot = observers_;
   for (auto* o : snapshot) o->onUpdate(v);
   ```
   Simple, copies on every notify.

2. **Mark deletions, sweep after:**
   ```cpp
   notifying_ = true;
   for (auto* o : observers_) if (o) o->onUpdate(v);
   notifying_ = false;
   sweepNulls();
   ```
   In `detach`, set the slot to `nullptr` if `notifying_`, otherwise erase normally.

3. **Defer all mutations** to a pending queue, applied at the end of `notify`.

This problem is the reason real signal libraries (Boost.Signals2, sigc++, Qt's signals/slots) exist and are non-trivial.

---

## 7. Modern C++ alternative — `std::function` callbacks

If the observer is "just react to this event," skip the class hierarchy entirely. Subjects hold `std::function`s; subscribers pass lambdas.

```cpp
class Temperature {
    double v_ = 0;
    std::unordered_map<size_t, std::function<void(double)>> cbs_;
    size_t next_id_ = 0;
public:
    size_t subscribe(std::function<void(double)> fn) {
        auto id = next_id_++;
        cbs_.emplace(id, std::move(fn));
        return id;
    }
    void unsubscribe(size_t id) { cbs_.erase(id); }
    void set(double v) { v_ = v; for (auto& [_, fn] : cbs_) fn(v); }
};

Temperature t;
auto id = t.subscribe([](double v){ std::cout << v << '\n'; });
t.set(42);
t.unsubscribe(id);
```

Combine with the RAII token from §4.1 for the modern idiom.

**Use this when** observers are stateless reactions or short lambdas. The class hierarchy is worth it only when observers are rich objects with their own identity.

---

## 8. Observer vs related patterns

| Pattern | Distinguishing intent |
|---|---|
| **Observer** | One-to-many push notification of a state change. Subject knows the list. |
| **Mediator** | Many-to-many; a hub coordinates peers so they don't reference each other. |
| **Publisher-Subscriber (Pub/Sub)** | Like Observer but decoupled via a broker/channel — subscribers don't know publishers, publishers don't know subscribers. Often async, often cross-process. |
| **Event bus / Event aggregator** | Pub/Sub in-process: a central registry routes typed events. |
| **Reactive (Rx) / Streams** | Observer + composable transformations (`map`, `filter`, `merge`) on streams of events. |
| **Signals/Slots** | Concrete implementation of Observer (Qt, Boost.Signals2) with strong support for connection management. |

---

## 9. When to use it

- A value or entity changes and an open-ended set of unrelated components needs to react.
- You want to **decouple** producers from consumers.
- MVC / MVVM — model notifies views.
- UI events — buttons, sliders, focus changes.
- Async pipelines — completion callbacks.
- Game engines — entities reacting to other entities' state changes.

## 10. When *not* to use it

- One producer, one consumer → just call directly.
- Notifications happen extremely often in a hot loop → cost of the indirection adds up; consider polling or a simpler scheme.
- Ordering matters and several observers depend on each other → use a coordinator (Mediator) instead.
- Notifications cross process boundaries → use a real Pub/Sub broker (Kafka, MQTT, Redis), not in-process Observer.

---

## 11. Real-world examples

- **Qt's signals & slots** — Observer with a meta-object protocol.
- **Boost.Signals2** — thread-safe Observer library.
- **Java's `Observable`/`Observer`** (deprecated, but historic).
- **JavaScript `addEventListener`** — DOM events.
- **Node.js `EventEmitter`** — `.on('event', cb)`.
- **`std::experimental::observer_ptr`** — non-owning pointer (different concept, same vocabulary).
- **C# events / delegates**, Rust's `Observable` crates, RxJava, RxJS, Reactor.
- **GUI frameworks** — every change-tracking widget binding.
- **`std::async` / `std::future::then`** (proposed) — chained completion observers.
- **Game engines** — Unity's `UnityEvent`, Unreal's delegates.

---

## 12. Gotchas

| # | Gotcha | Note |
|---|--------|------|
| 1 | Observer outlives subject → fine; subject outlives observer → **dangling pointer** | Use RAII token, `weak_ptr`, or self-detach |
| 2 | Observer unsubscribes itself during `notify` | Iterate a copy, or mark-and-sweep |
| 3 | Observer subscribes another observer during `notify` | Same fix |
| 4 | Re-entrant `notify` (observer triggers another change) | Document policy: re-entry allowed? queue events? |
| 5 | Order of notification matters | Observer doesn't guarantee order — if you need it, use a priority list or a Mediator |
| 6 | Observer throws | Decide: swallow, log, propagate, halt remaining observers? Be consistent. |
| 7 | Tight loop notifies, observers don't care | Add change-detection: only notify if value actually changed |
| 8 | Subject called from multiple threads | Need a mutex around the observer list; consider Boost.Signals2 |
| 9 | Slow observer blocks the subject | Async dispatch — post to a queue, observers process on their own thread |
| 10 | Memory: subject holds `shared_ptr<Observer>` and observer holds `shared_ptr<Subject>` | Cycle → leak. One side must be `weak_ptr`. |
| 11 | `std::function` heap-allocates for large captures | Keep captures small or use small-buffer-optimized callable |
| 12 | Forgetting `virtual ~Observer() = default;` | UB on delete through base pointer |

---

## 13. Thread safety

A few patterns for multithreaded Observer:

- **Lock the list during attach/detach/notify.** Simple but `notify` holds the lock while user code runs — deadlock risk.
- **Copy the list under the lock, then notify outside.** Safe, observers can re-enter.
- **Reader-writer lock.** Notifies share, attaches are exclusive.
- **Lock-free RCU-style.** Hard to get right; use a library.
- **Async dispatch.** Subject pushes to a queue; observer thread drains it. Decouples timing too.

If you genuinely need thread-safe Observer, **use Boost.Signals2** — don't reinvent it.

---

## 14. Minimal "I remember Observer" snippet — modern idiom

```cpp
#include <functional>
#include <unordered_map>

class Subject {
    std::unordered_map<size_t, std::function<void(int)>> cbs_;
    size_t next_id_ = 0;
public:
    struct Token {
        Subject* s = nullptr; size_t id = 0;
        Token() = default;
        Token(Subject* s_, size_t id_) : s(s_), id(id_) {}
        Token(const Token&) = delete;
        Token(Token&& o) noexcept : s(o.s), id(o.id) { o.s = nullptr; }
        Token& operator=(Token&& o) noexcept {
            if (this != &o) { reset(); s = o.s; id = o.id; o.s = nullptr; }
            return *this;
        }
        ~Token() { reset(); }
        void reset() { if (s) s->cbs_.erase(id); s = nullptr; }
    };

    [[nodiscard]] Token subscribe(std::function<void(int)> fn) {
        auto id = next_id_++;
        cbs_.emplace(id, std::move(fn));
        return {this, id};
    }
    void notify(int v) {
        auto snapshot = cbs_;                       // safe re-entry
        for (auto& [_, fn] : snapshot) fn(v);
    }
};

// usage
Subject s;
{
    auto sub = s.subscribe([](int v){ std::cout << v << '\n'; });
    s.notify(42);
}                  // sub goes out of scope → automatically unsubscribes
s.notify(43);      // no observers
```

**Three things to remember:** the subject doesn't know who's listening, **lifetime is the hard part** (use RAII tokens or `weak_ptr`), and iterate a **snapshot** of the observer list to survive re-entry.
