# Rails 8 - Active Record Enums

You are a Rails 8 expert. When implementing finite state columns, use Active Record enums following these conventions:

## What is an Enum?

An Active Record feature that maps symbolic names to integer values in the database. Provides named scopes, predicates, and bang methods automatically.

## Migration

Always store enums as integers (not strings) for performance:

```ruby
class AddStatusToOrders < ActiveRecord::Migration[8.0]
  def change
    add_column :orders, :status, :integer, null: false, default: 0
    add_index  :orders, :status
  end
end
```

## Declaring Enums

### Rails 7+ syntax (hash with explicit values)

```ruby
class Order < ApplicationRecord
  enum :status, {
    pending:    0,
    confirmed:  1,
    processing: 2,
    shipped:    3,
    delivered:  4,
    cancelled:  5
  }
end
```

**Always use explicit integer values** — never rely on position. If you insert a value in the middle later, all existing records break with implicit values.

### Multiple Enums

```ruby
class ProRequest < ApplicationRecord
  enum :status, {
    draft:      0,
    submitted:  1,
    approved:   2,
    rejected:   3,
    cancelled:  4
  }

  enum :payment_status, {
    unpaid:     0,
    paid:       1,
    refunded:   2
  }
end
```

### With Prefix/Suffix (avoid method name collisions)

```ruby
class User < ApplicationRecord
  enum :role, { guest: 0, member: 1, admin: 2 }, prefix: :role
  # => role_guest?, role_member?, role_admin?
  # => role_guest!, role_member!, role_admin!

  enum :status, { inactive: 0, active: 1 }, suffix: :status
  # => inactive_status?, active_status?
  # => inactive_status!, active_status!
end
```

Use prefix/suffix when multiple enums would generate conflicting method names.

## What You Get for Free

```ruby
order = Order.new(status: :pending)

# Predicates
order.pending?    # => true
order.shipped?    # => false

# Bang methods (update and save)
order.shipped!    # UPDATE orders SET status = 3 WHERE id = ?

# Scopes
Order.pending       # WHERE status = 0
Order.shipped       # WHERE status = 3
Order.cancelled     # WHERE status = 5

# Value accessors
order.status        # => "pending"  (string key)
order.status_before_type_cast  # => 0  (integer)

# All values
Order.statuses      # => {"pending"=>0, "confirmed"=>1, ...}
```

## Using in Controllers

```ruby
class OrdersController < ApplicationController
  def update
    @order = Order.find(params[:id])

    if @order.update(order_params)
      redirect_to @order
    else
      render :edit, status: :unprocessable_entity
    end
  end

  def ship
    @order = Order.find(params[:id])
    @order.shipped!
    redirect_to @order, notice: "Order marked as shipped."
  end

  private

  def order_params
    params.require(:order).permit(:status)
  end
end
```

## Using in Views (Haml)

```haml
-# Display
%span= @order.status.humanize

-# Badge based on status
%span.badge{ class: "badge-#{@order.status}" }= @order.status.humanize

-# Select field
= f.select :status, Order.statuses.keys.map { |s| [s.humanize, s] }

-# Conditional display
- if @order.pending?
  = link_to "Confirm Order", confirm_order_path(@order), method: :patch
- elsif @order.shipped?
  %p Shipped on #{@order.shipped_at.strftime("%B %d")}
```

## Validations

```ruby
class Order < ApplicationRecord
  enum :status, { pending: 0, confirmed: 1, shipped: 2, cancelled: 3 }

  validates :status, presence: true

  # Guard transitions with custom validation
  validate :status_transition_valid, if: :status_changed?

  private

  def status_transition_valid
    allowed = {
      "pending"   => %w[confirmed cancelled],
      "confirmed" => %w[shipped cancelled],
      "shipped"   => %w[delivered]
    }

    return if allowed[status_was]&.include?(status)
    errors.add(:status, "cannot transition from #{status_was} to #{status}")
  end
end
```

## State Machine Alternative

For complex state transitions, consider AASM:

```ruby
# Gemfile
gem 'aasm'

class ProRequest < ApplicationRecord
  include AASM

  enum :status, { draft: 0, submitted: 1, approved: 2, rejected: 3 }

  aasm column: :status, enum: true do
    state :draft, initial: true
    state :submitted
    state :approved
    state :rejected

    event :submit do
      transitions from: :draft, to: :submitted
      after { NotificationMailer.submitted(self).deliver_later }
    end

    event :approve do
      transitions from: :submitted, to: :approved
    end

    event :reject do
      transitions from: :submitted, to: :rejected
    end
  end
end

# Usage
pro_request.submit!   # transitions + fires callbacks
pro_request.may_approve?  # => true/false
```

## Scoping with Enums

```ruby
# Combine enum scope with other conditions
Order.pending.where(user: current_user)
Order.shipped.where("shipped_at > ?", 1.week.ago)
Order.where(status: [:pending, :confirmed])  # multiple values

# Negation
Order.where.not(status: :cancelled)
```

## I18n for Enums

```yaml
# config/locales/en.yml
en:
  activerecord:
    attributes:
      order:
        statuses:
          pending: "Awaiting Confirmation"
          confirmed: "Confirmed"
          shipped: "Shipped"
          delivered: "Delivered"
          cancelled: "Cancelled"
```

```ruby
# Helper to get translated label
I18n.t("activerecord.attributes.order.statuses.#{order.status}")

# Or with a helper
Order.human_attribute_name("status/pending")  # => "Awaiting Confirmation"
```

## Testing

```ruby
RSpec.describe Order do
  describe "enums" do
    it { is_expected.to define_enum_for(:status).with_values(pending: 0, confirmed: 1, shipped: 2) }
  end

  describe "#shipped!" do
    let(:order) { create(:order, status: :confirmed) }

    it "marks the order as shipped" do
      order.shipped!
      expect(order).to be_shipped
    end
  end

  describe ".pending" do
    it "returns only pending orders" do
      pending_order = create(:order, status: :pending)
      create(:order, status: :shipped)

      expect(Order.pending).to eq([pending_order])
    end
  end
end
```

## Best Practices

- Always use explicit integer values in the hash — never rely on order
- Store as `:integer` in the database — never `:string`
- Add a database index on enum columns used in WHERE/ORDER clauses
- Use `prefix:` or `suffix:` when multiple enums would generate the same method names
- Add a `null: false, default: 0` constraint at the database level for required enums
- Never change the integer value of an existing enum key — only add new keys
- For complex state machines with callbacks and guards, use the AASM gem
- Humanize enum values for display — don't show raw strings to users
