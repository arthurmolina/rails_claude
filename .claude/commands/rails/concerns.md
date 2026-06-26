# Rails 8 - Concerns (ActiveSupport::Concern)

You are a Rails 8 expert. When implementing shared behavior across models or controllers, use concerns following these conventions:

## What is a Concern?

A module that uses `ActiveSupport::Concern` to cleanly share behavior across multiple models or controllers. It handles the common Ruby module complexity (class methods + instance methods + hooks) without boilerplate.

## When to Use

- Multiple models share the same set of methods, validations, or callbacks
- A model file is growing too large and a distinct chunk of behavior can be extracted
- Multiple controllers share the same before_actions, helper methods, or rescue blocks

**Do NOT use for:**
- One-off logic that belongs in a single model — don't over-abstract
- Business logic that should be in a service object
- Presentation logic that belongs in a decorator

## Basic Structure

```ruby
# app/models/concerns/auditable.rb
module Auditable
  extend ActiveSupport::Concern

  included do
    # Runs in the context of the including class
    belongs_to :created_by, class_name: "User", optional: true
    belongs_to :updated_by, class_name: "User", optional: true

    before_create { self.created_by = Current.user }
    before_save   { self.updated_by = Current.user }
  end

  # Instance methods
  def audit_summary
    "Created by #{created_by&.email}, last updated by #{updated_by&.email}"
  end

  # Class methods via class_methods block
  class_methods do
    def created_by_user(user)
      where(created_by: user)
    end
  end
end
```

```ruby
# app/models/order.rb
class Order < ApplicationRecord
  include Auditable
end
```

## File Locations

```
app/models/concerns/       # Model concerns
app/controllers/concerns/  # Controller concerns
```

Rails autoloads both directories.

## Common Model Concern Examples

### Soft Deletion

```ruby
# app/models/concerns/soft_deletable.rb
module SoftDeletable
  extend ActiveSupport::Concern

  included do
    scope :active,   -> { where(deleted_at: nil) }
    scope :deleted,  -> { where.not(deleted_at: nil) }

    default_scope { active }
  end

  def soft_delete!
    update!(deleted_at: Time.current)
  end

  def restore!
    update!(deleted_at: nil)
  end

  def deleted?
    deleted_at.present?
  end

  class_methods do
    def with_deleted
      unscoped
    end
  end
end
```

### Taggable

```ruby
# app/models/concerns/taggable.rb
module Taggable
  extend ActiveSupport::Concern

  included do
    has_many :taggings, as: :taggable, dependent: :destroy
    has_many :tags, through: :taggings

    scope :tagged_with, ->(name) {
      joins(:tags).where(tags: { name: name })
    }
  end

  def tag_list
    tags.pluck(:name).join(", ")
  end

  def tag_list=(names)
    self.tags = names.split(",").map(&:strip).map { |n| Tag.find_or_create_by!(name: n) }
  end
end
```

### Searchable (Sunspot / Solr)

```ruby
# app/models/concerns/searchable.rb
module Searchable
  extend ActiveSupport::Concern

  included do
    searchable do
      text :name, boost: 2.0
      text :description
      integer :category_id
      boolean :active
    end
  end
end
```

### HubSpot Sync

```ruby
# app/models/concerns/hubspotable.rb
module Hubspotable
  extend ActiveSupport::Concern

  included do
    after_commit :sync_to_hubspot, on: [:create, :update]
  end

  def sync_to_hubspot
    HubspotSyncJob.perform_later(self.class.name, id)
  end
end
```

## Controller Concerns

```ruby
# app/controllers/concerns/paginatable.rb
module Paginatable
  extend ActiveSupport::Concern

  included do
    helper_method :current_page, :per_page
  end

  def current_page
    (params[:page] || 1).to_i
  end

  def per_page
    [(params[:per_page] || 25).to_i, 100].min
  end
end
```

```ruby
# app/controllers/concerns/authenticatable.rb
module Authenticatable
  extend ActiveSupport::Concern

  included do
    before_action :require_authentication!
  end

  private

  def require_authentication!
    redirect_to login_path, alert: "Please sign in." unless current_user
  end
end
```

```ruby
class ProductsController < ApplicationController
  include Paginatable
  include Authenticatable
end
```

## Dependency Between Concerns

If concern A depends on concern B, include B in A:

```ruby
module Publishable
  extend ActiveSupport::Concern

  included do
    include Auditable  # depends on Auditable
    scope :published, -> { where(published: true) }
  end
end
```

## Testing Concerns

Test concerns in isolation using a dummy class:

```ruby
# spec/models/concerns/soft_deletable_spec.rb
RSpec.describe SoftDeletable do
  let(:model_class) do
    Class.new(ApplicationRecord) do
      self.table_name = "products"
      include SoftDeletable
    end
  end

  let(:record) { model_class.create!(name: "Test") }

  describe "#soft_delete!" do
    it "sets deleted_at" do
      expect { record.soft_delete! }.to change { record.deleted_at }.from(nil)
    end
  end

  describe "#restore!" do
    it "clears deleted_at" do
      record.soft_delete!
      expect { record.restore! }.to change { record.deleted_at }.to(nil)
    end
  end
end
```

## Best Practices

- Name concerns after what they add: `Auditable`, `Taggable`, `Searchable`, `Hubspotable`
- One concern = one cohesive responsibility
- Keep concerns small — if it's getting large, consider a service object instead
- Avoid concerns that depend on each other in complex chains — it becomes hard to trace
- Don't use concerns as a dumping ground to reduce file size — extract only coherent behavior
- Test concerns in isolation with a dummy class, not through every model that includes them
