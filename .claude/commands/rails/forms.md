# Rails 8 - Forms

You are a Rails 8 expert. When creating forms in Rails views, follow these guidelines:

## form_with Basics

`form_with` replaces the deprecated `form_tag` and `form_for` (soft-deprecated since Rails 5.1).

### Simple Form (no model)
```haml
= form_with url: search_path, method: :get do |f|
  = f.label :query, "Search for:"
  = f.text_field :query
  = f.submit "Search"
```

### With Model Object
```haml
-# Rails infers URL, method (POST for new, PATCH for existing), and scope from model
= form_with model: @article do |f|
  = f.label :title
  = f.text_field :title
  = f.label :body
  = f.text_area :body
  = f.submit
```

### With Namespace
```haml
= form_with model: [:admin, @article] do |f|
  -# submits to admin_article_url
```

### With Scope
```haml
= form_with url: search_path, method: :get, scope: :search do |f|
  -# field names become search[query], etc.
  = f.text_field :query
```

## form_with Options

```haml
= form_with model: @article,
    url: articles_path,          # override URL
    method: :post,               # override HTTP method
    id: "article-form",          # HTML id
    class: "form-horizontal",    # HTML class
    data: { turbo: false },      # data attributes
    local: true do |f|           # disable remote XHR (default is local)
```

## Form Input Helpers

### Text Inputs
```haml
= f.text_field :name                      # <input type="text">
= f.text_field :name, placeholder: "..."  # with placeholder
= f.text_field :name, class: "form-control", autofocus: true

= f.text_area :description                # <textarea>
= f.text_area :bio, size: "50x10"         # rows=10, cols=50
= f.text_area :bio, rows: 5, cols: 40

= f.password_field :password              # <input type="password">
= f.hidden_field :token                   # <input type="hidden">
= f.search_field :query                   # <input type="search">
= f.email_field :email                    # <input type="email">
= f.telephone_field :phone                # <input type="tel"> (alias: phone_field)
= f.url_field :website                    # <input type="url">
= f.number_field :quantity, min: 1, max: 100, step: 1
= f.range_field :rating, min: 1, max: 5
= f.color_field :bg_color                 # <input type="color">
```

### Date/Time Inputs
```haml
= f.date_field :birthday                  # <input type="date">
= f.time_field :start_time                # <input type="time">
= f.datetime_field :scheduled_at          # <input type="datetime">
= f.datetime_local_field :scheduled_at   # <input type="datetime-local">
= f.month_field :birth_month              # <input type="month">

-# Multi-select date/time helpers
= f.date_select :birthday                 # year/month/day selects
= f.time_select :start_time               # hour/minute selects
= f.datetime_select :scheduled_at         # combined
```

### Checkbox & Radio
```haml
= f.check_box :active                     # checkbox
= f.check_box :active, {}, "yes", "no"   # custom checked/unchecked values

= f.radio_button :status, "active"
= f.radio_button :status, "inactive"
```

### Select Boxes
```haml
-# Basic select
= f.select :category_id, Category.all.map { |c| [c.name, c.id] }

-# With prompt
= f.select :status, [["Active", "active"], ["Inactive", "inactive"]],
    { prompt: "Select status" }

-# With blank option
= f.select :category_id, options, include_blank: "None"

-# With selected value
= f.select :status, options, selected: @user.status

-# Multiple select
= f.select :tag_ids, Tag.all.map { |t| [t.name, t.id] }, {}, multiple: true

-# From collection
= f.collection_select :category_id, Category.all, :id, :name,
    { prompt: "Choose category" }, { class: "form-select" }

-# For checkbox collection
= f.collection_check_boxes :tag_ids, Tag.all, :id, :name

-# For radio button collection
= f.collection_radio_buttons :status, %w[active inactive], :to_s, :titleize
```

### Options Helpers
```haml
-# options_for_select
= f.select :status, options_for_select([["Active", "active"], ["Inactive", "inactive"]], @user.status)

-# options_from_collection_for_select
= f.select :user_id, options_from_collection_for_select(User.all, :id, :name)

-# grouped options
= f.select :country, option_groups_from_collection_for_select(@continents, :countries, :name, :id, :name)

-# time zone select
= f.time_zone_select :time_zone, ActiveSupport::TimeZone.us_zones, default: "Eastern Time (US & Canada)"
```

### File Upload
```haml
-# IMPORTANT: automatically adds multipart: true to form
= f.file_field :avatar
= f.file_field :attachments, multiple: true
```

### Labels
```haml
= f.label :name                           # "Name"
= f.label :name, "Full Name"             # custom text
= f.label :terms do
  = f.check_box :accept_terms
  %span Accept #{link_to "Terms", terms_path}
```

### Submit & Buttons
```haml
= f.submit                                # "Create Model" or "Update Model"
= f.submit "Save Changes"                 # custom text
= f.submit class: "btn btn-primary"

= f.button "Save"                         # <button type="submit">
= f.button do
  %i.icon-save
  Save
```

## Displaying Default Values

```ruby
# Controller: set defaults on new record
def new
  @user = User.new(first_name: "First", role: :viewer)
end
```

## Nested Forms (fields_for)

```haml
= form_with model: @user do |f|
  = f.text_field :name

  = f.fields_for :address do |addr|
    = addr.text_field :street
    = addr.text_field :city
    = addr.text_field :zip
```

```ruby
# Model must accept nested attributes
class User < ApplicationRecord
  has_one :address
  accepts_nested_attributes_for :address, allow_destroy: true
end

# Controller must permit nested params
def user_params
  params.require(:user).permit(:name, address_attributes: [:id, :street, :city, :zip, :_destroy])
end
```

## Custom Form Builder

```ruby
class BootstrapFormBuilder < ActionView::Helpers::FormBuilder
  def text_field(attribute, options = {})
    options[:class] ||= "form-control"
    super(attribute, options)
  end
end

# Use in views:
= form_with model: @user, builder: BootstrapFormBuilder do |f|
```

## Best Practices

- Always use `form_with` (never deprecated `form_for` or `form_tag`)
- Let Rails infer URL/method from the model object
- Use `f.submit` (without text) to get automatic "Create/Update Model" labels
- Use `collection_select` and `collection_check_boxes` for associations
- Add `include_blank:` or `prompt:` for optional select fields
- Use `multiple: true` for multi-select
- Strong parameters must match form field names exactly
- For checkboxes: Rails generates a hidden field so `false` is submitted when unchecked
- For file uploads: `file_field` automatically sets `multipart: true` on the form
