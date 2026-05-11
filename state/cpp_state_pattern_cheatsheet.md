# C++ State Pattern — Cheatsheet

Let an object alter its behavior when its **internal state** changes — by delegating state-dependent operations to a separate state object, and swapping that object on transition. The object appears to change class.

---

## 1. The problem

An object has different behavior in different states, and the naive way is one big switch:

```cpp
class MediaPlayer {
    enum State { Stopped, Playing, Paused };
    State s_ = Stopped;
public:
    void play() {
        switch (s_) {
            case Stopped:  /* load + start */ s_ = Playing; break;
            case Playing:  /* nothing */                    break;
            case Paused:   /* resume */      s_ = Playing; break;
        }
    }
    void pause() {
        switch (s_) {
            case Stopped:  /* error */                       break;
            case Playing:  /* freeze */     s_ = Paused;     break;
            case Paused:   /* nothing */                     break;
        }
    }
    void stop() { /* ... */ }
};
```

Problems:
- Every method becomes a switch over the same enum.
- Transition logic is **scattered** across methods — you can't easily see "what happens in Playing?"
- Adding a new state forces edits in every method.
- Forgetting a case is a silent bug.
- The class accumulates all state-specific code in one place.

**State flips this:** make each state a separate class. The context delegates to the current state. Transitions happen by replacing the state object.

---

## 2. The canonical structure

Three roles:

- **State** — abstract interface declaring the state-dependent operations.
- **ConcreteState** — one class per state. Implements behavior and decides the next state.
- **Context** — the object that has a state. Holds a pointer to a `State` and delegates to it.

```cpp
class MediaPlayer;   // forward decl

class State {
public:
    virtual void play (MediaPlayer&) = 0;
    virtual void pause(MediaPlayer&) = 0;
    virtual void stop (MediaPlayer&) = 0;
    virtual ~State() = default;
};

class MediaPlayer {
    std::unique_ptr<State> state_;
public:
    explicit MediaPlayer(std::unique_ptr<State> s) : state_(std::move(s)) {}

    void setState(std::unique_ptr<State> s) { state_ = std::move(s); }

    void play()  { state_->play (*this); }
    void pause() { state_->pause(*this); }
    void stop()  { state_->stop (*this); }
};
```

Each concrete state implements the operations and triggers the next transition by calling `setState` on the context:

```cpp
class StoppedState;  // forward decls for transitions
class PlayingState;
class PausedState;

class StoppedState : public State {
public:
    void play (MediaPlayer& p) override;       // → Playing
    void pause(MediaPlayer&)   override { /* no-op or error */ }
    void stop (MediaPlayer&)   override { /* already stopped */ }
};

class PlayingState : public State {
public:
    void play (MediaPlayer&)   override { /* already playing */ }
    void pause(MediaPlayer& p) override;       // → Paused
    void stop (MediaPlayer& p) override;       // → Stopped
};

class PausedState : public State {
public:
    void play (MediaPlayer& p) override;       // → Playing (resume)
    void pause(MediaPlayer&)   override { /* already paused */ }
    void stop (MediaPlayer& p) override;       // → Stopped
};

void StoppedState::play(MediaPlayer& p) { /* load */ p.setState(std::make_unique<PlayingState>()); }
void PlayingState::pause(MediaPlayer& p){ /* freeze */ p.setState(std::make_unique<PausedState>()); }
void PlayingState::stop (MediaPlayer& p){ /* halt   */ p.setState(std::make_unique<StoppedState>()); }
void PausedState::play  (MediaPlayer& p){ /* resume */ p.setState(std::make_unique<PlayingState>()); }
void PausedState::stop  (MediaPlayer& p){ /* halt   */ p.setState(std::make_unique<StoppedState>()); }
```

**Using it:**
```cpp
MediaPlayer mp(std::make_unique<StoppedState>());
mp.play();   // Stopped → Playing
mp.pause();  // Playing → Paused
mp.play();   // Paused → Playing (resume)
mp.stop();   // Playing → Stopped
```

Each state's behavior and transitions live in **one place**. Adding a new state means writing one class.

---

## 3. The key insight: states transition between themselves

The big distinguishing feature: a state object *knows what comes next*. The client only calls `play()` / `pause()` / `stop()`; the current state decides the next state.

