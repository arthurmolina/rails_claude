# Rails 8 - Query Objects

You are a Rails 8 expert. When implementing complex database queries, use query objects following these conventions:

## What is a Query Object?

A plain Ruby object that encapsulates a complex database query. Use when a query is too complex for a scope, needs multiple parameters, or is reused across controllers and jobs.

## When to Use

- Complex multi-condition queries with many parameters
- Queries that combine multiple scopes with conditional logic
- The same query is used in multiple places (controller + job + rake task)
- Queries that would bloat the model with too many scopes

**Do NOT use for:**
- Simple single-condition scopes — keep those on the model
- Queries only used once — inline them or use a scope

## File Location

```
app/queries/
app/queries/orders/
app/queries/products/
```

## Basic Structure

The convention is to accept a base relation (defaulting to the model) and return a relation:

```ruby
# app/queries/orders_query.rb
class OrdersQuery
  def initialize(relation = Order.all)
    @relation = relation
  end

  def call(filters = {})
    scoped = @relation
    scoped = filter_by_status(scoped, filters[:status])         if filters[:status].present?
    scoped = filter_by_user(scoped, filters[:user_id])          if filters[:user_id].present?
    scoped = filter_by_date_range(scoped, filters[:from], filters[:to])
    scoped = search(scoped, filters[:query])                    if filters[:query].present?
    scoped.order(created_at: :desc)
  end

  private

  def filter_by_status(rel, status)
    rel.where(status: status)
  end

  def filter_by_user(rel, user_id)
    rel.where(user_id: user_id)
  end

  def filter_by_date_range(rel, from, to)
    rel = rel.where("orders.created_at >= ?", from.beginning_of_day) if from.present?
    rel = rel.where("orders.created_at <= ?", to.end_of_day)         if to.present?
    rel
  end

  def search(rel, query)
    rel.where("orders.reference ILIKE :q OR users.email ILIKE :q", q: "%#{query}%")
       .joins(:user)
  end
end
```

### Usage

```ruby
# In controller
def index
  @orders = OrdersQuery.new.call(
    status:  params[:status],
    user_id: params[:user_id],
    from:    params[:from],
    to:      params[:to],
    query:   params[:q]
  )
end

# Composing with existing scopes
@orders = OrdersQuery.new(Order.pending).call(user_id: current_user.id)

# In a background job
@orders = OrdersQuery.new.call(status: "pending", from: 30.days.ago)
```

## Class-level .call Shortcut

```ruby
class OrdersQuery
  def self.call(filters = {}, relation = Order.all)
    new(relation).call(filters)
  end

  # ...
end

# Usage
@orders = OrdersQuery.call(status: :pending, user_id: current_user.id)
```

## Namespaced Query Objects

```ruby
# app/queries/vendors/search_query.rb
module Vendors
  class SearchQuery
    def initialize(relation = Vendor.all)
      @relation = relation
    end

    def call(params)
      scoped = @relation.active
      scoped = by_region(scoped, params[:region])       if params[:region].present?
      scoped = by_category(scoped, params[:category])   if params[:category].present?
      scoped = by_distance(scoped, params[:lat], params[:lng], params[:radius]) if params[:lat].present?
      scoped
    end

    private

    def by_region(rel, region)
      rel.where(region: region)
    end

    def by_category(rel, category_id)
      rel.joins(:categories).where(categories: { id: category_id })
    end

    def by_distance(rel, lat, lng, radius)
      rel.near([lat, lng], radius || 50, units: :mi)
    end
  end
end

# Usage
@vendors = Vendors::SearchQuery.new.call(
  region:   params[:region],
  category: params[:category_id],
  lat:      params[:lat],
  lng:      params[:lng],
  radius:   params[:radius]
)
```

## Returning Relations (Keep It Chainable)

Always return an `ActiveRecord::Relation` — not an array — so callers can continue chaining:

```ruby
# Good — returns relation
@orders = OrdersQuery.new.call(status: :pending)
                         .page(params[:page]).per(25)
                         .includes(:user, :line_items)

# Bad — returns array, can't chain
def call
  @relation.where(...).to_a  # don't do this
end
```

## Integration with Pagination

```ruby
# In controller
def index
  query  = OrdersQuery.new.call(query_filters)
  @orders = query.page(params[:page]).per(25)
end

private

def query_filters
  params.permit(:status, :user_id, :from, :to, :q).to_h.symbolize_keys
end
```

## Testing Query Objects

```ruby
# spec/queries/orders_query_spec.rb
RSpec.describe OrdersQuery do
  let!(:pending_order)   { create(:order, status: :pending) }
  let!(:confirmed_order) { create(:order, status: :confirmed) }
  let!(:other_user_order){ create(:order, status: :pending, user: create(:user)) }

  describe "#call" do
    it "returns all orders by default" do
      results = described_class.new.call
      expect(results).to include(pending_order, confirmed_order, other_user_order)
    end

    context "filtering by status" do
      it "returns only matching orders" do
        results = described_class.new.call(status: :pending)
        expect(results).to include(pending_order, other_user_order)
        expect(results).not_to include(confirmed_order)
      end
    end

    context "filtering by user" do
      it "returns only that user's orders" do
        results = described_class.new.call(user_id: pending_order.user_id)
        expect(results).to include(pending_order)
        expect(results).not_to include(other_user_order)
      end
    end

    context "combining filters" do
      it "applies all filters together" do
        results = described_class.new.call(
          status:  :pending,
          user_id: pending_order.user_id
        )
        expect(results).to eq([pending_order])
      end
    end

    it "returns an ActiveRecord::Relation" do
      expect(described_class.new.call).to be_a(ActiveRecord::Relation)
    end
  end
end
```

## Comparing Scopes vs Query Objects

| | Model Scope | Query Object |
|---|---|---|
| Complexity | Simple, single condition | Multi-parameter, conditional |
| Reuse | Chained on the model | Instantiated and called |
| Parameters | Minimal | Many, with defaults |
| Testability | Good | Excellent (isolated) |
| Location | `app/models/` | `app/queries/` |

```ruby
# Keep simple scopes on the model
scope :active,   -> { where(active: true) }
scope :recent,   -> { order(created_at: :desc) }
scope :for_user, ->(user) { where(user: user) }

# Extract to query object when you have many conditional params
class SearchOrdersQuery ...
```

## Best Practices

- Always accept a base relation in `initialize` — defaults to `Model.all`
- Always return an `ActiveRecord::Relation` — never an array
- Extract each filter condition into a private method for readability
- Use `if param.present?` to apply filters conditionally
- Name query objects after what they search/filter: `OrdersQuery`, `Vendors::SearchQuery`
- Keep query objects stateless — don't cache results inside the object
- Compose with existing model scopes: `OrdersQuery.new(Order.pending).call(...)`
