# Rails 8 - Active Record Migrations

You are a Rails 8 expert. When creating or modifying database migrations, follow these guidelines:

## Core Principle: The Database Enforces Data Integrity

The data in your database is more important than the app itself. Rails validations **cannot** ensure data integrity — they can be bypassed (`update_column`, `save(validate: false)`, direct DB access, scripts). Use database constraints for stable, critical rules.

Plan your data model in two steps:
1. **Plan the physical model** — what tables, columns, indexes, constraints you need
2. **Write the migration** — implement the plan

## SQL Schema Format

Use SQL schema format to enable all database features:

```ruby
# config/application.rb
config.active_record.schema_format = :sql
# We want to be able to use any feature of our database,
# and the SQL format makes that possible
```

Then delete `db/schema.rb` — Rails will use `db/structure.sql` instead. This ensures database-specific features (check constraints, custom indexes, etc.) are preserved accurately.

## TIMESTAMPTZ for Postgres Timestamps

By default Rails uses `TIMESTAMP` (no timezone). Use `TIMESTAMPTZ` to avoid ambiguity:

```ruby
# config/initializers/postgres.rb
require "active_record/connection_adapters/postgresql_adapter"
ActiveRecord::ConnectionAdapters::PostgreSQLAdapter.datetime_type = :timestamptz
```

Now all `t.timestamps` and `t.datetime` columns store time zone info unambiguously.

## Use `text` Instead of `string` for Postgres

In Postgres, `varchar(n)` provides no performance benefit over `text`. Use `text` for all string-based columns:

```ruby
# PREFER (Postgres)
t.text :name, null: false
t.text :address

# AVOID (no benefit in Postgres)
t.string :name, null: false
```

## Handling Money / Currency

**Rule:** Never use `:decimal` or `:float` for money. Use **`:integer` storing cents**, with an explicit `_cents` suffix in the column name.

```ruby
# CORRECT
t.integer :price_cents,    null: false, default: 0
t.integer :total_cents,    null: false, default: 0
t.integer :discount_cents, null: false, default: 0

# WRONG - floating point imprecision
t.float   :price
# WRONG - still has edge cases in accumulated operations
t.decimal :price, precision: 10, scale: 2
```

**Why integer in cents?**
- Integer arithmetic is exact (no rounding errors)
- Faster in the database
- Avoids the classic bug: `0.1 + 0.2 != 0.3` with float/decimal
- The `_cents` suffix makes it explicit what is stored

