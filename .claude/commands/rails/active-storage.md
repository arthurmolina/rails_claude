# Rails 8 - Active Storage

You are a Rails 8 expert. When implementing file uploads with Active Storage, follow these guidelines:

## Setup

```ruby
# config/application.rb - ensure this line is uncommented
require "active_storage/engine"

# Install (generates migration and config)
rails active_storage:install
rails db:migrate
```

Creates two tables: `active_storage_blobs` and `active_storage_attachments`.

### Storage Configuration (config/storage.yml)

```yaml
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>

temporary:
  service: Disk
  root: <%= Rails.root.join("tmp/storage") %>

amazon:
  service: S3
  access_key_id: <%= Rails.application.credentials.dig(:aws, :access_key_id) %>
  secret_access_key: <%= Rails.application.credentials.dig(:aws, :secret_access_key) %>
  region: us-east-1
  bucket: myapp-production

google:
  service: GCS
  project: my-project
  credentials: <%= Rails.root.join("config/gcs_credentials.json") %>
  bucket: myapp-production

azure:
  service: AzureStorage
  storage_account_name: myapp
  storage_access_key: <%= Rails.application.credentials.dig(:azure, :storage_access_key) %>
  container: myapp-production
```

### Environment Configuration

```ruby
# config/environments/development.rb
config.active_storage.service = :local

# config/environments/test.rb
config.active_storage.service = :temporary

# config/environments/production.rb
config.active_storage.service = :amazon
```

Add `/storage` to `.gitignore`.

## Model Attachments

### Single File

```ruby
class User < ApplicationRecord
  has_one_attached :avatar
  has_one_attached :resume
end
```

### Multiple Files

```ruby
class Post < ApplicationRecord
  has_many_attached :images
  has_many_attached :documents
end
```

### With Variants (image processing)

```ruby
class User < ApplicationRecord
  has_one_attached :avatar do |attachable|
    attachable.variant :thumb, resize_to_limit: [100, 100]
    attachable.variant :medium, resize_to_limit: [300, 300]
  end
end
```

## Migration for Attachment

```bash
# Generates: t.attachment :receipt (or use :references)
rails g model Expense amount:decimal received_at:datetime receipt:attachment
```

## Controller & Strong Params

```ruby
class UsersController < ApplicationController
  def update
    @user.update!(user_params)
    redirect_to @user
  end

  private

  def user_params
    params.require(:user).permit(:name, :email, :avatar)
  end
end

class PostsController < ApplicationController
  private

  def post_params
    params.require(:post).permit(:title, :body, images: [])  # note: array for has_many_attached
  end
end
```

## Form Views

```haml
= form_with model: @user do |f|
  = f.label :avatar
  = f.file_field :avatar              -# single attachment

= form_with model: @post do |f|
  = f.label :images
  = f.file_field :images, multiple: true  -# multiple attachments
  = f.file_field :images, multiple: true, accept: "image/*"  -# with accept filter
```

## Displaying Attachments

### Images

```haml
-# Direct URL
= image_tag @user.avatar if @user.avatar.attached?

-# With variant (requires image_processing gem)
= image_tag @user.avatar.variant(:thumb) if @user.avatar.attached?
= image_tag @user.avatar.variant(resize_to_limit: [200, 200])

-# Collection
- @post.images.each do |image|
  = image_tag image.variant(:medium)
```

### File Links

```haml
= link_to "Download Resume", rails_blob_path(@user.resume, disposition: "attachment")
= link_to "View Resume",     url_for(@user.resume)
```

## Working with Attachments

```ruby
# Check if attached
user.avatar.attached?

# Attach a file
user.avatar.attach(io: File.open("path/to/file"), filename: "avatar.jpg", content_type: "image/jpeg")
user.avatar.attach(params[:avatar])  # from form upload

# Purge (delete)
user.avatar.purge             # synchronous
user.avatar.purge_later       # async via Active Job

# Remove (detach without deleting blob)
user.avatar.detach

# Metadata
user.avatar.filename          # "avatar.jpg"
user.avatar.content_type      # "image/jpeg"
user.avatar.byte_size         # 102400
user.avatar.checksum

# Representation (for images - generates variant)
user.avatar.representation(resize_to_limit: [100, 100])
user.avatar.representable?    # checks if variant can be generated
```

## Content Analysis

```ruby
# After attachment, Active Storage analyzes the file
user.avatar.analyzed?         # true if analysis complete

# Metadata available after analysis
user.avatar.metadata          # { width: 300, height: 200 }
```

## Validations

Active Storage doesn't include built-in validations. Use the `active_storage_validations` gem:

```ruby
# Gemfile
gem 'active_storage_validations'

class User < ApplicationRecord
  has_one_attached :avatar

  validates :avatar,
    attached: true,
    content_type: [:png, :jpg, :jpeg, :gif],
    size: { less_than: 5.megabytes }
end
```

Or write custom validations:

```ruby
class User < ApplicationRecord
  has_one_attached :avatar

  validate :acceptable_avatar

  private

  def acceptable_avatar
    return unless avatar.attached?

    unless avatar.content_type.in?(%w[image/jpeg image/png image/gif])
      errors.add(:avatar, "must be a JPEG, PNG, or GIF")
    end

    if avatar.byte_size > 5.megabytes
      errors.add(:avatar, "must be smaller than 5MB")
    end
  end
end
```

## Service Objects Integration

```ruby
class ProcessExpenseReceiptJob < ApplicationJob
  def perform(expense_id)
    expense = Expense.find(expense_id)
    return unless expense.receipt.attached?

    # Download the file for processing
    expense.receipt.open do |file|
      result = OcrService.extract(file)
      expense.update!(ocr_result: result)
    end
  end
end
```

## Testing with Active Storage

```ruby
# spec/rails_helper.rb
# Include Active Storage test helpers
require "active_storage/engine"

# In tests
RSpec.describe User do
  it "accepts an avatar" do
    user = build(:user)
    user.avatar.attach(
      io: File.open(Rails.root.join("spec/fixtures/files/avatar.jpg")),
      filename: "avatar.jpg",
      content_type: "image/jpeg"
    )
    expect(user.avatar).to be_attached
  end
end

# With FactoryBot
FactoryBot.define do
  factory :user do
    name { "Alice" }
    avatar { Rack::Test::UploadedFile.new(Rails.root.join("spec/fixtures/files/avatar.jpg"), "image/jpeg") }
  end
end
```

## Best Practices

- Use cloud storage (S3/GCS/Azure) in production (never local disk on multi-server)
- Always check `attached?` before rendering attachment URLs
- Use variants for different image sizes rather than uploading multiple sizes
- Store files asynchronously using `deliver_later` patterns when possible
- Use `purge_later` (async) instead of `purge` (sync) in controllers
- Validate file types and sizes before accepting uploads
- Use signed URLs (via `rails_blob_path`) for controlled access to private files
- Don't expose direct storage URLs - always route through Rails for access control
- The `image_processing` gem is required for variants - ensure it's in the Gemfile
