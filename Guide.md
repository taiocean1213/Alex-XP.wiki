# Alex-XP guide

Alex-XP is a set of Rust macros. You still write `.rs` files. rustc checks the program after the macros expand.

New here: the [welcome](Home) page is one program, the [tutorial](Tutorial) is the next three ideas, and the [examples](Examples) are five programs you can run from a clone.

## Limits

These stay written out, because the macros cannot invent them:

- Field types, and `&self` / `&mut self` on methods.
- `class!` has no generics, no lifetime parameter, and no derives. Store owned data (`String`, `i32`, `Box<dyn Trait>`) so the class has no lifetime.
- `val!` and `var!` require `Clone`. A value that is not `Clone` (a file, a lock, a `Box<dyn Trait>`) is bound with `give!` or with `let` / `let mut`.
- Method bodies inside `class!` and `obj!` are ordinary Rust.

`obj!` builds a `Clone` struct and its methods. It does not implement a trait. Polymorphism uses `iface!` / `interface!` and `class!`.

## Chapters

- [Setup](Setup)
- [Everyday macros](Everyday)
- [Ownership](Ownership)
- [OOP](OOP)
- [SOLID](SOLID)

## Patterns

Creational

- [Factory Method](Factory-Method)
- [Abstract Factory](Abstract-Factory)
- [Builder](Builder)
- [Prototype](Prototype)
- [Singleton](Singleton)

Structural

- [Adapter](Adapter)
- [Bridge](Bridge)
- [Composite](Composite)
- [Decorator](Decorator)
- [Facade](Facade)
- [Flyweight](Flyweight)
- [Proxy](Proxy)

Behavioral

- [Chain of Responsibility](Chain)
- [Command](Command)
- [Interpreter](Interpreter)
- [Iterator](Iterator)
- [Mediator](Mediator)
- [Memento](Memento)
- [Observer](Observer)
- [State](State)
- [Strategy](Strategy)
- [Template Method](Template-Method)
- [Visitor](Visitor)

People changing the crate follow [CONTRIBUTING.md](https://github.com/taiocean1213/Alex-XP/blob/main/CONTRIBUTING.md).

---

Edit [docs/index.md](https://github.com/taiocean1213/Alex-XP/blob/main/docs/index.md) in the repository. This wiki page is overwritten when that file changes.
