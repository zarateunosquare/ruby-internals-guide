# 08 — Capstone Project: `MicroRecord`

**Time:** 40–60 hours over 4–6 weeks (part-time, ~10 hrs/week)
**Prerequisites:** Modules 01–07 completed
**Goal:** Build a working ORM from scratch — no ActiveRecord, no ActiveSupport — and in doing so produce evidence that you understand Ruby's object model well enough to operate at the upper end of Senior.

---

## Why This Project Exists

Modules 01–07 taught you the mechanics. `SimpleValidate` (module 06) proved you can apply them for an afternoon.

This is different. `MicroRecord` is large enough that you cannot hold it in your head, which means you have to *design* it. It is the project that answers the questions a promotion panel actually asks:

- Can you build an abstraction other people would want to use, not just one that works?
- Do you know when metaprogramming is the right tool, and — harder — when it isn't?
- Can you explain *why* you built it that way, in writing, to someone who wasn't there?

The Ruby is the medium. The judgement is the deliverable.

---

## 1. What You're Building

An ORM called `MicroRecord`. When you're done, this works:

```ruby
require "micro_record"

MicroRecord.connect("db/app.sqlite3")

class User < MicroRecord::Base
  table :users

  validates :email, presence: true, length: { min: 5 }
  has_many :posts
  before_save :normalize_email

  private

  def normalize_email
    self.email = email.to_s.downcase.strip
  end
end

class Post < MicroRecord::Base
  table :posts
  belongs_to :user
end
```

```ruby
# Create — callbacks and validations run
user = User.create(email: "  ALICE@EXAMPLE.COM  ")
user.email                          # => "alice@example.com"

# Attributes generated from the real schema
user.id                             # => 1
user.respond_to?(:created_at)       # => true

# Dirty tracking
user.email = "bob@example.com"
user.email_changed?                 # => true
user.changes                        # => {"email" => ["alice@example.com", "bob@example.com"]}
user.restore_attributes
user.email                          # => "alice@example.com"

# Lazy, chainable queries — no SQL runs until you force it
rel = User.where(active: true).order(:created_at).limit(10)
rel.class                           # => MicroRecord::Relation
rel.to_sql                          # => "SELECT * FROM users WHERE active = ? ORDER BY created_at LIMIT 10"
rel.to_a                            # => [#<User id=1 ...>, ...]   ← NOW it runs

# Dynamic finders — these are not real methods
User.find_by_email("alice@example.com")   # => #<User id=1 ...>
User.respond_to?(:find_by_email)          # => true    ← respond_to_missing? matters
User.method(:find_by_email)               # => #<Method: ...>  ← and so does this

# Associations return relations, not arrays
user.posts.class                    # => MicroRecord::Relation
user.posts.where(published: true).count

# N+1 avoidance
User.all.includes(:posts).each { |u| u.posts.size }   # 2 queries total, not 1 + N

# Validation failures
u = User.new(email: "x")
u.save                              # => false
u.errors                            # => ["email is too short (minimum 5 characters)"]
```

---

## 2. Hard Constraints

These are not style preferences. They are the reason the project proves anything — every one of them removes a crutch that would let you ship working code without understanding it.

| Rule | Why |
|------|-----|
| **No `activerecord`, `activesupport`, `activemodel`** anywhere in `lib/`. Runtime dependencies: `sqlite3` only. | If you `require "active_support/concern"` you have skipped module 04. Build your own. |
| **Every Rails convenience you want, you build.** `Concern`, class-level inheritable state, `blank?`, callbacks — all of it. | These are exactly the things modules 02–05 explain. Rebuilding them is the exercise. |
| **Every `method_missing` ships with `respond_to_missing?`.** | A `method_missing` without it produces objects that lie about themselves. Module 07 covers why. |
| **Tests first, per phase.** The spec suite is a deliverable, not a chore. | Untested metaprogramming is indistinguishable from luck. |
| **One written decision note per phase**, in `docs/decisions/`. | See §5 — the writing is assessed. |

You *may* use dev dependencies freely: `rspec`, `rubocop`, `yard`, `benchmark-ips`, `sqlite3`.

---

## 3. Phases

Six phases. Each ends with a green suite, a git tag (`phase-1` … `phase-6`), a decision note, and a 30-minute mentor checkpoint.

Do not start a phase before its checkpoint on the previous one. The checkpoints are where the actual learning gets consolidated.

