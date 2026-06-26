# Rails 8 - Configuration & Environments

You are a Rails 8 expert. When helping create or modify configuration files in a Rails project, follow these guidelines:

## Application Structure

### Bundler & Gemfile
- Use `bundle install` to install gems
- Group gems by environment: `:development`, `:test`, `:production`
- Always use `Gemfile.lock` for reproducible builds

### Default Rails 8 Gems
- **puma** - Web server
- **turbo-rails** - Hotwire Turbo
- **stimulus-rails** - Hotwire Stimulus
- **bcrypt** - Password hashing (required for has_secure_password)
- **solid_cache** - DB-backed cache store
- **solid_queue** - DB-backed background jobs
- **solid_cable** - DB-backed ActionCable
- **bootsnap** - Boot speed optimization
- **thruster** - HTTP/2 support
- **image_processing** - Active Storage transformations
- **brakeman** - Security scanner (dev/test)
- **rubocop-rails-omakase** - Code style (dev/test)

## Initialization Files

### config/application.rb
Main application configuration, loaded in all environments:
```ruby
module YourApp
  class Application < Rails::Application
    config.load_defaults 8.0
    config.time_zone = "UTC"
    config.i18n.default_locale = :en
    config.active_record.schema_format = :sql  # if using DB-specific features
    config.always_permitted_parameters = %w(controller action)
  end
end
```

### config/environment.rb
Entry point that loads the application. Do not modify directly.

### config/environments/
- `development.rb` - Local development settings
- `test.rb` - Test suite settings
- `production.rb` - Production settings

## Environment Configuration

### Checking Environment
```ruby
Rails.env.development?
Rails.env.test?
Rails.env.production?
if Rails.env.production?
  # production-only code
end
```

### Common Environment Settings
```ruby
# config/environments/development.rb
config.cache_classes = false
config.eager_load = false
config.consider_all_requests_local = true
config.action_mailer.raise_delivery_errors = false

# config/environments/production.rb
config.cache_classes = true
config.eager_load = true
config.consider_all_requests_local = false
config.force_ssl = true
```

## Logging

### Log Levels (in increasing verbosity)
`:debug`, `:info`, `:warn`, `:error`, `:fatal`, `:unknown`

```ruby
# Set log level
config.log_level = :warn  # production
config.log_level = :debug  # development

# Filter sensitive params from logs
config.filter_parameters += [:password, :secret, :token, :credit_card]
```

### Log Analysis Tips
- Look for N+1 SELECT problems in development logs
- Monitor database access from views (anti-pattern)
- Track SQL query counts per request
- Disable colorized logging if needed: `Rails::Subscriber.colorize_logging = false`

## TLS/SSL Configuration
```ruby
# config/environments/production.rb
config.force_ssl = true

# Custom SSL options
config.ssl_options = {
  redirect: { exclude: ->(request) { request.path.start_with?("/healthcheck") } },
  hsts: { subdomains: true, preload: true, expires: 1.year }
}
```

## Rack Middleware

### Middleware Stack
```ruby
# List middleware
$ rails middleware

# Manipulate middleware stack in config/application.rb
config.middleware.insert_after ActionDispatch::Executor, Rack::Attack
config.middleware.insert_before ActionDispatch::Executor, MyMiddleware
config.middleware.delete ActionDispatch::Cookies
config.middleware.swap ActionDispatch::Flash, CustomFlash
config.middleware.use MyCustomMiddleware
```

### Building Custom Middleware
```ruby
class MyMiddleware
  def initialize(app)
    @app = app
  end

  def call(env)
    # before request
    status, headers, body = @app.call(env)
    # after request
    [status, headers, body]
  end
end
```

## Static Code Analysis

### Rubocop (rubocop-rails-omakase)
```bash
bundle exec rubocop
bundle exec rubocop --auto-correct
```

### Brakeman (Security Scanner)
```bash
bundle exec brakeman
bundle exec brakeman -o brakeman-report.html
```

## Credentials Management

```bash
# Edit credentials
rails credentials:edit

# Access in code
Rails.application.credentials.secret_key
Rails.application.credentials.dig(:aws, :access_key_id)
```

## Important Conventions
- Keep environment-specific config in `config/environments/`
- Use initializers (`config/initializers/`) for third-party gem config
- Never commit secrets - use credentials or ENV variables
- Use `Rails.application.config` namespace for custom config values
- `config/application.rb` applies to all environments; environment files override
