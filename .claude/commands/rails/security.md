# Rails 8 - Security

You are a Rails 8 expert. When implementing security measures, follow these guidelines based on the Rails Security Guide and industry best practices.

## OWASP Top 10 — Quick Reference

| Threat | Rails Defense |
|--------|--------------|
| SQL Injection | Parameterized queries, never interpolate params |
| XSS | Auto-escaping in ERB, `sanitize` helper, CSP |
| CSRF | `protect_from_forgery` (default on) |
| Mass Assignment | Strong Parameters (`params.require.permit`) |
| Broken Auth | `has_secure_password`, secure session config |
| Sensitive Data | `filter_parameters`, encrypted credentials |
| Security Misconfiguration | `force_ssl`, security headers, Brakeman |
| Insecure Dependencies | `bundle audit` |
| Open Redirect | Avoid `redirect_to params[:url]` |
| File Upload | Validate MIME type + size, never trust filename |

---

## 1. SQL Injection

**Never interpolate user input into SQL.** Always use parameterized queries.

```ruby
# WRONG — SQL injection vulnerability
User.where("login = '#{params[:name]}' AND password = '#{params[:password]}'")
User.where("name LIKE '%#{params[:q]}%'")

# RIGHT — positional placeholders
User.where("login = ? AND password = ?", params[:name], params[:password])
User.where("name LIKE ?", "%#{params[:q]}%")

# RIGHT — named placeholders
User.where("zip_code = :zip AND quantity >= :qty",
           zip: params[:zip], qty: params[:qty])

# RIGHT — hash syntax (safest, most common)
User.where(email: params[:email])
User.where(status: [:active, :pending])
```

When using raw SQL (`connection.execute`, `find_by_sql`), always sanitize:
```ruby
User.find_by_sql(["SELECT * FROM users WHERE id = ?", params[:id]])
```

---

## 2. Cross-Site Scripting (XSS)

ERB auto-escapes output via `<%= %>`. **Never disable this.**

```erb
<%# SAFE — auto-escaped %>
<%= @user.name %>

<%# DANGEROUS — bypasses escaping, only for trusted HTML %>
<%= raw @content %>
<%=  @content.html_safe %>
```

### Sanitize Rich User-Submitted HTML

```ruby
# In controller or model — strip disallowed tags
sanitized = ActionController::Base.helpers.sanitize(
  user_input,
  tags: %w[p b i em strong ul ol li a],
  attributes: %w[href class]
)

# Or use the sanitize helper in views
<%= sanitize @post.body, tags: %w[p b i a], attributes: %w[href] %>
```

### Content Security Policy (CSP)

```ruby
# config/initializers/content_security_policy.rb
Rails.application.config.content_security_policy do |policy|
  policy.default_src :self, :https
  policy.font_src    :self, :https, :data
  policy.img_src     :self, :https, :data
  policy.object_src  :none
  policy.script_src  :self, :https
  policy.style_src   :self, :https
  policy.report_uri  "/csp-violation-report-endpoint"
end

# Opt out per controller/action if needed
content_security_policy false
content_security_policy_report_only  # report only, don't block
```

---

## 3. CSRF Protection

Enabled by default. Never disable it for state-changing endpoints.

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception  # raises on forgery
end
```

For API-only endpoints (stateless, token-based auth):
```ruby
class ApiController < ApplicationController
  protect_from_forgery with: :null_session  # clears session instead of raising
end
```

Rails includes the CSRF token automatically in forms via form helpers. For JavaScript requests, include it in headers:
```javascript
// Add to all Ajax requests
headers: { "X-CSRF-Token": document.querySelector('meta[name="csrf-token"]').content }
```

---

## 4. Strong Parameters (Mass Assignment Protection)

**Never** pass raw params to Active Record.

```ruby
# WRONG — mass assignment vulnerability
User.create(params[:user])
@user.update(params[:user])

# RIGHT — allowlist explicitly
def user_params
  params.require(:user).permit(:name, :email, :password)
end

# Rails 8 — params.expect (stricter, raises on unexpected structure)
def user_params
  params.expect(user: [:name, :email, :password])
end

# Nested attributes
params.expect(user: [:name, { address: [:street, :city, :zip] }])

# Arrays
params.expect(user: [:name, { role_ids: [] }])
```

Never permit `:admin`, `:role`, `:confirmed_at`, or any field users shouldn't control.

---

## 5. Authentication

### has_secure_password

```ruby
# Migration
add_column :users, :password_digest, :string, null: false