---

### Phase 1 — Gem skeleton & connection (6–8 hrs) · *Modules 01, 04*

**Build**

- `bundle gem micro_record`, fill in the gemspec properly (summary, description, homepage, files, required Ruby version, dev deps).
- `MicroRecord::Connection` — a thin wrapper over `sqlite3` exposing `execute(sql, binds)` and returning rows as hashes.
- `MicroRecord.connect(path)` / `MicroRecord.connection` — a single connection held at module level.
- `MicroRecord::Base` — empty for now, but with the `table` class macro that records a table name per subclass.
- **Decide your loading strategy**: write your own Zeitwerk-style autoloader using `Module#const_missing`, *or* use explicit `require_relative` — and justify the choice in your decision note. Either answer is acceptable; "I didn't think about it" is not.

**Acceptance criteria**

```ruby
MicroRecord.connect(":memory:")
MicroRecord.connection.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT)")

class User < MicroRecord::Base
  table :users
end

User.table_name                     # => "users"
class Admin < User; end
Admin.table_name                    # => "users"   ← inherited
class Post < MicroRecord::Base
  table :posts
end
User.table_name                     # => "users"   ← Post did NOT clobber it
```

That last assertion is the whole point of the phase. If `Post`'s `table` call changes `User.table_name`, you have put the state in the wrong place — reread module 03.

**Checkpoint questions**

1. Trace what happens between `require "micro_record"` and the constant `MicroRecord::Base` existing. Name every mechanism involved.
2. Where does `table_name` physically live? Draw it.
3. Why does `Admin` see `"users"` but `Post` see `"posts"`? What would break if you'd used a module-level hash keyed by class name?

---

### Phase 2 — Attribute layer (8–10 hrs) · *Modules 03, 05*

**Build**

- At class-definition time (when `table :users` runs), query SQLite's `PRAGMA table_info(users)` and read the real column list.
- Generate a reader and writer per column with `define_method` — on a generated module that gets `include`d, **not** directly on the class. (Think about why: a developer should be able to override `email` in the class body and call `super`.)
- Light type casting: `INTEGER` → `Integer`, `REAL` → `Float`, `TEXT` → `String`, `BOOLEAN`/0/1 → `true`/`false`, `DATETIME` → `Time`.
- `Model.new(attrs)`, `#attributes`, `#[]`, `#[]=`.
- Dirty tracking: `email_changed?`, `email_was`, `changes`, `changed?`, `restore_attributes`.

**Acceptance criteria**

```ruby
class User < MicroRecord::Base
  table :users

  def email                         # override the generated reader...
    super.to_s.upcase               # ...and call up the chain to it
  end
end

User.new(email: "a@b.com").email              # => "A@B.COM"
User.instance_method(:email).owner            # => User
User.ancestors[1]                             # => #<Module: generated attributes>

u = User.new(email: "a@b.com", id: "7")
u.id                                          # => 7        (Integer, not "7")
u.changed?                                    # => false    (new record, nothing dirty yet)
u.email = "c@d.com"
u.changes                                     # => {"email" => ["a@b.com", "c@d.com"]}
```

**Checkpoint questions**

1. Why a generated module rather than `define_method` on the class itself? What exactly does that buy the user of your library?
2. Where is the column list stored, and what happens to it when `User` is subclassed?
3. Your attribute methods are generated at class-definition time. What are the costs of that choice versus generating them lazily in `method_missing`? Which does real ActiveRecord do, and why?

---

### Phase 3 — Query layer (10–12 hrs) · *Modules 05, 07*

The biggest phase. Budget accordingly.

**Build**

- `MicroRecord::Relation` — holds query state (`wheres`, `orders`, `limit`, `offset`), is **lazy**, and is **immutable**: every chainable method returns a new `Relation`.
- `include Enumerable` plus `#each` — so `map`, `select`, `find`, `sort_by`, `group_by` all come free.
- `#to_sql` producing parameterised SQL. **Interpolating user values into the SQL string is an automatic fail** — use bind parameters.
- Terminal methods that force the query: `to_a`, `each`, `first`, `last`, `count`, `exists?`, `pluck`.
- `Model.all`, `.where`, `.order`, `.limit`, `.offset`, `.find(id)`, `.find_by(attrs)`.
- Dynamic finders via `method_missing` + `respond_to_missing?`: `find_by_email`, `find_by_email_and_active`, `where_active`. Validate against the real column list — `User.find_by_nonsense` must raise `NoMethodError`, not silently return `nil`.
- `Model.create`, `#save`, `#update`, `#destroy`, `#persisted?`, `#new_record?`.

