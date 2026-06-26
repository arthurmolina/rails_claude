# Rails 8 - Hotwire (Turbo + Stimulus)

You are a Rails 8 expert. Hotwire is the default frontend stack in Rails 8. It consists of Turbo (page updates without full reloads) and Stimulus (lightweight JavaScript controllers).

## Setup

Hotwire is included by default in new Rails 8 apps:

```bash
rails new myapp  # Turbo + Stimulus included automatically
```

```ruby
# Gemfile
gem "turbo-rails"
gem "stimulus-rails"
```

```bash
rails turbo:install
rails stimulus:install
```

## Turbo Drive

Turbo Drive intercepts link clicks and form submissions, replacing the `<body>` via fetch — no full page reload.

### Disabling Turbo Drive

```haml
-# Disable on a single link
= link_to "Download PDF", report_path(@report), data: { turbo: false }

-# Disable on a form
= form_with model: @user, data: { turbo: false } do |f|
```

### Turbo Drive Cache

```haml
-# Prevent this page from being cached by Turbo
%meta{ name: "turbo-cache-control", content: "no-cache" }

-# Reload on revisit (e.g., list pages that may have changed)
%meta{ name: "turbo-cache-control", content: "no-preview" }
```

## Turbo Frames

Turbo Frames scope updates to a specific part of the page. Only the matching frame is replaced.

### Basic Frame

```haml
-# app/views/products/index.html.haml
= turbo_frame_tag "products" do
  - @products.each do |product|
    = render product

= link_to "Filter by Category", products_path(category: "tables"),
          data: { turbo_frame: "products" }
```

```haml
-# app/views/products/_product.html.haml
= turbo_frame_tag dom_id(product) do
  %h3= product.name
  = link_to "Edit", edit_product_path(product)
```

### Inline Editing with Frames

```haml
-# app/views/products/show.html.haml
= turbo_frame_tag "product_name" do
  %h1= @product.name
  = link_to "Edit", edit_product_path(@product)

-# app/views/products/edit.html.haml
= turbo_frame_tag "product_name" do
  = form_with model: @product do |f|
    = f.text_field :name
    = f.submit "Save"
```

### Lazy Loading Frames

```haml
-# Load the frame content only when it comes into view
= turbo_frame_tag "recent_orders", src: recent_orders_path, loading: :lazy do
  %p.loading Loading recent orders...
```

```ruby
# Controller handles the turbo_frame request
def recent_orders
  @orders = current_user.orders.recent.limit(5)
  render partial: "orders/list"
end
```

## Turbo Streams

Turbo Streams update multiple parts of the page at once, delivered over HTTP or WebSocket.

### Seven Stream Actions

| Action | Effect |
|--------|--------|
| `append` | Add to end of target |
| `prepend` | Add to beginning of target |
| `replace` | Replace the entire target element |
| `update` | Replace only the target's content (innerHTML) |
| `remove` | Remove the target element |
| `before` | Insert before the target |
| `after` | Insert after the target |

### Responding with Turbo Streams (HTTP)

```ruby
# app/controllers/products_controller.rb
def create
  @product = Product.new(product_params)

  if @product.save
    respond_to do |format|
      format.turbo_stream
      format.html { redirect_to products_path }
    end
  else
    render :new, status: :unprocessable_entity
  end
end
```

```haml
-# app/views/products/create.turbo_stream.haml
= turbo_stream.prepend "products", @product
= turbo_stream.update "product_count", @products.count.to_s
```

### Inline Stream Helpers

```ruby
# app/controllers/products_controller.rb
def destroy
  @product = Product.find(params[:id])
  @product.destroy

  respond_to do |format|
    format.turbo_stream { render turbo_stream: turbo_stream.remove(@product) }
    format.html { redirect_to products_path }
  end
end
```

### Broadcasting Streams (WebSocket / ActionCable)

```ruby
# app/models/message.rb
class Message < ApplicationRecord
  belongs_to :chat_room
  after_create_commit -> { broadcast_append_to chat_room }
end
```

```haml
-# app/views/chat_rooms/show.html.haml
= turbo_stream_from @chat_room

#messages
  = render @chat_room.messages
```

```haml
-# app/views/messages/_message.html.haml
%div{ id: dom_id(message) }
  %strong= message.user.name
  %p= message.body
```

### Broadcast Methods

