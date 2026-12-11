# Ruby Internals — Learning Guide

A self-contained curriculum for mid-level developers who know Rails but want to understand what's happening under the hood in Ruby. No project dependency required — just Ruby 3.x, Bundler, and a terminal.

---

## Prerequisites

- [ ] Ruby 3.x installed (`ruby -v`)
- [ ] Bundler installed (`gem install bundler`)
- [ ] IRB available (`irb`)
- [ ] A text editor you're comfortable with

---

## Learning Path

Work through modules in order. Each builds on the last.

| # | File | Topic | Time |
|---|------|-------|------|
| 01 | [01-how-gems-work.md](01-how-gems-work.md) | Gem structure, Bundler, `$LOAD_PATH`, build & publish | 2–3 hrs |
| 02 | [02-method-lookup.md](02-method-lookup.md) | Method Resolution Order, ancestors, include/prepend | 2 hrs |
| 03 | [03-singleton-classes.md](03-singleton-classes.md) | Eigenclass, `class << self`, metaclasses | 3 hrs |
| 04 | [04-extend-and-eager-load.md](04-extend-and-eager-load.md) | `extend` vs `include`, `ActiveSupport::Concern`, Zeitwerk | 2 hrs |
| 05 | [05-dsl-techniques.md](05-dsl-techniques.md) | `instance_eval`, `define_method`, `method_missing`, class macros | 3 hrs |
| 06 | [06-dsl-mini-gem/](06-dsl-mini-gem/README.md) | Build a full DSL gem: `SimpleValidate` | 4–5 hrs |
| 07 | [07-methods-introspection.md](07-methods-introspection.md) | `prepend` deep-dive, `send`/`public_send`, method objects, introspection | 2–3 hrs |

**Total: ~18–21 hours** — comfortable at 2–3 sessions/week over 3 weeks.

### Capstone (optional, after 01–07)

| # | File | Topic | Time |
|---|------|-------|------|
| 08 | [08-capstone-project/](08-capstone-project/README.md) | Build an ORM from scratch: `MicroRecord` | 40–60 hrs |

Modules 01–07 teach the mechanics. Module 08 is a six-phase project, run with a mentor
checkpoint per phase, for engineers who want to turn that knowledge into evidence of
senior-level design judgement. It assumes 01–07 are complete.

---

## How to Run Exercises

**IRB (interactive Ruby):**
```bash
irb
```
Paste any code snippet directly. Use `exit` to quit.

**Script files:**
```bash
ruby my_exercise.rb
```

**Checking method lookup live:**
```ruby
MyClass.ancestors          # full lookup chain
obj.singleton_class        # the hidden eigenclass
obj.method(:foo).owner     # which class/module owns a method
```

---

## Checkpoints

After each module, you should be able to answer these without looking:

| Module | You can... |
|--------|-----------|
| 01 | Explain what `$LOAD_PATH` is and trace how `require 'active_support'` resolves to a file |
| 02 | Predict `MyClass.ancestors` output before running it |
| 03 | Explain why `def self.foo` and `class << self; def foo` are identical |
| 04 | Explain why `extend` adds class methods but not instance methods |
| 05 | Build a `Config` DSL using `method_missing` from memory |
| 06 | Ship a working gem with a `validates` DSL, pass all specs |
| 07 | Predict which method runs with `prepend`; use `send`, `public_send`, and `method()` confidently |
| 08 | Design and ship an ORM with no ActiveRecord or ActiveSupport — and defend every design choice in writing |

---

## Recommended Books (optional but excellent)

- **Metaprogramming Ruby 2** — Paolo Perrotta (best companion to modules 03–06)
- **Ruby Under a Microscope** — Pat Shaughnessy (deep C-level internals, pairs with 02–03)
- **The Well-Grounded Rubyist** — David Black (solid foundation for all modules)