**Acceptance criteria**

```ruby
rel = User.where(active: true)
rel.where(role: "admin").to_sql          # => "... WHERE active = ? AND role = ?"
rel.to_sql                               # => "... WHERE active = ?"    ← unchanged, immutable

User.where(email: "x' OR '1'='1").to_a   # => []   not a dropped table

User.all.map(&:email)                    # Enumerable, for free
User.where(active: true).count           # => SELECT COUNT(*), not .to_a.size

User.respond_to?(:find_by_email)         # => true
User.respond_to?(:find_by_nonsense)      # => false
User.find_by_nonsense("x")               # => NoMethodError
User.method(:find_by_email).arity        # => works, because respond_to_missing? is right
```

**Checkpoint questions**

1. Your `Relation` is lazy. List every method that forces it. How would a user accidentally force it twice in a loop?
2. You got ~50 methods from one `def each`. Explain the mechanism. Which `Enumerable` methods are now quietly inefficient for a database-backed collection, and what would you do about it?
3. Why does `User.method(:find_by_email)` work at all, given no such method is defined?
4. Make the case *against* `method_missing` here. If you were starting over, would you generate real finder methods instead? What changes?

---

### Phase 4 — Validations & callbacks (8–10 hrs) · *Modules 02, 04, 06, 07*

**Build**

- `MicroRecord::Concern` — your own `ActiveSupport::Concern`, supporting `included do ... end`, `class_methods do ... end`, and dependency resolution between concerns. Roughly 40 lines. Write it from the object model, not from memory of Rails source.
- `validates` as a class macro. Evolve module 06's design — don't paste it. Specifically: extract each rule into a **validator object** (`PresenceValidator`, `LengthValidator`, `NumericalityValidator`, `FormatValidator`) with a common interface, and allow user-supplied validator classes.
- `validate :method_name` and `validate { ... }` for custom rules.
- An `Errors` object (not a bare Array): `errors[:email]`, `errors.full_messages`, `errors.add(:base, "...")`, `errors.any?`.
- Callbacks — `before_save`, `after_save`, `around_save`, `before_destroy`, `after_destroy` — implemented by **generating a module per callback declaration and `prepend`ing it**, not by pushing symbols onto a hook array that `save` iterates.

That callback implementation is the heart of the phase. `super` becomes your control flow; `around_save` becomes trivial; `User.ancestors` becomes a readable description of what happens when you save.

**Acceptance criteria**

```ruby
class User < MicroRecord::Base
  table :users
  before_save  :normalize_email
  around_save  :instrument
  after_save   :notify
end

User.ancestors.take(5)
# => [#<Module: after_save notify>, #<Module: around_save instrument>,
#     #<Module: before_save normalize_email>, User, #<Module: attributes>]

User.instance_method(:save).owner       # => the outermost callback module
```

```ruby
# before_save returning false (or throw :abort) halts the chain
class Draft < MicroRecord::Base
  table :drafts
  before_save { throw :abort if title.nil? }
end
Draft.new.save                          # => false, nothing written
```

**Checkpoint questions**

1. Draw `User.ancestors` for the class above and explain the order. Which module's `save` runs first, and which one actually hits the database?
2. Why `prepend` over `alias_method` chaining? Name three concrete things that break with the alias approach.
3. Your `Concern` supports `included do`. What is `self` inside that block, and *when* does the block run?
4. `around_save` has to run code before and after, with a `yield` in the middle. Show how `super` gives you that for free.

---

### Phase 5 — Associations (8–10 hrs) · *Modules 03, 05, 07*

**Build**

- `has_many :posts`, `belongs_to :user`, `has_many :comments, through: :posts`.
- Options: `class_name:`, `foreign_key:`, `primary_key:`.
- `user.posts` returns a `Relation` scoped to that owner — so `user.posts.where(published: true).order(:created_at)` chains naturally.
- `user.posts << post`, `user.posts.create(...)`, `user.posts.build(...)`.
- `includes(:posts)` — eager loading in a fixed number of queries. Prove it.
- Caching: `user.posts` twice should hit the database once; `user.posts.reload` re-queries.

