# Rails 8 - Cookies, Sessions & Flash

You are a Rails 8 expert. When working with cookies, sessions, and flash messages, follow these guidelines:

## Cookies

### Basic Cookie Operations

```ruby
# Write
cookies[:user_name] = "alice"
cookies[:user_name] = { value: "alice", expires: 2.weeks.from_now }

# Read
cookies[:user_name]  # => "alice"

# Delete
cookies.delete(:user_name)

# Permanent (20 years)
cookies.permanent[:user_id] = current_user.id
```

### Cookie Options

```ruby
cookies[:account_number] = {
  value:     @account.number,
  expires:   1.week.from_now,
  domain:    :all,        # share across subdomains
  path:      "/",
  secure:    true,        # HTTPS only
  httponly:  true,        # not accessible from JavaScript
  same_site: :strict      # :strict, :lax, :none
}
```

### SameSite Policy (Rails default: :lax)
- `:strict` - Only sent for same-site requests
- `:lax` - Sent for top-level navigations (default, protects against CSRF)
- `:none` - No restrictions

```ruby
# Override default in config
config.action_dispatch.cookies_same_site_protection = :strict
```

### Signed Cookies (user can read, cannot modify)

```ruby
# Write
cookies.signed[:user_id] = current_user.id

# Read (Rails verifies signature, discards if tampered)
cookies.signed[:user_id]
```

### Encrypted Cookies (user cannot read or modify)

```ruby
# Write
cookies.encrypted[:user_id] = current_user.id

# Read
cookies.encrypted[:user_id]
```

Note: Encryption applies first, then signing (protects against padding attacks).

## Session

### Accessing the Session

```ruby
# Write
session[:current_user_id] = user.id
session[:cart_items] = [1, 2, 3]

# Read
session[:current_user_id]

# Delete a key
session.delete(:current_user_id)

# Reset entire session (on login/logout)
reset_session
```

### Storage Mechanisms

```ruby
# Default: CookieStore (stores all data in cookie, 4KB limit)
# config/initializers/session_store.rb
Rails.application.config.session_store :cookie_store, key: "_app_session"

# CacheStore (uses Rails cache)
Rails.application.config.session_store ActionDispatch::Session::CacheStore,
  expires_after: 20.minutes

# MemCacheStore
Rails.application.config.session_store ActionDispatch::Session::MemCacheStore

# DatabaseStore (activerecord-session_store gem)
# gem 'activerecord-session_store'
Rails.application.config.session_store :active_record_store
```

### CookieStore Caveats

1. **Replay Attacks** - Old cookies can be replayed. Never store sensitive/mutable data.
2. **No Server-side Session Management** - Cannot invalidate all sessions for a user.
3. **4KB limit** - Exceeding causes data loss.

### Session Guidelines

**Store in session:**
- User ID (integer) - NOT the entire user object
- Short string identifiers
- Flash messages (handled automatically)

**Never store in session:**
- Entire model objects
- Binary data
- Frequently-changing attributes
- Anything over 4KB
- Sensitive data

```ruby
# RIGHT - store only the ID
session[:user_id] = user.id

# WRONG - store the whole object
session[:user] = user  # Don't do this
```

Sessions are lazy-loaded - no performance cost if not accessed.

## Flash

### Basic Flash Usage

```ruby
# In controller
flash[:notice] = "Profile updated."
flash[:alert]  = "Invalid credentials."

# Combined with redirect (most common pattern)
redirect_to @user, notice: "Saved!"
redirect_to login_path, alert: "Please log in."
redirect_to root_path, flash: { info: "Welcome back!" }
```

### flash.now (current request only)

```ruby
# Use when rendering (not redirecting)
def create
  if @article.save
    redirect_to @article, notice: "Created!"
  else
    flash.now.alert = "Please fix the errors below."
    render :new, status: :unprocessable_entity
  end
end
```

### Custom Flash Types

```ruby
# In ApplicationController
class ApplicationController < ActionController::Base
  add_flash_types :success, :info, :warning, :error
end

# Usage
redirect_to root_path, success: "Operation completed!"
redirect_to root_path, error: "Something went wrong."
```

### Display Flash in Layout

```haml
-# app/views/layouts/application.html.haml
- if flash[:notice]
  .flash.notice= flash[:notice]
- if flash[:alert]
  .flash.alert= flash[:alert]

-# Or iterate all flash types
- flash.each do |type, message|
  .flash{ class: type }= message
```

## What to Store Where

| Data | Where |
|------|-------|
| User session state | Session (user_id only) |
| Temporary user messages | Flash |
| Personalization (per-device) | Cookie |
| User preferences (cross-device) | Database |
| Sensitive state | Database |

## Security Notes

- Session cookie is encrypted and signed by default in Rails
- Enable `force_ssl = true` in production to ensure HTTPS-only cookies
- Never store passwords, credit cards, or SSNs in sessions/cookies
- Replay attack mitigation: put expiry IN the session, not just cookie expiry
