# Rails 8 - Decorators & Presenters

You are a Rails 8 expert. When implementing presentation logic, use decorators or presenters following these community-established conventions:

## What is a Decorator/Presenter?

An object that wraps a model to add **presentation logic** — formatting, display helpers, computed display values — without polluting the model or the view.

- **Decorator** — wraps a model and delegates all unknown methods to it (transparent wrapper). Typically uses the Draper gem.
- **Presenter** — a plain Ruby object that receives the model (and often the view context) as a dependency. No delegation magic.

**Rule:** If you're tempted to add a method to a model just to format something for display, put it in a decorator/presenter instead.

## When to Use

- Formatting dates, currencies, phone numbers for display
- Conditional display logic (show X if Y, else Z)
- Combining multiple attributes into a display string
- Generating HTML snippets that depend on model state
- Logic that requires the view context (helpers, routes, I18n)

**Do NOT use for:**
- Business logic — use service objects
- Persistence/querying — use the model/scopes
- Logic needed in background jobs or mailers (no view context there)

## Option 1: Draper (Decorator gem)

```ruby
# Gemfile
gem 'draper'
```

### Generating a Decorator

```bash
rails generate decorator User
# creates app/decorators/user_decorator.rb
```

### Decorator Class

```ruby
# app/decorators/user_decorator.rb
class UserDecorator < Draper::Decorator
  delegate_all  # delegates unknown methods to the model

  def full_name
    "#{object.first_name} #{object.last_name}".strip
  end

  def avatar_or_placeholder
    if object.avatar.attached?
      h.image_tag(object.avatar.variant(:thumb), alt: full_name, class: "avatar")
    else
      h.image_tag("default_avatar.png", alt: full_name, class: "avatar")
    end
  end

  def member_since
    object.created_at.strftime("%B %Y")
  end

  def status_badge
    css_class = object.active? ? "badge-success" : "badge-secondary"
    h.content_tag(:span, object.status.titleize, class: "badge #{css_class}")
  end

  def formatted_phone
    return "—" if object.phone.blank?
    object.phone.gsub(/(\d{2})(\d{5})(\d{4})/, "(\\1) \\2-\\3")
  end
end
```

`h` gives access to all view helpers (routes, I18n, content_tag, etc.).

### Decorating Objects

```ruby
# In controller
def show
  @user = User.find(params[:id]).decorate
end

# Or decorate a collection
def index
  @users = User.active.decorate
end

# Or decorate explicitly
@user = UserDecorator.new(User.find(params[:id]))
```

### In Views (Haml)

```haml
%h1= @user.full_name
%p= @user.member_since
%p= @user.status_badge
= @user.avatar_or_placeholder
```

No `if/else` formatting clutter in the view.

## Option 2: PORO Presenter (no gem)

A plain Ruby class — simpler, more explicit, no magic delegation:

```ruby
# app/presenters/user_presenter.rb
class UserPresenter
  def initialize(user, view_context = nil)
    @user = user
    @view = view_context
  end

  def full_name
    "#{@user.first_name} #{@user.last_name}".strip
  end

  def member_since
    @user.created_at.strftime("%B %Y")
  end

  def status_label
    @user.active? ? "Active" : "Inactive"
  end

  def formatted_total_spent
    Money.new(@user.total_spent_cents).format
  end

  # Delegate model methods explicitly as needed
  def id       = @user.id
  def email    = @user.email
  def admin?   = @user.admin?

  private

  attr_reader :user, :view
end
```

### Using in Controller

```ruby
def show
  @user = UserPresenter.new(User.find(params[:id]), view_context)
end
```

### Using with Decent Exposure (Hashrocket style)

```ruby
class UsersController < ApplicationController
  expose(:user)
  expose(:user_presenter) { UserPresenter.new(user, view_context) }
end
```

## Option 3: Inline Helper Methods (lightweight)

For simple, one-off presentation needs that don't justify a full decorator:

```ruby
# app/helpers/users_helper.rb
module UsersHelper
  def user_status_badge(user)
    css = user.active? ? "badge-success" : "badge-secondary"
    content_tag(:span, user.status.titleize, class: "badge #{css}")
  end
end
```

## Draper vs PORO Presenter — When to Choose

| | Draper | PORO Presenter |
|---|---|---|
| Delegation to model | Automatic (`delegate_all`) | Manual |
| View helpers (`h.`) | Built-in | Pass via `view_context` |
| Magic/complexity | More | Less |
| Testability | Good | Excellent |
| Best for | Wrapping AR models transparently | Complex presentation with explicit deps |

## Testing Decorators

```ruby
# spec/decorators/user_decorator_spec.rb
RSpec.describe UserDecorator do
  subject(:decorator) { described_class.new(user) }

  let(:user) { build_stubbed(:user, first_name: "John", last_name: "Doe") }

  describe "#full_name" do
    it "combines first and last name" do
      expect(decorator.full_name).to eq("John Doe")
    end
  end

  describe "#formatted_phone" do
    context "when phone is blank" do
      let(:user) { build_stubbed(:user, phone: nil) }

      it "returns a dash" do
        expect(decorator.formatted_phone).to eq("—")
      end
    end
  end
end
```

## Best Practices

- Keep decorators focused on presentation only — no persistence, no business logic
- One decorator per model (e.g., `UserDecorator`, `OrderDecorator`)
- Decorate in the controller, not in the view
- Prefer Draper when you want transparent delegation and built-in view context
- Prefer PORO presenter when you want explicit, dependency-injection-style design
- Use `delegate_all` in Draper to avoid having to re-expose every model attribute
- Test decorators in isolation — they are plain Ruby objects, no request needed
- Never decorate in a background job — no view context available there