**Acceptance criteria**

```ruby
user.posts.class                        # => MicroRecord::Relation
user.posts.to_sql                       # => "SELECT * FROM posts WHERE user_id = ?"
user.posts.where(published: true).to_sql
# => "SELECT * FROM posts WHERE user_id = ? AND published = ?"

user.comments.to_sql                    # has_many :through — a JOIN, not two queries

# N+1 proof — assert on the query count, don't eyeball the log
expect { User.all.includes(:posts).each { |u| u.posts.to_a } }
  .to perform_queries(2)
expect { User.all.each { |u| u.posts.to_a } }
  .to perform_queries(User.count + 1)
```

Write the `perform_queries` matcher yourself — instrument `Connection#execute` with `prepend`. That is module 07 doing real work.

**Checkpoint questions**

1. `user.posts` is not an Array but `user.posts.map` works. Walk through the call, naming each object involved.
2. Where does the association definition live — and what happens when `Admin < User` declares `has_many :audits`?
3. `has_many :through` could be two queries or one JOIN. Which did you choose and what does the other cost?
4. How does your `includes` avoid N+1? What does it do that `preload` in Rails does differently from `eager_load`?

---

### Phase 6 — Rails layer & ship (6–8 hrs) · *Modules 01, 04*

Now — and only now — Rails is allowed, in a separate, optional-to-load file.

**Build**

- `MicroRecord::Railtie` — an initializer that reads `config/database.yml` and calls `MicroRecord.connect`; a `config.to_prepare` hook so model classes re-read their schema on reload in development.
- A `rails g micro_record:model Post title:string user:references` generator.
- A small demo Rails app (`examples/blog/`) with two models, a controller and a view, running on `MicroRecord` with ActiveRecord removed from the Gemfile.
- `README.md` with installation, a usage tour, and an honest "What this doesn't do" section.
- YARD docs on every public method.
- GitHub Actions CI: rspec + rubocop on Ruby 3.1, 3.2, 3.3.
- `gem build` + `gem install` locally, and verify from a fresh IRB.
- A `benchmark/` script comparing `MicroRecord` against raw `sqlite3` calls for a 10k-row read. Report the overhead honestly in the README.

**Acceptance criteria**

- `cd examples/blog && bin/rails server` serves a working page, with no `activerecord` in `Gemfile.lock`.
- `gem install ./micro_record-0.1.0.gem && ruby -e 'require "micro_record"'` works from any directory.
- CI is green on all three Ruby versions.
- The gem's `lib/micro_record.rb` and everything it requires still load with Rails absent — `ruby -e 'require "micro_record"'` must not raise.

**Checkpoint questions**

1. How does your gem stay usable *without* Rails while still integrating *with* it? Where exactly is the seam?
2. Why `to_prepare` rather than an `initializer` for schema reloading? What breaks in `dev` without it?
3. Your benchmark shows overhead versus raw SQL. Where does it go, and what would you optimise first?

---

## 4. Deliverables Checklist

- [ ] Public GitHub repo, six tags `phase-1` … `phase-6`
- [ ] `lib/` free of `active_*` requires
- [ ] RSpec suite, green, meaningful coverage of the object model itself (not just happy paths)
- [ ] Six decision notes in `docs/decisions/`
- [ ] `examples/blog/` running Rails app
- [ ] README with usage, limitations and benchmark numbers
- [ ] CI green on Ruby 3.1 / 3.2 / 3.3
- [ ] Built `.gem`, installable locally

---

## 5. Decision Notes

One per phase, 300–600 words, in `docs/decisions/NN-title.md`. Structure:

```markdown
# Phase 3 — Why Relation is immutable

## Context
What problem this phase posed.

## Options considered
At least two, described fairly. The one you rejected gets a real paragraph, not a strawman.

## Decision
What you did.

## Consequences
What this makes easy. What it makes hard. What you'd revisit.
```

These are assessed as heavily as the code. A note that describes *what you built* scores nothing — the whole value is in *why*, and in the option you didn't take.

---

## 6. Rubric

Six dimensions. This is what your mentor scores you against, and you're seeing it up front on purpose.