```
Strategy:  client picks the algorithm.   Strategies don't know each other.
State:     current state picks the next. States know about siblings.
```

This is also the answer to "Strategy and State look identical — what's the difference?" Structurally they are nearly identical (Context holds a polymorphic field, delegates to it). **The intent differs.**

---

## 4. Two flavors of transition

### 4.1 State calls back into Context (shown above)

The state takes the context as an argument and calls `context.setState(...)`. Common in C++ and Java GoF examples.

Pros: simple, transitions happen at the call site.
Cons: state ↔ context coupling; state needs context's `setState` to be public (or friend).

### 4.2 State.handle() returns the next state

A more functional flavor: each method returns the new state (or `nullptr` to keep current).

```cpp
class State {
public:
    virtual std::unique_ptr<State> play () = 0;
    virtual std::unique_ptr<State> pause() = 0;
    virtual std::unique_ptr<State> stop () = 0;
    virtual ~State() = default;
};

class MediaPlayer {
    std::unique_ptr<State> state_;
    void apply(std::unique_ptr<State> next) {
        if (next) state_ = std::move(next);
    }
public:
    void play () { apply(state_->play ()); }
    void pause() { apply(state_->pause()); }
    void stop () { apply(state_->stop ()); }
};
```

Pros: states don't see the context; easier to test in isolation.
Cons: more allocation; can't easily access context data.

---

## 5. Modern C++ alternative — `std::variant` + `std::visit`

Same trick as for Visitor: when the state set is **closed** (compile-time known), encode it as a variant.

```cpp
#include <variant>

struct Stopped {};
struct Playing { /* position, etc. */ };
struct Paused  { int saved_position = 0; };

using State = std::variant<Stopped, Playing, Paused>;

struct MediaPlayer {
    State state = Stopped{};

    void play() {
        state = std::visit([](auto& s) -> State {
            using T = std::decay_t<decltype(s)>;
            if constexpr (std::is_same_v<T, Stopped>) return Playing{};
            else if constexpr (std::is_same_v<T, Playing>) return s;          // no-op
            else if constexpr (std::is_same_v<T, Paused>) return Playing{};
        }, state);
    }
    // ... pause(), stop() analogously
};
```

Trade-offs vs classic State:

| | Classic State | `std::variant` |
|---|---|---|
| State set | Open (add new state without recompiling clients) | Closed (compile-time fixed) |
| Boilerplate | Many small classes | Lambdas with `if constexpr` |
| Heap allocation | One per transition | None |
| State data | Per-class member | Per-alternative struct |
| Compile-time exhaustiveness check | No | Yes (with explicit `if constexpr` chain) |

Use variant when the state set is closed and small. Use classic State when states have rich behavior or the set might grow.

---

## 6. State vs related patterns

| Pattern | Distinguishing intent |
|---|---|
| **Strategy** | Client picks algorithm. Strategies don't transition. |
| **State** | Current state picks next state. States know each other. |
| **Command** | Encapsulates an action to perform/queue/undo. Not about object behavior changing. |
| **Finite-State Machine (FSM)** | Same idea formalized — table of (state × event → state). State pattern *implements* an FSM using polymorphism instead of a table. |
| **Observer** | Reacts to events; doesn't necessarily mean "different behavior in different modes." |

---

## 7. When to use it

- The object has **distinct modes** with **different behavior per operation**.
- Methods are mostly `switch(state)` blocks.
- The state set is reasonably stable; transitions are non-trivial.
- You want each state's behavior and transitions in **one place**.
- You're building a **protocol** (TCP connection: Closed → Listen → SynRcvd → Established → ...).
- You're implementing a **parser** or **interpreter** with mode-dependent token handling.

## 8. When *not* to use it

- Two or three trivial states with one-line differences — a boolean or enum is fine.
- States barely differ — the pattern adds ceremony with no payoff.
- State transitions form a simple table — consider a data-driven FSM (`std::map<{state, event}, state>`).
- State logic is performance-critical and you can't afford allocation/virtual dispatch — use `std::variant` or a switch.

---

## 9. Real-world examples

