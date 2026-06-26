# Rails 8 - Action View & Haml

You are a Rails 8 expert. When creating view templates, use Haml (preferred over ERB) and follow these guidelines:

## Setup

```ruby
# Gemfile
gem 'haml-rails'  # Use haml-rails (not just haml) for generator integration
```

## Haml Syntax Fundamentals

### Elements
```haml
%h1 My Page
%p Hello world
%div.container
%span.label#my-id Content
```

### Classes & IDs (CSS shorthand)
```haml
.container                  # <div class="container">
#main-content               # <div id="main-content">
%article.featured           # <article class="featured">
%p.intro#first-para Text    # <p class="intro" id="first-para">
```

### Multiple Classes
```haml
%article{ class: [@article.visibility, @article.category] }
-# <article class='visible breakingnews'>

-# Conditional class (false/nil values are dropped)
%article{ class: [@article.visibility, @article.breaking? && 'breaking'] }
```

### Attributes
```haml
-# Hash syntax
%a{ href: article_path(@article), title: @article.title } Click

-# HTML syntax
%a(href=article_path(@article) title=@article.title) Click

-# Boolean attributes
%input{ type: 'text', required: true }
%input(type="text" required)

-# Multi-line attributes
%a{ title: @article.title,
    href: article_path(@article) } Title
```

### Ruby Evaluation
```haml
= @article.title              # outputs escaped HTML
!= @article.raw_html          # outputs unescaped HTML (dangerous!)
- if @user.admin?             # executes without output
  .admin-badge Admin

-# Interpolation
%p Hello #{@user.name}!

-# Multi-line Ruby
= link_to "Edit", \
    edit_article_path(@article)
```

### Comments
```haml
/ HTML comment (rendered in output)
-# Haml comment (not rendered)
/[if lt IE 9]
  %script IE-specific script
```

### Doctype
```haml
!!!
-# renders: <!DOCTYPE html>
```

### Empty (self-closing) Tags
Automatic for: area, base, br, col, hr, img, input, link, meta, param

```haml
%br
%hr
%img{ src: "photo.jpg", alt: "Photo" }
```

### Filters
```haml
:markdown
  # Markdown content here

:javascript
  console.log("Hello")

:css
  body { background: red; }

:scss
  $color: red;
  body { background: $color; }
```

## Layouts

### Application Layout (app/views/layouts/application.html.haml)
```haml
!!!
%html
  %head
    %title My App
    = stylesheet_link_tag "application"
    = javascript_include_tag "application"
  %body
    = render "shared/navbar"
    .container
      - flash.each do |type, msg|
        .alert{ class: "alert-#{type}" }= msg
      = yield
    = render "shared/footer"
```

### Named Content Areas
```haml
-# In layout
= yield :sidebar

-# In view template
- content_for :sidebar do
  %nav.sidebar
    = render "shared/side_nav"
```

### Multiple Layouts
```ruby
# In controller
layout "admin"          # all actions
layout "print", only: [:show]
layout false            # no layout
```

## Partials

### Rendering Partials
```haml
-# Simple partial (_nav.html.haml -> shared/nav)
= render "shared/nav"

-# With local variables
= render "article", article: @article

-# Render object (infers partial name from class)
= render @article

-# Render collection
= render @articles              # renders _article.html.haml for each
= render partial: "article", collection: @articles
= render partial: "article", collection: @articles, cached: true  # with caching

-# Collection with separator
= render partial: "article", collection: @articles, spacer_template: "article_divider"
```

### Partial Naming Convention
- Filename starts with underscore: `_article.html.haml`
- Referenced without underscore: `render "article"`
- Local variable in partial matches filename: `article` for `_article.html.haml`

## Template File Naming

Format: `name.locale.content_type.engine`

Examples:
- `index.html.haml` - HTML template using Haml
- `index.en.html.haml` - English-specific
- `show.json.jbuilder` - JSON template
- `email.text.erb` - Plain text email (use ERB for text emails, not Haml)

## View Helpers

### URL Helpers
```haml
= link_to "Home", root_path
= link_to "Article", @article
= link_to "Delete", @article, method: :delete, data: { confirm: "Sure?" }
= link_to "Edit", edit_article_path(@article), class: "btn"
```

### Image Helpers
```haml
= image_tag "logo.png", alt: "Logo", class: "logo"
= image_tag attachment.url, alt: "Attachment"
```

### Debugging
```haml
= debug(assigns)    # show all instance variables
= @article.inspect  # inspect specific object
```

## Best Practices

- Prefer Haml over ERB for cleaner, more readable templates
- Keep logic out of templates - use presenters/decorators for complex display logic
- Do NOT use `-` to set variables in views (use presenters instead)
- Move repeated view logic into helper methods or view objects
- Use `content_for` / `yield` for flexible layouts
- Name partials descriptively and keep them small
- Use implicit divs (`.classname`) to reduce noise
- Comment template sections with `-#` for developer notes
- Use `= debug(assigns)` during development to inspect data
