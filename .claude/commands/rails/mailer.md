# Rails 8 - Action Mailer

You are a Rails 8 expert. When creating email mailers in Rails, follow these guidelines:

## Generating a Mailer

```bash
rails generate mailer Notices
# creates:
# app/mailers/notices_mailer.rb
# app/views/notices_mailer/
# spec/mailers/notices_spec.rb
# spec/mailers/previews/notices_preview.rb
```

## Mailer Structure

### ApplicationMailer

```ruby
# app/mailers/application_mailer.rb
class ApplicationMailer < ActionMailer::Base
  default from: "noreply@myapp.com"
  layout "mailer"
end
```

### Mailer Class

```ruby
# app/mailers/notices_mailer.rb
class NoticesMailer < ApplicationMailer
  def late_timesheet(recipient:, week_of:)
    @recipient = recipient
    @week_of   = week_of

    mail(
      to:      recipient.email,
      subject: "[T&E] Your timesheet is late!"
    )
  end

  def welcome(user)
    @user = user
    mail(
      to:      user.email,
      from:    "welcome@myapp.com",
      subject: "Welcome to MyApp!"
    )
  end

  def digest(user_id)
    @user = User.find(user_id)  # prefer IDs over objects for async mailers
    mail(
      to:      @user.email,
      subject: "Your weekly digest"
    )
  end
end
```

### Sending Mail

```ruby
# Deliver asynchronously (via Active Job - recommended)
NoticesMailer.late_timesheet(recipient: user, week_of: Date.today).deliver_later

# Deliver synchronously (blocks request)
NoticesMailer.late_timesheet(recipient: user, week_of: Date.today).deliver_now

# With delay
NoticesMailer.digest(user.id).deliver_later(wait: 1.hour)
NoticesMailer.digest(user.id).deliver_later(wait_until: Date.tomorrow.noon)
```

## Mailer Views

Template location: `app/views/mailer_name/method_name.format.engine`

### HTML Template (app/views/notices_mailer/late_timesheet.html.haml)

```haml
%p Dear #{@recipient.name},
%p
  Your timesheet for the week of #{@week_of.strftime("%B %-d")} is late.
  Please submit it as soon as possible.
%p
  = link_to "Submit Timesheet", timesheets_url
%p Thanks,
%p The T&E Team
```

### Plain Text Template (app/views/notices_mailer/late_timesheet.text.erb)

```
Dear <%= @recipient.name %>,

Your timesheet for the week of <%= @week_of.strftime("%B %-d") %> is late.
Please submit it as soon as possible.

Submit at: <%= timesheets_url %>

Thanks,
The T&E Team
```

**Note:** Use ERB (not Haml) for plain text email templates. ERB doesn't lose line breaks.

### Multipart Messages

If both `.html` and `.text` templates exist, Rails automatically sends a multipart message. The HTML version is shown in capable email clients; text is a fallback.

## mail Method Parameters

```ruby
mail(
  to:       "user@example.com",               # required
  from:     "sender@example.com",             # required (or set in default)
  cc:       ["cc1@example.com"],              # carbon copy
  bcc:      "blind@example.com",              # blind carbon copy
  reply_to: "replies@example.com",            # reply-to header
  subject:  "Your order confirmation",        # required
  date:     Time.now,                         # defaults to delivery time
)
```

### Format Block

```ruby
mail(to: "user@example.com") do |format|
  format.text
  format.html
  format.html { render "custom_template" }  # custom template
end
```

## Attachments

```ruby
def report_email(user)
  attachments["report.pdf"] = File.read(Rails.root.join("tmp", "report.pdf"))
  attachments["data.csv"]   = { mime_type: "text/csv", content: generate_csv }

  mail to: user.email, subject: "Your report"
end
```

### Inline Attachments (embed in HTML)

```ruby
def newsletter(user)
  attachments.inline["logo.png"] = File.read(Rails.root.join("app/assets/images/logo.png"))
  mail to: user.email, subject: "Newsletter"
end
```

```haml
-# In template - access via attachments hash
= image_tag attachments["logo.png"].url, alt: "Logo"
```

## Headers

```ruby
def system_alert(user)
  headers["X-Priority"] = "1"
  headers["X-Mailer"]   = "MyApp Mailer"
  mail to: user.email, subject: "System Alert"
end
```

## Callbacks (before_action)

```ruby
class NoticesMailer < ApplicationMailer
  before_action :set_inline_attachments
  before_action :load_user, only: [:welcome, :digest]

  def welcome
    mail to: @user.email, subject: "Welcome!"
  end

  private

  def load_user
    @user = User.find(params[:user_id])
  end

  def set_inline_attachments
    attachments.inline["logo.png"] = File.read("app/assets/images/logo.png")
  end
end
```

## Interceptors (for staging/test environments)

```ruby
# config/initializers/sandbox_email.rb
class SandboxEmailInterceptor
  def self.delivering_email(message)
    message.to = ["sandbox@example.com"]
  end
end

if Rails.env.staging?
  ActionMailer::Base.register_interceptor(SandboxEmailInterceptor)
end
```

## Mailer Previews

```ruby
# spec/mailers/previews/notices_mailer_preview.rb
# Available at: http://localhost:3000/rails/mailers/notices_mailer
class NoticesMailerPreview < ActionMailer::Preview
  def late_timesheet
    user = User.find_by!(email: "test@example.com")
    NoticesMailer.late_timesheet(recipient: user, week_of: 1.week.ago)
  end
end
```

**Tip:** Use seed data for previews (not FactoryBot) - preview data is not cleaned up automatically.

## Configuration

### Development
```ruby
# config/environments/development.rb
config.action_mailer.delivery_method = :letter_opener  # gem 'letter_opener'
# or
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: "localhost",
  port: 1025  # mailcatcher
}
```

### Production with Postmark
```ruby
# Gemfile
gem 'postmark-rails'

# config/environments/production.rb
config.action_mailer.delivery_method = :postmark
config.action_mailer.postmark_settings = {
  api_token: Rails.application.credentials.postmark_api_token
}

config.action_mailer.default_url_options = { host: "myapp.com", protocol: "https" }
```

### Production with SMTP
```ruby
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address:              "smtp.sendgrid.net",
  port:                 587,
  user_name:            Rails.application.credentials.dig(:smtp, :username),
  password:             Rails.application.credentials.dig(:smtp, :password),
  authentication:       "plain",
  enable_starttls_auto: true
}
```

## URL Generation in Mailers

Mailers don't have access to request context, so URL helpers need a host:

```ruby
# config/environments/production.rb
config.action_mailer.default_url_options = { host: "myapp.com", protocol: "https" }

# In mailer - use _url (not _path)
mail to: @user.email do
  @link = edit_user_url(@user)  # full URL with host
end
```

## Best Practices

- Use `deliver_later` (async) instead of `deliver_now` to avoid blocking requests
- Pass IDs to mailer methods for async delivery (objects can change/be deleted)
- Always set `default_url_options` with `host:` for URL helpers in mailers
- Use `_url` helpers (not `_path`) in mailer templates
- Provide both HTML and plain text templates for maximum compatibility
- Use interceptors to prevent emails in staging/test environments
- Use mailer previews extensively during development
- Set DKIM for your sending domain to avoid spam filtering
- Use a dedicated transactional email service (Postmark, Sendgrid, Mailgun) in production