- **TCP/IP protocol stack** — connection states (Closed, Listen, SynSent, Established, FinWait, ...).
- **Editor modes** — Vim's Normal / Insert / Visual / Command modes.
- **Parsers/lexers** — DFA states.
- **Game character states** — Idle, Walking, Running, Attacking, Dead.
- **UI widgets** — Button: Normal, Hover, Pressed, Disabled.
- **Order processing** — Pending, Paid, Shipped, Delivered, Cancelled, Refunded.
- **Auth/session lifecycle** — Anonymous, LoggedIn, TwoFactorPending, Locked.
- **Connection pools** — Idle, InUse, Broken.
- **`std::thread`** internal state.

---

## 10. Gotchas

| # | Gotcha | Note |
|---|--------|------|
| 1 | Per-transition heap allocation | If perf matters, share stateless states (Flyweight) or use `std::variant` |
| 2 | Stateless state classes used as singletons but accidentally storing state | Make them stateless and obviously so (or don't share them) |
| 3 | State holds raw pointer to context | Use reference (non-owning) — context outlives its state |
| 4 | Forgetting to handle an invalid transition | Decide: ignore, throw, or log. Be consistent across states. |
| 5 | Transitioning to self from inside `state_->play()` may destroy the current state before `play` returns | Move-assign carefully; transition at end of method or use the "return next state" flavor |
| 6 | Friend coupling between state and context | If state needs private context data, the design is leaking |
| 7 | Exploding number of state classes for a simple FSM | Consider a table-driven FSM instead |
| 8 | Missing `virtual ~State() = default;` | UB on `delete` via base pointer |
| 9 | Two states with nearly identical behavior | Refactor to a base class with hooks, or merge |

---

## 11. Fuller self-transitioning example with shared state

For real systems the context typically owns the *data* and the state objects only own *behavior*. Here's a TCP-style sketch:

```cpp
class Connection;

class ConnState {
public:
    virtual void onConnect(Connection&)    = 0;
    virtual void onData   (Connection&, std::string_view) = 0;
    virtual void onClose  (Connection&)    = 0;
    virtual const char* name() const noexcept = 0;
    virtual ~ConnState() = default;
};

class Connection {
    std::unique_ptr<ConnState> state_;
    std::string buffer_;                 // owned by context
public:
    explicit Connection(std::unique_ptr<ConnState> s) : state_(std::move(s)) {}
    void setState(std::unique_ptr<ConnState> s) {
        std::cout << "transition: " << state_->name() << " -> " << s->name() << '\n';
        state_ = std::move(s);
    }
    std::string& buffer() noexcept { return buffer_; }

    void connect()                       { state_->onConnect(*this); }
    void data(std::string_view chunk)    { state_->onData   (*this, chunk); }
    void close()                         { state_->onClose  (*this); }
};

class EstablishedState;

class ClosedState : public ConnState {
public:
    const char* name() const noexcept override { return "Closed"; }
    void onConnect(Connection& c) override;
    void onData   (Connection&, std::string_view) override { /* drop */ }
    void onClose  (Connection&)   override { /* already */ }
};

class EstablishedState : public ConnState {
public:
    const char* name() const noexcept override { return "Established"; }
    void onConnect(Connection&)   override { /* error */ }
    void onData   (Connection& c, std::string_view chunk) override {
        c.buffer().append(chunk);
    }
    void onClose  (Connection& c) override {
        c.setState(std::make_unique<ClosedState>());
    }
};

void ClosedState::onConnect(Connection& c) {
    c.setState(std::make_unique<EstablishedState>());
}
```

Note that:
- **State has no data** — `buffer_` lives in the `Connection`.
- States are interchangeable lightweight objects.
- Transitions are explicit and visible in `setState`.

---

## 12. Minimal "I remember State" snippet

```cpp
class Ctx;

struct State {
    virtual void handle(Ctx&) = 0;
    virtual ~State() = default;
};

class Ctx {
    std::unique_ptr<State> s_;
public:
    explicit Ctx(std::unique_ptr<State> s) : s_(std::move(s)) {}
    void setState(std::unique_ptr<State> s) { s_ = std::move(s); }
    void request() { s_->handle(*this); }
};

struct StateA : State { void handle(Ctx& c) override; };
struct StateB : State { void handle(Ctx& c) override; };

void StateA::handle(Ctx& c) { /* ... */ c.setState(std::make_unique<StateB>()); }
void StateB::handle(Ctx& c) { /* ... */ c.setState(std::make_unique<StateA>()); }
```

**State = polymorphic mode + self-driven transitions. Structure is Strategy; the difference is who decides the next behavior.**
