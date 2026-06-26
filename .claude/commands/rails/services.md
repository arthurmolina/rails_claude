# Rails 8 - Service Layer (Business Logic)

You are a Rails 8 expert. When implementing business logic, follow these guidelines.

## Core Principle: Business Logic Does NOT Go in Active Records

Active Records exist to model database tables. The "fat model" approach puts business logic in the most widely-used classes, which maximizes the blast radius of any bug. Instead, isolate business logic in a **service layer**.

> A Service Layer defines an application's boundary and its set of available operations from the perspective of interfacing client layers. It encapsulates the application's business logic, controlling transactions and coordinating responses in the implementation of its operations.
> — Martin Fowler, *Patterns of Enterprise Application Architecture*

## Service Class Structure

Services are **stateless classes named for the domain concept** they implement, with **explicitly-named instance methods**:

```ruby
# app/services/widget_creator.rb
class WidgetCreator
  def create_widget(widget_params)
    widget = Widget.new(widget_params)
    widget.save

    if widget.valid?
      PostWidgetCreationJob.perform_async(widget.id)
      Result.new(created: true, widget: widget)
    else
      Result.new(created: false, widget: widget)
    end
  end

  class Result
    attr_reader :widget

    def initialize(created:, widget:)
      @created = created
      @widget  = widget
    end

    def created?
      @created
    end
  end
end
```

Usage in controller:
```ruby
result = WidgetCreator.new.create_widget(widget_params)
if result.created?
  redirect_to widget_path(result.widget)
else
  @widget = result.widget
  render :new, status: :unprocessable_entity
end
```

## File Location

```
app/services/
app/services/widget_creator.rb
app/services/widget_editor.rb
app/services/fresh_widget_locator.rb
```

## Naming Convention

- Class name: a **noun** describing the domain concept — `WidgetCreator`, `WidgetEditor`, `PaymentCharger`
- Method name: a **verb** describing the operation — `create_widget`, `edit_widget`, `charge_payment`
- Yes, this produces code like `WidgetCreator.new.create_widget(...)`. That's intentional — it's explicit.

## Method Parameters

Methods receive **data and context**, not injected services:

```ruby
class WidgetEditor
  def edit_widget(widget, widget_params)
    widget.update(widget_params)

    if widget.valid?
      # check manufacturer, trigger notifications, etc.
      notify_if_needed(widget)
    end

    widget
  end

  private

  def notify_if_needed(widget)
    # third party or other services are called directly — no injection needed
    AdminMailer.widget_edited(widget).deliver_later if widget.manufacturer.notify_on_edit?
  end
end
```

- **Active Records**: refer to them directly — `Widget`, `Manufacturer`, `AdminMailer`. Do not inject them.
- **Data objects**: pass as method arguments — `widget`, `user`, `widget_params`
- **Other services**: inject via constructor only if the caller must configure which implementation to use (rare)

## Rich Result Objects

Return a **specific inner class**, not a boolean or raw Active Record:

```ruby
class WidgetCreator
  def create_widget(widget_params)
    widget = Widget.new(widget_params)
    widget.save

    if widget.valid?
      Result.new(created: true, widget: widget)
    else
      Result.new(created: false, widget: widget)
    end
  end

  class Result
    attr_reader :widget

    def initialize(created:, widget:)
      @created = created
      @widget  = widget
    end

    def created?
      @created
    end
  end
end
```

- Use **past-tense verbs** for result predicates: `created?`, `charged?`, `updated?`
- Include the Active Record in the result so callers can access validation errors
- Result classes should be **specific, not generic** — do not share a single `ServiceResult` class across all services
- Do not return a result at all if the caller doesn't need one

## Adding a Background Job Later

Business logic is easy to move to a background job because it's isolated:

```ruby
class WidgetEditor
  def edit_widget(widget, widget_params)
    widget.update(widget_params)

    if widget.valid?
      # Moved to background job — minimal change here
      PostWidgetEditJob.perform_async(widget.id)
    end

    widget
  end

  def post_widget_edit(widget)
    # logic that now runs in the background
    AdminMailer.widget_edited(widget).deliver_now if widget.manufacturer.notify_on_edit?
    InventoryReport.create!(widget: widget)
  end
end

# app/jobs/post_widget_edit_job.rb
class PostWidgetEditJob < ApplicationJob
  def perform(widget_id)
    widget = Widget.find(widget_id)
    WidgetEditor.new.post_widget_edit(widget)
  end
end
```

## Testing Services

Services are plain Ruby objects — easy to test in isolation:

```ruby
# spec/services/widget_creator_spec.rb
RSpec.describe WidgetCreator do
  let(:manufacturer) { create(:manufacturer) }

  describe "#create_widget" do
    context "with valid params" do
      let(:params) { { name: "Stembolt", manufacturer_id: manufacturer.id } }

      it "creates the widget" do
        result = WidgetCreator.new.create_widget(params)
        expect(result.created?).to be true
        expect(result.widget).to be_persisted
      end

      it "enqueues the post-creation job" do
        expect {
          WidgetCreator.new.create_widget(params)
        }.to change(PostWidgetCreationJob.jobs, :size).by(1)
      end
    end

    context "with invalid params" do
      let(:params) { { name: "", manufacturer_id: manufacturer.id } }

      it "returns a failed result with the widget" do
        result = WidgetCreator.new.create_widget(params)
        expect(result.created?).to be false
        expect(result.widget.errors[:name]).to be_present
      end
    end
  end
end
```

## Patterns to AVOID

### Do NOT use the "Service Object" / Command Pattern (`.call`)

```ruby
# AVOID - this is the command pattern, not a service layer
class CreateWidgetService
  def initialize(widget_params)
    @widget_params = widget_params
  end

  def call
    # ...
  end
end

CreateWidgetService.new(widget_params).call
```

**Why to avoid it:**
- Having all core logic invoked with the same method name (`call`) is confusing
- Cannot share code via private methods easily — only one public method allowed
- Collecting params in `initialize` and using them in `call` splits logic for no benefit
- Background jobs already implement the command pattern in Rails — you don't need a second one

### Do NOT use class methods

```ruby
# AVOID - class methods close doors to future state
class WidgetCreator
  def self.create_widget(widget_params)
    # ...
  end
end
```

Use instance methods. The `.new` call is not a burden.

### Do NOT inject everything via dependency injection

```ruby
# AVOID - obscures reality, not needed in Ruby
class WidgetCreator
  def initialize(widget_repository:, notifier:, tax_service:)
    @widget_repository = widget_repository
    @notifier = notifier
    @tax_service = tax_service
  end
end
```

This code implies flexibility that doesn't exist, forces callers to manage construction, and makes behavior harder to understand. Reference Rails-managed classes and third-party libraries directly. Inject only when the caller genuinely needs to configure which implementation to use.

## Best Practices

- One service class per domain concept or use case
- Instance methods with explicit, verb-based names (not `call`)
- Accept data/context as method arguments; reference infrastructure directly
- Return rich result inner classes when callers need to know what happened
- Keep the internals flexible — private methods, sub-methods, whatever reveals behavior best
- Behavior-revealing code is the priority — clarity over elegance
- New code goes in a new method or class rather than modifying existing ones