# Model
class User < ApplicationRecord
  has_secure_password
  # Adds: authenticate(password), password=, password_confirmation=
  # Automatically bcrypt-hashes the password
end

# Controller
def create
  user = User.find_by(email: params[:email])
  if user&.authenticate(params[:password])
    session[:user_id] = user.id
    redirect_to root_path
  else
    flash.now[:alert] = "Invalid email or password"
    render :new, status: :unprocessable_entity
  end
end
```

### Session Security

```ruby
# config/initializers/session_store.rb
Rails.application.config.session_store :cookie_store,
  key: "_myapp_session",
  secure: Rails.env.production?,   # HTTPS only
  httponly: true,                  # no JS access
  same_site: :lax                  # CSRF protection
```

### Prevent Session Fixation

Reset the session after login:
```ruby
def create
  user = User.find_by(email: params[:email])
  if user&.authenticate(params[:password])
    reset_session          # prevent session fixation
    session[:user_id] = user.id
    redirect_to root_path
  end
end
```

### Prevent Timing Attacks

Use constant-time comparison for tokens:
```ruby
# WRONG — vulnerable to timing attacks
if params[:token] == user.reset_token

# RIGHT — constant-time comparison
if ActiveSupport::SecurityUtils.secure_compare(params[:token], user.reset_token)
```

---

## 6. Authorization

Never rely on obscurity (hidden links, disabled buttons). Always check authorization server-side.

```ruby
class ArticlesController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_owner!, only: [:edit, :update, :destroy]

  private

  def authenticate_user!
    redirect_to login_path unless current_user
  end

  def authorize_owner!
    @article = Article.find(params[:id])
    unless @article.user == current_user
      head :forbidden
    end
  end
end
```

Scope all queries to the current user — never fetch records by ID alone:
```ruby
# WRONG — user can access any article by changing ID
@article = Article.find(params[:id])

# RIGHT — scoped to current user
@article = current_user.articles.find(params[:id])
```

---

## 7. Secrets & Credentials

### Encrypted Credentials (Recommended)

```bash
# Edit credentials
bin/rails credentials:edit

# Per-environment credentials (Rails 6+)
bin/rails credentials:edit --environment production
```

```yaml
# config/credentials.yml.enc (encrypted)
secret_key_base: abc123...
stripe:
  secret_key: sk_live_...
  webhook_secret: whsec_...
```

```ruby
# Access in code
Rails.application.credentials.stripe[:secret_key]
Rails.application.credentials.dig(:stripe, :secret_key)
```

**Never commit `master.key` or `config/credentials/production.key` to version control.**

### Environment Variables (Alternative)

For 12-factor app deployments:
```ruby
# Use ENV.fetch — raises if missing, catches misconfig early
Stripe.api_key = ENV.fetch("STRIPE_SECRET_KEY")

# With default (only for optional config)
ENV.fetch("MAX_RETRIES", "3").to_i
```

---

## 8. Filter Sensitive Data from Logs

```ruby
# config/application.rb
config.filter_parameters += [
  :password,
  :password_confirmation,
  :secret,
  :token,
  :_key,
  :crypt,
  :salt,
  :certificate,
  :otp,
  :ssn,
  :credit_card
]
```

Rails filters these from logs and `inspect` output. Add any app-specific sensitive fields.

---

## 9. HTTPS & Security Headers

```ruby
# config/environments/production.rb

# Force HTTPS and set HSTS
config.force_ssl = true

# HSTS options
config.ssl_options = {
  hsts: {
    expires: 1.year,
    subdomains: true,
    preload: true
  }
}
```

Rails 8 includes `ActionDispatch::SSL` middleware automatically when `force_ssl` is true, which:
- Redirects HTTP → HTTPS
- Sets `Strict-Transport-Security` header
- Marks cookies as `Secure`

### Security Headers via Rack

```ruby
# config/application.rb
config.action_dispatch.default_headers = {
  "X-Frame-Options"        => "SAMEORIGIN",    # clickjacking protection
  "X-XSS-Protection"       => "0",             # deprecated, CSP is better
  "X-Content-Type-Options" => "nosniff",
  "X-Permitted-Cross-Domain-Policies" => "none",
  "Referrer-Policy"        => "strict-origin-when-cross-origin",
  "Permissions-Policy"     => "geolocation=(), microphone=()"
}
```

---

## 10. Open Redirect

Never redirect to a URL from user input without validation.

```ruby
# WRONG — open redirect
redirect_to params[:return_to]
redirect_to params[:url]