| Dimension | Mid-Senior | High-Senior |
|-----------|-----------|-------------|
| **Object-model fluency** | Gets there by running `ancestors` and iterating | Predicts `ancestors` and `method(:x).owner` before running; uses the chain deliberately as a design tool |
| **API & interface design** | The API works; shape follows implementation | The public surface reads as designed — consistent naming, predictable return types, errors that explain themselves; implementation bends to serve it |
| **Metaprogramming judgement** | Reaches for `method_missing`/`define_method` and uses them correctly | Knows when *not* to, and can price the decision: `respond_to?` honesty, backtrace quality, lookup cost, debuggability |
| **Testing** | Specs cover the documented behaviour | Specs pin the edges and the object model itself — ancestry, method ownership, query counts, immutability, inheritance isolation |
| **Written reasoning** | Notes record what was built | Notes name trade-offs, reject alternatives with reasons, and admit what the author would revisit |
| **Ownership** | Phases delivered on schedule | Scope negotiated, risks raised before they bite, checkpoint feedback visibly incorporated in the next phase |

### Red flags

Any of these outweighs a lot of working code:

- `require "active_support/..."` anywhere in `lib/`
- `method_missing` without `respond_to_missing?`
- Callbacks via `alias_method` chaining after module 07 explicitly covered `prepend`
- Module 06's `SimpleValidate` pasted in unchanged
- String-interpolated SQL
- Class-level state in a module-level hash keyed by class name — the workaround of someone who didn't want to think about singleton classes
- A decision note that is a changelog
- Phase 6 skipped because "the interesting part was done"

---

## 7. Extension Challenges

For a clear high-Senior case, pick two:

1. **Migrations DSL** — `create_table :users do |t| t.string :email end`, versioned, with `rails db:migrate` wired up.
2. **Transactions** — `User.transaction { ... }` with nesting via savepoints, and rollback on `throw :abort`.
3. **Connection pool** — thread-safe checkout/checkin, configurable size, with a spec that actually races threads.
4. **Instrumentation** — `MicroRecord.logger` via a `prepend`ed module on `Connection`, emitting timing per query, plus a `MicroRecord::QueryCounter` test helper.
5. **Publish to RubyGems** — real versioning, a CHANGELOG, and a deprecation cycle for one API you got wrong in phase 3.
6. **Serialization** — `serialize :preferences, JSON`, implemented as a coder object registered per attribute.

---

## 8. How the Guide Maps to the Phases

| Module | Where you'll need it |
|--------|---------------------|
| 01 — How gems work | Phase 1 (gemspec, `$LOAD_PATH`, build), Phase 6 (install, publish) |
| 02 — Method lookup | Phase 4 (callback chain ordering, `super` through prepended modules) |
| 03 — Singleton classes | Phase 1 (class-level `table_name`), Phase 2 (column registry), Phase 5 (association registry) |
| 04 — extend & eager load | Phase 1 (autoloading), Phase 4 (your own `Concern`), Phase 6 (Railtie, `to_prepare`) |
| 05 — DSL techniques | Phase 2 (`define_method` attributes), Phase 3 (`method_missing` finders), Phases 4–5 (every class macro) |
| 06 — DSL mini-gem | Phase 4 (validations, rebuilt properly with validator objects) |
| 07 — Introspection & prepend | Phase 3 (`send`, `Method` objects), Phase 4 (callbacks via `prepend`), Phase 5 (the query-count matcher) |

---

## Resources

- [`ActiveRecord::AttributeMethods`](https://github.com/rails/rails/blob/main/activerecord/lib/active_record/attribute_methods.rb) — compare against your phase 2
- [`ActiveRecord::QueryMethods`](https://github.com/rails/rails/blob/main/activerecord/lib/active_record/relation/query_methods.rb) — compare against your phase 3
- [`ActiveSupport::Concern`](https://github.com/rails/rails/blob/main/activesupport/lib/active_support/concern.rb) — read it *after* you've written yours, not before
- [`ActiveSupport::Callbacks`](https://github.com/rails/rails/blob/main/activesupport/lib/active_support/callbacks.rb) — note that Rails does *not* use `prepend` here, and work out why
- [`ActiveRecord::Associations::Builder`](https://github.com/rails/rails/tree/main/activerecord/lib/active_record/associations/builder) — compare against your phase 5
- [Railtie API](https://api.rubyonrails.org/classes/Rails/Railtie.html)
- **Metaprogramming Ruby 2** — Paolo Perrotta, chapters 4–6
- **Ruby Under a Microscope** — Pat Shaughnessy, chapters 5–6 (method lookup at the C level)
