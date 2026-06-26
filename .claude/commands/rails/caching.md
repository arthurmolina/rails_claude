# Rails 8 - Caching

You are a Rails 8 expert. When implementing caching strategies in Rails, follow these guidelines:

## Enabling Caching

```bash
# Toggle caching in development
rails dev:cache
```

```ruby
# config/environments/production.rb
config.action_controller.perform_caching = true
```

## Fragment Caching (Most Common)

Use the `cache` helper in view templates to cache rendered HTML fragments.

### Basic Fragment Cache

```haml
- cache @user do
  %h1= @user.name
  %ul.posts
    = render partial: "post", collection: @user.posts
```

### Compound Keys

```haml
-# Multiple objects as key
- cache [@user, :posts] do
  = render @user.posts

-# With parameters (e.g., pagination)
- cache [@user, :posts, page: params[:page]] do
  = render @user.posts

-# With locale
- cache [@user, :posts, locale: I18n.locale, page: params[:page]] do
  = render @user.posts
```

### Russian-Doll Caching (Nested Fragments)

Nest `cache` calls so inner fragments are reused when outer cache is busted:

```haml
-# app/views/users/show.html.haml
- cache [@user, :posts, page: params[:page]] do
  %ul.posts
    = render partial: "post", collection: @posts

-# app/views/posts/_post.html.haml
- cache post do
  %li
    %h2= post.title
    %p= post.excerpt
```

To bust parent cache when child changes, use `touch`:

```ruby
class Post < ApplicationRecord
  belongs_to :user, touch: true  # updates user.updated_at when post changes
end
```

### Collection Caching

Batch-load all cached fragments at once (avoid N+1 cache reads):

```haml
= render partial: "post", collection: @posts, cached: true
```

Log output shows: `Rendered collection [20 / 20 cache hits] (219.5ms)`

### Conditional Caching

```haml
- cache_if user.signed_in?, @article do
  = render @article

- cache_unless current_user.admin?, @stats do
  = render "expensive_stats"
```

### Global Fragments (not tied to a model)

```haml
- cache(:site_stats) do
  = render "shared/site_stats"
```

### Override cache_key

```ruby
class User < ApplicationRecord
  def cache_key
    [super, locale].join("-")  # include locale in key
  end
end
```

## Relation Cache Keys

```ruby
Auction.live.cache_key
# => "auctions/query-c4b1ec1948b8f67ed32b36805"
```

## Cache Expiration

### Automatic (via timestamps - preferred)
ActiveRecord objects respond to `cache_key` which includes `id` and `updated_at`:
```
users/1-20231126171127
```
When `updated_at` changes, the old cache key is abandoned (never deleted - just unused).

### Time-based Expiry

```haml
- cache @article, expires_in: 2.hours do
  = render @article
```

### Manual Expiry

```ruby
# In controller
def create
  @entry = Entry.new(entry_params)
  if @entry.save
    expire_fragment(:site_stats)
    redirect_to @entry
  end
end

# Regex expiry (Redis only - not Memcached)
expire_fragment(%r{user/#{@user.id}})
```

## Cache Store Options

### Configuration

```ruby
# config/environments/production.rb
config.cache_store = :redis_cache_store, { url: ENV["REDIS_URL"] }
config.cache_store = :mem_cache_store, "memcache.example.com:11211"
config.cache_store = :memory_store, { size: 64.megabytes }
config.cache_store = :file_store, Rails.root.join("tmp/cache")
config.cache_store = :null_store  # disables caching (dev/test)

# With options
config.cache_store = :memory_store, {
  expires_in: 1.hour,
  compress: true,
  namespace: "myapp"
}
```

### Cache Store Comparison

| Store | Best For |
|-------|----------|
| `:memory_store` | Single-server, small apps only |
| `:file_store` | Single-server apps (not Heroku) |
| `:redis_cache_store` | Multi-server production (recommended) |
| `:mem_cache_store` | Multi-server production (alternative) |
| `:null_store` | Development/test (disabled) |
| `:solid_cache_store` | Rails 8 default - DB-backed |

**For production:** Use Redis or Memcached (shared across all app instances). Use a dedicated Redis instance for cache (not the same one as Sidekiq).

## Data Caching (Rails.cache)

```ruby
# fetch: read from cache or execute block to populate
user = Rails.cache.fetch("user_#{id}", expires_in: 1.hour) do
  User.find(id)
end

# Read/write directly
Rails.cache.write("key", value, expires_in: 10.minutes)
Rails.cache.read("key")       # nil if missing
Rails.cache.delete("key")
Rails.cache.exist?("key")

# Read multiple keys at once
Rails.cache.read_multi("user_1", "user_2", "user_3")

# Fetch with force-refresh
Rails.cache.fetch("stats", force: params[:refresh]) { compute_stats }
```

### Cache in Model

```ruby
class User < ApplicationRecord
  def self.cached_find(id)
    Rails.cache.fetch("user_#{id}", expires_in: 1.hour) { find(id) }
  end

  after_commit  { Rails.cache.write("user_#{id}", self) }
  after_destroy { Rails.cache.delete("user_#{id}") }
end
```

## Page Caching (extracted gem)

Stores entire pages as HTML files served directly by webserver (no Rails involvement):

```ruby
# Gemfile
gem 'actionpack-page_caching'

# Controller
class HomepageController < ApplicationController
  caches_page :index

  self.page_cache_directory = -> {
    Rails.root.join("public", request.domain)
  }
end
```

## Action Caching (extracted gem)

Like page caching but runs controller filters before serving cached response:

```ruby
# Gemfile
gem 'actionpack-action_caching'

# Controller
class ArticlesController < ApplicationController
  before_action :authenticate_user!
  caches_action :index, :show
end
```

## Sweepers (Cache Invalidation Classes)

```ruby
# Gemfile
gem 'rails-observers'

class ArticleSweeper < ActionController::Caching::Sweeper
  observe Article

  def after_commit(article)
    expire_page controller: 'articles', action: 'index'
    expire_fragment("article_#{article.id}")
    expire_fragment(:featured_articles)
  end
  alias_method :after_destroy, :after_commit
end

# Controller
class ArticlesController < ApplicationController
  cache_sweeper :article_sweeper, only: [:create, :update, :destroy]
end
```

## HTTP Caching Headers

```ruby
# In controller - set ETags and Last-Modified
def show
  @article = Article.find(params[:id])
  fresh_when(@article)  # sets ETag + Last-Modified, returns 304 if not modified
  # or
  stale?(@article)      # returns false if client cache is valid (serves 304)
end
```

## Best Practices

- **Russian-doll caching** is the recommended strategy for view caching
- Use `touch: true` on `belongs_to` to cascade cache busting to parent
- Prefer time-based expiry only for content that updates on a schedule
- Use compound cache keys with page/locale parameters when relevant
- Use `cached: true` on partial collection rendering to batch cache reads
- Use Redis (not Memcached) in production for better features (regex expiry, persistence)
- Use a **dedicated** Redis for cache (separate from Sidekiq's Redis)
- Design cacheable pages from the start - retrofitting is difficult
- Never cache pages that differ by authentication state with page/action caching