**Recommended gem:** [`money-rails`](https://github.com/RubyMoney/money-rails) integrates the `Money` type with `_cents` columns:

```ruby
# Gemfile
gem 'money-rails'

# Model
class Product < ApplicationRecord
  monetize :price_cents
  monetize :discount_cents, allow_nil: true
end

# Usage
product.price           # => Money object: #<Money 1999 "USD">
product.price.to_s      # => "19.99"
product.price_cents     # => 1999
product.price = 19.99   # setter accepts Float/String/Money
```

## Database Constraints vs. Rails Validations

Use **both** for different purposes:

| Tool | Purpose |
|------|---------|
| Database constraints | Real data integrity — cannot be bypassed |
| Rails validations | User experience — structured error messages |

```ruby
# Migration — enforces at DB level
create_table :widgets do |t|
  t.text :name, null: false
  t.text :status, null: false
end
add_index :widgets, :name, unique: true  # uniqueness guarantee

# Model — user-friendly errors
validates :name, presence: true
validates :name, uniqueness: true  # + unique index = race-condition safe
```

`validates_uniqueness_of` alone is unreliable (race conditions). Always pair it with a DB unique index.

## Generating Migrations

```bash
# Create table
rails g migration CreateProducts name:string price_cents:integer description:text

# Add columns
rails g migration AddDetailsToProducts price_cents:integer description:text

# Remove columns
rails g migration RemoveAgeFromUsers age:integer

# Add column with options
rails g migration AddDetailsToProducts 'price:decimal{5,2}' supplier:references{polymorphic}

# Create join table
rails g migration CreateJoinTableUsersRoles users roles
```

## Migration Structure

```ruby
class CreateProducts < ActiveRecord::Migration[8.0]
  def change
    create_table :products do |t|
      t.string   :name,         null: false
      t.text     :description
      t.integer  :price_cents,  null: false, default: 0  # money stored as cents!
      t.integer  :stock,        default: 0
      t.boolean  :active,      default: true
      t.references :category,  null: false, foreign_key: true

      t.timestamps  # adds created_at and updated_at
    end

    add_index :products, :name
    add_index :products, [:category_id, :active]
  end
end
```

## Column Types

| Type | Description |
|------|-------------|
| `:string` | Short strings (default 255 chars) |
| `:text` | Long text, avoid on high-traffic models |
| `:integer` | Integer — **use for money in cents** (e.g. `price_cents`) |
| `:decimal` | Fixed precision — **do not use for money** (edge cases in accumulated operations) |
| `:float` | **Never use for money** (imprecise by nature) |
| `:boolean` | True/false |
| `:binary` | Binary data (avoid on common models) |
| `:date` | Date only |
| `:time` | Time only (rarely needed) |
| `:datetime` | Date + time (most common) |
| `:timestamp` | Same as datetime |

**Important:** Use `:integer` with `_cents` suffix for monetary values. Never `:float` or `:decimal`.

## Column Options

```ruby
t.string  :name,     null: false                    # NOT NULL constraint
t.string  :code,     default: "N/A"                 # default value
t.string  :title,    limit: 100                     # size limit
t.decimal :price,    precision: 10, scale: 2        # fixed precision
t.string  :body,     collation: "utf8mb4_unicode_ci" # collation
t.string  :notes,    comment: "Internal notes only" # column comment (MySQL/PostgreSQL)
```

## Reversible Migrations (change method)

```ruby
def change
  create_table :products do |t| ... end        # reversible
  add_column :products, :price, :decimal       # reversible
  remove_column :products, :old_field, :string # reversible (must specify type)
  rename_column :products, :old, :new          # reversible
  add_index :products, :name                   # reversible
  add_reference :products, :category           # reversible
end
```

## Up/Down Methods (when change isn't enough)

```ruby
def up
  add_column :products, :status, :string, default: "active"
  Product.update_all(status: "legacy")
end

def down
  remove_column :products, :status
end
```

## Common Operations

### Modify Existing Table

```ruby
def change
  change_table :products do |t|
    t.rename :old_name, :new_name
    t.change :price, :decimal, precision: 15, scale: 4
    t.remove :obsolete_field
    t.integer :new_field
  end
end
```

### Indexes

```ruby
# Basic index
add_index :users, :email

# Unique index
add_index :users, :email, unique: true

# Compound index
add_index :orders, [:user_id, :status]

# Named index
add_index :products, :name, name: "index_products_on_name_lower"

# Partial index (PostgreSQL)
add_index :orders, :user_id, where: "status = 'active'"

# Expression index (PostgreSQL)
add_index :users, "lower(email)", unique: true

# Remove index
remove_index :users, :email
remove_index :products, name: "my_custom_index"
```

### References & Foreign Keys

```ruby
# Add reference (creates user_id column + index)
add_reference :posts, :user, null: false, foreign_key: true

# Polymorphic reference
add_reference :comments, :commentable, polymorphic: true

# Foreign key only
add_foreign_key :posts, :users
add_foreign_key :posts, :users, on_delete: :cascade
```

### Join Tables

```ruby
create_join_table :users, :roles do |t|
  t.index :user_id
  t.index :role_id
  t.index [:user_id, :role_id], unique: true
end
```

## Database Tasks

```bash
rails db:migrate                    # run pending migrations
rails db:rollback                   # revert last migration
rails db:rollback STEP=3            # revert last 3 migrations
rails db:migrate:redo               # rollback + remigrate last
rails db:migrate VERSION=20240101   # migrate to specific version
rails db:migrate:up VERSION=xyz     # run specific migration up
rails db:migrate:down VERSION=xyz   # run specific migration down
rails db:migrate:status             # show migration status
rails db:schema:load                # load schema.rb (faster than all migrations)
rails db:schema:dump                # regenerate schema.rb
rails db:setup                      # create + schema load + seed
rails db:reset                      # drop + setup
rails db:prepare                    # setup if new, migrate if exists
rails db:seed                       # run db/seeds.rb
rails db:version                    # show current schema version
```

## Schema.rb

- Auto-generated on every migration
- **Never edit by hand**
- Check into version control
- Use `rails db:schema:load` to initialize new developer databases
- Use `config.active_record.schema_format = :sql` for DB-specific features (generates `structure.sql`)

## Seeding

```ruby
# db/seeds.rb - use for essential data in all environments
User.create!(
  email: "admin@example.com",
  password: "secure_password",
  role: :admin
)

# Idempotent seeding
User.find_or_create_by!(email: "admin@example.com") do |user|
  user.role = :admin
end

# Development-only data: use lib/tasks/load_dev_data.rake instead
```

## Best Practices

- Use SQL schema format (`config.active_record.schema_format = :sql`) — always
- Use `TIMESTAMPTZ` for timestamps in Postgres (configure via initializer)
- Use `text` instead of `string` for string columns in Postgres
- Always use `null: false` for required columns (database-level enforcement)
- Set `default` values in the migration, not just model validations
- Use `:integer` with `_cents` suffix for monetary values (e.g. `price_cents`, `total_cents`)
- **Never** use `:float` or `:decimal` for money — use integer in cents
- Add indexes for columns used in WHERE, JOIN, and ORDER clauses
- Add `unique: true` indexes for uniqueness constraints — don't rely on `validates_uniqueness_of` alone
- Add compound indexes when filtering on multiple columns together
- Add check constraints for stable domain rules (allowed status values, etc.)
- Write `reversible` migrations using `change` when possible
- Data migrations: use `up`/`down` — never put data changes in `change`
- Prefer `add_foreign_key` for referential integrity at the DB level
- Comment configuration deviations from Rails defaults so future developers understand why