```ruby
class Notification < ApplicationRecord
  belongs_to :user

  after_create_commit -> {
    broadcast_append_to user, target: "notifications"
  }

  after_destroy_commit -> {
    broadcast_remove_to user
  }

  after_update_commit -> {
    broadcast_replace_to user
  end
end
```

## Stimulus

Stimulus is a lightweight JavaScript framework that connects controllers to DOM elements via HTML attributes.

### Controller File

```javascript
// app/javascript/controllers/counter_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["count"]
  static values  = { step: { type: Number, default: 1 } }

  connect() {
    this.count = 0
  }

  increment() {
    this.count += this.stepValue
    this.countTarget.textContent = this.count
  }

  decrement() {
    this.count -= this.stepValue
    this.countTarget.textContent = this.count
  }
}
```

### Connecting Controller in View (Haml)

```haml
%div{ data: { controller: "counter", "counter-step-value": 2 } }
  %button{ data: { action: "counter#decrement" } } -
  %span{ data: { "counter-target": "count" } } 0
  %button{ data: { action: "counter#increment" } } +
```

### Stimulus Targets

```javascript
// Multiple targets
static targets = ["input", "output", "error"]

// In methods
this.inputTarget          // first match
this.inputTargets         // all matches (array)
this.hasInputTarget       // boolean

this.outputTarget.textContent = this.inputTarget.value
```

### Stimulus Values

```javascript
static values = {
  url:      String,
  count:    { type: Number, default: 0 },
  enabled:  { type: Boolean, default: true }
}

// Called when a value changes
urlValueChanged(value, previousValue) {
  console.log(`URL changed from ${previousValue} to ${value}`)
}
```

### Stimulus Actions

```haml
-# click is default for buttons
%button{ data: { action: "counter#increment" } } +

-# Explicit event name
%input{ data: { action: "input->search#query" } }

-# Multiple actions
%form{ data: { action: "submit->form#save keydown->form#autoSave" } }

-# Action with options
%button{ data: { action: "click->modal#open:prevent" } } Open
```

### Common Stimulus Patterns

#### Toggle visibility

```javascript
// app/javascript/controllers/toggle_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["content"]
  static classes = ["hidden"]

  toggle() {
    this.contentTargets.forEach(el => el.classList.toggle(this.hiddenClass))
  }
}
```

```haml
%div{ data: { controller: "toggle", "toggle-hidden-class": "hidden" } }
  %button{ data: { action: "toggle#toggle" } } Toggle
  %div{ data: { "toggle-target": "content" } } Hidden content
```

#### Auto-submit form

```javascript
// app/javascript/controllers/autosubmit_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  submit() {
    this.element.requestSubmit()
  }
}
```

```haml
= form_with url: products_path, data: { controller: "autosubmit", turbo_frame: "products" } do |f|
  = f.select :category, Category.all.map { |c| [c.name, c.id] },
             {}, data: { action: "change->autosubmit#submit" }
```

### Registering Controllers

```javascript
// app/javascript/controllers/index.js
import { application } from "controllers/application"
import { eagerLoadControllersFrom } from "@hotwired/stimulus-loading"

// Auto-register all controllers in this directory
eagerLoadControllersFrom("controllers", application)
```

Or register individually:

```javascript
import CounterController from "./counter_controller"
application.register("counter", CounterController)
```

## Turbo Morphing (Rails 8)

Rails 8 adds page morphing — refresh without a full replacement:

```ruby
# In any controller action
def update
  @product.update!(product_params)
  redirect_to @product, notice: "Saved."
end
```

```haml
-# Opt into morphing for this page
%meta{ name: "turbo-refresh-method", content: "morph" }
%meta{ name: "turbo-refresh-scroll", content: "preserve" }
```

## Best Practices

- Use Turbo Frames for scoped in-place updates (forms, modals, pagination)
- Use Turbo Streams for multi-target updates or real-time broadcast (chat, notifications)
- Keep Stimulus controllers small and focused on one behavior
- Use `data-*` attributes to pass server data to Stimulus — avoid inline JavaScript
- Use `broadcast_*` model callbacks for real-time features (chat, live dashboards)
- Respond with both `turbo_stream` and `html` formats — the HTML fallback is important
- Use `dom_id(@record)` for consistent element IDs that Turbo can target
- Avoid mixing Turbo Streams with full page redirects on the same action
