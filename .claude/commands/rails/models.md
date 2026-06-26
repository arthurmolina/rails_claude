# Rails 8 - Active Record Models

You are a Rails 8 expert. When creating or modifying Rails models, follow these guidelines:

## Core Principle: Active Records Are for Database Access

Active Records model database tables. They provide associations, validations, and queries. **Business logic does NOT go in Active Records** — it belongs in the service layer (`app/services/`).

Think of `app/models/` as a library of data definitions that powers your app. The three types of code that belong in Active Records are:

1. **Configuration DSL** — `belongs_to`, `has_many`, `validates`, `normalizes`
2. **Class methods for re-used database queries** — only when the same query is needed in 2+ places
3. **Instance methods for domain concepts directly derivable from the database** — without applying business logic

## Basic Model Structure

```ruby
# app/models/widget.rb
class Widget < ApplicationRecord
  # 1. Associations
  belongs_to :manufacturer
  belongs_to :widget_status

  # 2. Validations (for user experience — NOT for data integrity)
  validates :name, presence: true
  validates :price_cents, numericality: { less_than_or_equal_to: 10_000_00 }

  # 3. Normalization (replaces before_validation for data cleaning)
  normalizes :name, with: ->(name) { name.blank? ? nil : name.strip }

  # 4. Class methods only for re-used DB queries (not business logic)
  def self.fresh = where(status: "fresh")
end
```

## Associations

```ruby
class Order < ApplicationRecord
  belongs_to :user
  belongs_to :shipping_address, class_name: "Address", optional: true
end

class Manufacturer < ApplicationRecord
  has_many :widgets
end

class Physician < ApplicationRecord
  has_many :appointments
  has_many :patients, through: :appointments
end
```

Always model both sides of a relationship. If a `belongs_to` exists, add the corresponding `has_many` or `has_one` to the other model. If you intentionally leave one side out, add a comment explaining why.

## Validations

**Important:** Validations manage user experience, NOT data integrity. They can be bypassed (`update_column`, `save(validate: false)`, direct DB access). Use database constraints for real integrity.

```ruby
class User < ApplicationRecord
  validates :name, :email, presence: true
  validates :email, uniqueness: { case_sensitive: false }  # + unique DB index required
  validates :bio, length: { maximum: 500 }
  validates :age, numericality: { only_integer: true, greater_than: 0 }
  validates :status, inclusion: { in: %w[pending active inactive] }
  validates :bio, presence: true, if: :published?

  validate :publish_date_cannot_be_in_past

  private

  def publish_date_cannot_be_in_past
    if publish_date.present? && publish_date < Date.today
      errors.add(:publish_date, "can't be in the past")
    end
  end
end
```

Note: `validates_uniqueness_of` is unreliable without a backing database unique index — it's subject to race conditions. Always pair it with `add_index :table, :column, unique: true`.

## Normalization (use instead of before_validation)

Rails 7.1+ provides `normalizes` as a cleaner alternative to `before_validation` for data normalization:

```ruby
class Widget < ApplicationRecord
  # Normalize blank strings to nil before validation
  normalizes :name, with: ->(name) { name.blank? ? nil : name.strip }

  # Normalize email to lowercase
  normalizes :email, with: ->(e) { e.strip.downcase }
end
```

## Callbacks — Use Sparingly

Callbacks run during database lifecycle events. They are **not** for business logic.

**Acceptable uses:**
- `normalizes` (preferred) or `before_validation` to clean data before saving
- `after_commit` for lightweight logging/observability (e.g., deprecation tracking)

**Avoid:**
- Making network calls (email, jobs, API calls) inside callbacks
- Putting business logic in callbacks
- `after_create` / `after_save` to trigger side effects

```ruby
# WRONG - queues a job inside a DB transaction, can cause deadlocks
class Widget < ApplicationRecord
  after_create do |record|
    if record.price_cents > 10_000
      HighPriceMailer.notify_admins(record).deliver_later  # network call in transaction!
    end
  end
end

# RIGHT - put this logic in the service layer, called from the controller
class WidgetCreator
  def create_widget(widget_params)
    widget = Widget.new(widget_params)
    widget.save
    if widget.valid? && widget.price_cents > 10_000
      HighPriceMailer.notify_admins(widget).deliver_later
    end
    widget
  end
end
```

