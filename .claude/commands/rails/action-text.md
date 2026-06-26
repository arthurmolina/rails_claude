# Rails 8 - Action Text (Rich Text)

You are a Rails 8 expert. When implementing rich text editing, use Action Text following these conventions:

## What is Action Text?

Action Text brings rich text content and editing to Rails via the Trix editor. It handles storage (backed by Active Storage), rendering, and embedded attachments.

## Setup

```bash
rails action_text:install
rails db:migrate
```

This generates the `action_text_rich_texts` table and adds the JavaScript and stylesheet imports.

```ruby
# Gemfile (added automatically by install)
gem "image_processing", ">= 1.2"
```

```javascript
// app/javascript/application.js
import "trix"
import "@rails/actiontext"
```

```css
/* app/assets/stylesheets/application.css */
/*= require trix */
```

## Model Declaration

```ruby
class Article < ApplicationRecord
  has_rich_text :body
  has_rich_text :summary  # multiple rich text fields
end
```

This stores content in the `action_text_rich_texts` table, not in the articles table itself.

## Controller & Strong Params

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)
    if @article.save
      redirect_to @article
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def article_params
    params.require(:article).permit(:title, :body)
  end
end
```

Note: permit `:body` as a scalar — not `:body_attributes`.

## Views

### Editor (Form)

```haml
= form_with model: @article do |f|
  = f.label :title
  = f.text_field :title

  = f.label :body
  = f.rich_text_area :body

  = f.submit
```

`f.rich_text_area` renders the Trix editor.

### Displaying Rich Text

```haml
-# Renders safe HTML with embedded attachments
= @article.body

-# Check if content exists
- if @article.body.present?
  = @article.body

-# Plain text version (no HTML tags)
%p= @article.body.to_plain_text
```

## Embedded Attachments

Action Text can embed Active Storage attachments (images, files) directly inside rich text.

### Attaching Images

The Trix editor supports drag-and-drop image uploads out of the box when Action Text is set up.

### Custom Attachable Objects

Any model can be embedded into rich text as a "sgid" (signed global ID) attachment:

```ruby
# app/models/person.rb
class Person < ApplicationRecord
  include ActionText::Attachable

  def to_rich_text_attributes
    { sgid: to_sgid.to_s, content_type: "application/octet-stream" }
  end

  def to_trix_content_attachment_partial_path
    "people/trix_content_attachment"
  end
end
```

```haml
-# app/views/people/_trix_content_attachment.html.haml
%span= person.name
```

## Content Sanitization

Action Text uses an allow-list sanitizer. To customize:

```ruby
# config/application.rb
config.action_text.sanitizer_allowed_tags    = %w[strong em a div p ul ol li]
config.action_text.sanitizer_allowed_attributes = %w[href class]
```

## Eager Loading

To avoid N+1 queries when listing records with rich text:

```ruby
# In controller
def index
  @articles = Article.all.with_rich_text_body.with_attached_images
end

# Or combine
@articles = Article.with_rich_text_body_and_embeds
```

## Validations

Action Text integrates with Active Model validations:

```ruby
class Article < ApplicationRecord
  has_rich_text :body
  validates :body, presence: true
end
```

The rich text field delegates presence checks to the underlying content.

## Rendering Outside Views

```ruby
# In mailers or background jobs
ActionText::RichText.new(body: "<p>Hello</p>").to_s
```

## I18n for the Trix Toolbar

```javascript
// app/javascript/trix_config.js
Trix.config.lang.bold       = "Bold"
Trix.config.lang.italic     = "Italic"
Trix.config.lang.link       = "Link"
Trix.config.lang.attachFiles = "Attach Files"
```

## Customizing Trix Toolbar

```javascript
// app/javascript/application.js
import "trix"
import "@rails/actiontext"

addEventListener("trix-initialize", function(event) {
  const { toolbarElement } = event.target
  // Remove heading button
  const headingButton = toolbarElement.querySelector("[data-trix-attribute=heading1]")
  headingButton?.remove()
})
```

## Custom Rendering

Override how Action Text renders content by creating the view:

```haml
-# app/views/action_text/contents/_content.html.haml
= content.body
```

Override attachment rendering:

```haml
-# app/views/action_text/attachments/_content_attachment.html.haml
-# Used for non-image attachments inside rich text
%figure.attachment
  = image_tag attachment.url if attachment.image?
  %figcaption= attachment.caption
```

## Testing

```ruby
RSpec.describe Article do
  describe "validations" do
    it "requires a body" do
      article = build(:article, body: nil)
      expect(article).not_to be_valid
    end
  end

  describe "#body" do
    it "stores and retrieves rich text" do
      article = create(:article, body: "<strong>Hello</strong>")
      expect(article.reload.body.to_s).to include("<strong>Hello</strong>")
    end

    it "has a plain text version" do
      article = create(:article, body: "<p>Hello <strong>World</strong></p>")
      expect(article.body.to_plain_text).to eq("Hello World")
    end
  end
end
```

## Best Practices

- Always call `with_rich_text_<field>` in the controller when listing to avoid N+1
- Use `.to_plain_text` for search indexing, emails, and summaries — never parse HTML manually
- Store rich text in `has_rich_text` columns, not in regular `:text` database columns
- Restrict the Trix toolbar in your `trix-initialize` handler if you want a simpler editor
- Use content sanitization to prevent XSS — Action Text sanitizes by default
- Validate presence with standard `validates :body, presence: true` — it just works
- Avoid using `body.body.to_s` for display — use `= @article.body` directly in views (auto-renders HTML safely)
