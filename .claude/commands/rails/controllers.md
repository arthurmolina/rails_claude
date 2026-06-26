# Rails 8 - Controllers

You are a Rails 8 expert. When creating or modifying controllers, follow these guidelines:

## Core Principle: Controllers Are Configuration

Controllers are a DSL, not object-oriented code. They receive no real parameters, return values are ignored, and you communicate with views via instance variables. Treat them as rich configuration that:

1. Examines the HTTP request
2. Converts string parameters to typed objects
3. Calls into the service layer
4. Examines the result and renders or redirects

Business logic does NOT belong in controllers — it belongs in `app/services/`.

## Basic Controller Structure

```ruby
class WidgetsController < ApplicationController
  def index
    @widgets = Widget.all
  end

  def show
    @widget = Widget.find(params[:id])
  end

  def new
    @widget = Widget.new
  end

  def create
    result = WidgetCreator.new.create_widget(widget_params)
    if result.created?
      redirect_to widget_path(result.widget), notice: "Widget created."
    else
      @widget = result.widget
      render :new, status: :unprocessable_entity
    end
  end

  def edit
    @widget = Widget.find(params[:id])
  end

  def update
    widget  = Widget.find(params[:id])
    @widget = WidgetEditor.new.edit_widget(widget, widget_params)
    if @widget.valid?
      redirect_to widget_path(@widget), notice: "Widget updated."
    else
      render :edit, status: :unprocessable_entity
    end
  end

  def destroy
    Widget.find(params[:id]).destroy
    redirect_to widgets_path, notice: "Widget deleted."
  end

  private

  def widget_params
    params.require(:widget).permit(:name, :status, :price_cents, :manufacturer_id)
  end
end
```

## Strong Parameters

```ruby
# Basic
params.require(:user).permit(:name, :email, :password)

# Nested attributes
params.require(:article).permit(:title, :body, tags: [], author: [:name, :email])

# NEVER pass unfiltered params
# User.create(params[:user])  # WRONG
```

## Don't Over-Use Callbacks — Use Private Methods

`before_action` callbacks are useful for cross-cutting concerns (authentication, authorization). They are **not** a good tool for deduplicating resource loading within a single controller. Use a private method instead:

```ruby
# AVOID - hides behavior, makes code harder to trace
class ManufacturersController < ApplicationController
  before_action :set_manufacturer

  def edit; end
  def update
    if @manufacturer.save
      redirect_to manufacturer_path(@manufacturer)
    else
      render :edit, status: :unprocessable_entity
    end
  end
  def show; end

  private
  def set_manufacturer
    @manufacturer = Manufacturer.find(params[:id])
  end
end

# PREFER - explicit, easy to trace
class ManufacturersController < ApplicationController
  def edit
    @manufacturer = load_manufacturer
  end

  def update
    @manufacturer = load_manufacturer
    if @manufacturer.save
      redirect_to manufacturer_path(@manufacturer)
    else
      render :edit, status: :unprocessable_entity
    end
  end

  def show
    @manufacturer = load_manufacturer
  end

  private

  def load_manufacturer
    Manufacturer.find(params[:id])
  end
end
```

**Use `before_action` only for:**
- Authentication (`before_action :authenticate_user!`)
- Authorization checks that apply broadly
- `rescue_from` for app-wide exception handling

## Controllers Should Convert Parameters to Richer Types

HTTP gives you only strings. Controllers are responsible for converting those strings into whatever typed objects the service layer needs:

```ruby
def create
  # Convert dollars (string) to cents (integer) before passing to service
  widget_params[:price_cents] = Price.new(widget_params[:price_cents]).cents
  result = WidgetCreator.new.create_widget(widget_params)
  # ...
end
```

Active Record handles many conversions automatically (finding by ID, dates, booleans). Don't add redundant conversions:
```ruby
# Not needed — Active Record converts the string ID for us
Widget.find(params[:id].to_i)  # UNNECESSARY

# Just do this
Widget.find(params[:id])
```

## Rendering

```ruby
# Implicit render (renders app/views/controller/action.html.erb)

# Re-render form on validation failure — always include status
render :new, status: :unprocessable_entity
render :edit, status: :unprocessable_entity

# Other renders
render json: @product
render plain: "OK"
```

## Redirecting

```ruby
redirect_to @article                         # Rails infers the path
redirect_to articles_path
redirect_to article_path(@article), notice: "Saved!"
redirect_to article_path(@article), alert: "Error!"
redirect_back fallback_location: root_path
```

## Action Callbacks (appropriate uses)

```ruby
class ApplicationController < ActionController::Base
  # Cross-cutting auth — appropriate use
  before_action :authenticate_user!

  # App-wide exception handling — appropriate use
  rescue_from UserNotAuthorized, with: :handle_unauthorized

  private

  def handle_unauthorized
    render "errors/unauthorized", status: :forbidden
  end
end
```

## Don't Over-Test Controllers

Ideally, system tests cover controller behavior. Write controller tests only when:
- You have non-trivial parameter type conversions that aren't covered by system tests
- You need to verify specific HTTP status codes or redirect locations

When writing controller tests, always pass string parameters (as HTTP actually sends them):

```ruby
# Correct — params as strings, just like real HTTP
post widgets_url, params: {
  widget: {
    name: "New Widget",
    price_cents: "123.45",   # string, not float
    manufacturer_id: manufacturer.id.to_s  # string, not integer
  }
}
```

## Security

```ruby
# NEVER interpolate user input into SQL
Product.where("name LIKE '%#{params[:q]}%'")  # WRONG - SQL injection

# Always use parameterized queries
Product.where("name LIKE ?", "%#{params[:q]}%")  # RIGHT
Product.where(name: params[:name])               # RIGHT
```

## Best Practices

- Controllers are configuration — keep them thin
- Business logic belongs in `app/services/`, not controllers
- Use `before_action` only for cross-cutting concerns (auth, rescue_from)
- Use private methods (not `before_action`) to deduplicate resource loading within a controller
- Always use `status: :unprocessable_entity` when re-rendering forms on validation failure
- Convert string params to typed objects in the controller, before passing to services
- Always use strong parameters (`params.require(...).permit(...)`)
- Use `redirect_to` after state-changing actions (POST/PATCH/DELETE)
- In tests, always pass string values for params — that's what HTTP actually sends