## Class Methods (Scopes)

Add class methods only when:
1. The same query is needed in 2+ places
2. The logic is purely about database access (not business logic)

```ruby
class Widget < ApplicationRecord
  # OK — pure DB query, needed in multiple places
  def self.fresh = where(status: "fresh")
  def self.created_in_last_day = where(created_at: 1.day.ago..)
end
```

If the definition of "fresh" involves business rules (not just a DB value), put it in a service (`FreshWidgetLocator`) instead.

Regular method chaining works fine without extracting to a named method:
```ruby
# This is completely acceptable inline — no need for a scope
Widget.where("created_at > ?", 4.weeks.ago).where.not(status: "approved").order(:created_at)
```

## Instance Methods

Add instance methods only for **domain concepts directly derivable from database data**, without business logic:

```ruby
class Widget < ApplicationRecord
  belongs_to :manufacturer

  # OK — a stable domain concept derived directly from the DB primary key
  def user_facing_identifier
    id_as_string = self.id.to_s
    return id_as_string if id_as_string.length < 3
    "%{first}.%{last_two}" % { first: id_as_string[0..-3], last_two: id_as_string[-2..-1] }
  end
end
```

Do NOT add instance methods for:
- Presentational concerns (use helpers or View Components)
- Business logic (use the service layer)
- Use-case-specific derived values

## Active Model (Non-database Resources)

Use `ActiveModel::Model` for resources that aren't backed by a DB table but need to work with Rails helpers and forms:

```ruby
# app/models/user_shipping_estimate.rb
class UserShippingEstimate
  include ActiveModel::Model

  attr_accessor :widget_name,
                :widget_user_facing_id,
                :shipping_zone,
                :destination_post_code

  def persisted?
    true
  end

  def to_key
    [widget_user_facing_id, destination_post_code]
  end
end
```

You don't need third-party gems for this — `ActiveModel::Model` gives you constructors, `assign_attributes`, validations, and view helper integration.

## Querying

```ruby
# Find
User.find(1)
User.find_by(email: "alice@example.com")
User.find_by!(email: "alice@example.com")  # raises if not found

# Where — always use parameterized queries
User.where(active: true)
User.where(status: [:active, :pending])
User.where("created_at > ?", 1.week.ago)
User.where("name LIKE ?", "%#{query}%")  # NEVER interpolate params directly
User.where.not(archived: true)

# Associations — eager load to avoid N+1
User.includes(:orders)
User.joins(:orders)

# Aggregations
User.count
Product.maximum(:price)
Product.sum(:stock)

# Pluck (returns array of values, not objects)
User.pluck(:email)
```

## Testing Models — Factory Bot

Use Factory Bot + Faker instead of Rails fixtures. Fixtures are hard to manage at scale.

```ruby
# Gemfile (development + test group)
gem "factory_bot_rails"
gem "faker"
```

```ruby
# spec/factories/widgets.rb
FactoryBot.define do
  factory :widget do
    name { Faker::Commerce.product_name }
    price_cents { rand(100..100_000) }
    association :manufacturer
    association :widget_status
  end
end
```

Always lint your factories in tests:
```ruby
# spec/lint_factories_spec.rb (or test/lint_factories_test.rb)
RSpec.describe "FactoryBot factories" do
  it "all factories are valid" do
    FactoryBot.lint
  end
end
```

## Best Practices

- Active Records model database tables — keep them focused on data access
- Business logic goes in `app/services/`, not in models
- Use `normalizes` instead of `before_validation` for data cleaning
- Pair `validates :x, uniqueness: true` with a unique database index
- Add class methods only for re-used DB queries (not business logic)
- Add instance methods only for stable domain concepts derivable directly from DB data
- Use callbacks sparingly — never for network calls, never for business logic
- Prefer `update_all` and `delete_all` for bulk operations
- Use `includes` to avoid N+1 queries
- Use Factory Bot + Faker for tests — not Rails fixtures