# RIGHT — allowlist or validate host
def safe_redirect_url
  url = params[:return_to]
  if url.start_with?("/") && !url.start_with?("//")
    url
  else
    root_path
  end
end
redirect_to safe_redirect_url

# Rails helper — only redirects within the app
redirect_back fallback_location: root_path, allow_other_host: false
```

---

## 11. File Upload Security

```ruby
# Always validate content type — never trust the filename or MIME from client
ALLOWED_TYPES = %w[image/jpeg image/png image/gif application/pdf].freeze
MAX_SIZE = 10.megabytes

def validate_upload(file)
  unless ALLOWED_TYPES.include?(file.content_type)
    errors.add(:file, "type not allowed")
  end

  if file.size > MAX_SIZE
    errors.add(:file, "is too large (max 10MB)")
  end
end
```

With Active Storage, use `Marcel` for server-side MIME detection:
```ruby
# Gemfile
gem "marcel"

# Model
has_one_attached :document
validates :document, content_type: %w[application/pdf image/png image/jpeg],
                     size: { less_than: 10.megabytes }
```

Never serve user-uploaded files from a path derived from user input — use Active Storage's signed URLs.

---

## 12. Static Analysis — Brakeman

Rails 8 includes Brakeman by default. Run it in CI:

```bash
bin/brakeman
bin/brakeman --no-pager -q   # quiet, no pager (for CI)
bin/brakeman -o brakeman.html  # HTML report
```

Brakeman detects: SQL injection, XSS, mass assignment, dangerous `redirect_to`, command injection, unsafe deserialization, and more.

---

## 13. Dependency Audit

```bash
# Check gems for known CVEs
gem install bundler-audit
bundle audit check --update

# Or via bin/ci
```

Add to your CI pipeline so vulnerable gems block deploys.

---

## 14. Rate Limiting — Rack::Attack

```ruby
# Gemfile
gem "rack-attack"

# config/initializers/rack_attack.rb
class Rack::Attack
  # Throttle login attempts by IP
  throttle("logins/ip", limit: 5, period: 20.seconds) do |req|
    req.ip if req.path == "/sessions" && req.post?
  end

  # Throttle login attempts by email
  throttle("logins/email", limit: 5, period: 20.seconds) do |req|
    if req.path == "/sessions" && req.post?
      req.params["email"].to_s.downcase.gsub(/\s+/, "")
    end
  end

  # Block suspicious IPs
  blocklist("block bad actors") do |req|
    BlockedIp.exists?(ip: req.ip)
  end

  # Throttle all requests by IP
  throttle("req/ip", limit: 300, period: 5.minutes) do |req|
    req.ip unless req.path.start_with?("/assets")
  end
end

# config/application.rb
config.middleware.use Rack::Attack
```

---

## 15. Secure Direct Object References

Always scope lookups to the current user or a resource they own:

```ruby
# WRONG — IDOR vulnerability
def show
  @invoice = Invoice.find(params[:id])
end

# RIGHT — scoped to current user
def show
  @invoice = current_user.invoices.find(params[:id])
end

# For admin namespaces, authorize explicitly
def show
  @invoice = Invoice.find(params[:id])
  authorize! :read, @invoice  # Pundit / CanCanCan
end
```

---

## 16. Command Injection

Never pass user input to shell commands.

```ruby
# WRONG — command injection
system("convert #{params[:filename]} output.png")
`ffmpeg -i #{user_file} output.mp4`

# RIGHT — use array form (no shell interpolation)
system("convert", params[:filename], "output.png")

# RIGHT — validate and sanitize the argument first
filename = File.basename(params[:filename])  # strip path traversal
raise ArgumentError unless filename.match?(/\A[\w\-. ]+\z/)
system("convert", filename, "output.png")
```

---

## Best Practices Summary

- Run `bin/brakeman` and `bundle audit` in every CI pipeline
- `force_ssl = true` in production — always
- Never interpolate user input into SQL — use `?` or hash syntax
- All user-controlled HTML output through `sanitize` — never `html_safe` on user data
- `reset_session` after login — prevents session fixation
- Scope every DB query to the current user — prevents IDOR
- `ENV.fetch` for secrets — fails fast if missing
- Never commit `master.key` or any key file
- Filter sensitive params from logs via `config.filter_parameters`
- Configure CSP in an initializer — start strict, loosen as needed
- Protect login endpoints with `Rack::Attack`
- Validate file type server-side (not just extension) — use `Marcel`
- Use `allow_other_host: false` on `redirect_back`
