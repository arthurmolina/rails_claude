# Rails 8 - RSpec Testing

You are a Rails 8 expert. When writing tests with RSpec, follow these guidelines:

## Setup

```ruby
# Gemfile (test group)
gem 'rspec-rails'
gem 'factory_bot_rails'
gem 'faker'
gem 'shoulda-matchers'
gem 'database_cleaner-active_record'
gem 'webmock'
gem 'vcr'

# Install RSpec
rails generate rspec:install
```

## Basic Structure

```ruby
# spec/models/article_spec.rb
require "rails_helper"

RSpec.describe Article, type: :model do
  # Shared variables (lazy - not evaluated until referenced)
  let(:user)    { create(:user) }
  let(:article) { build(:article, author: user) }

  describe "#publish!" do
    context "when draft" do
      it "marks the article as published" do
        article.publish!
        expect(article).to be_published
      end

      it "sets the published_at timestamp" do
        expect {
          article.publish!
        }.to change { article.published_at }.from(nil)
      end
    end

    context "when already published" do
      let(:article) { create(:article, :published) }

      it "raises an error" do
        expect { article.publish! }.to raise_error(AlreadyPublishedError)
      end
    end
  end
end
```

## RSpec Vocabulary

- `describe` - group examples about a thing (class, method)
- `context` (alias for `describe`) - group examples for a situation
- `it` - a single example/expectation
- `specify` - same as `it` but no description (for DRY specs)
- `let` - lazy memoized variable
- `let!` - eager memoized variable (use sparingly - code smell)
- `subject` - the thing being described
- `before` / `after` - setup/teardown
- `around` - wrap each example

**RSpec sentence:** `describe "when submitted"` + `it "sends an email"` = "when submitted, sends an email"

## let vs let!

```ruby
# let - lazy: evaluated only when first referenced
let(:user) { create(:user) }

# let! - eager: always evaluated before each example
let!(:published_article) { create(:article, published: true) }
# Use let! only when the record must exist even if not directly referenced
```

## Contexts

```ruby
RSpec.describe User do
  describe "validations" do
    it { should validate_presence_of(:email) }
  end

  describe "#full_name" do
    context "with first and last name" do
      let(:user) { build(:user, first_name: "John", last_name: "Doe") }
      it "returns full name" do
        expect(user.full_name).to eq("John Doe")
      end
    end

    context "with only first name" do
      let(:user) { build(:user, first_name: "Alice", last_name: nil) }
      it "returns first name only" do
        expect(user.full_name).to eq("Alice")
      end
    end
  end
end
```

## Expectations (Matchers)

```ruby
# Equality
expect(result).to eq(42)
expect(result).to eql("hello")
expect(obj).to be(other_obj)  # exact same object

# Booleans
expect(user).to be_active         # calls user.active?
expect(post).to be_published
expect(item).not_to be_nil
expect(list).to be_empty
expect(list).to be_truthy
expect(nil).to be_falsy

# Comparisons
expect(score).to be > 10
expect(score).to be_within(0.01).of(expected)

# Errors
expect { risky_operation }.to raise_error
expect { risky_operation }.to raise_error(ArgumentError)
expect { risky_operation }.to raise_error(ArgumentError, /invalid/)

# Collections
expect(list).to include("item")
expect(list).to include(1, 2, 3)
expect(list).to start_with("a")
expect(list).to end_with("z")
expect(list).to contain_exactly(:a, :b, :c)

# Change
expect { User.create! }.to change(User, :count).by(1)
expect { article.publish! }.to change { article.published_at }.from(nil)
expect { article.publish! }.to change { article.status }.from("draft").to("published")

# Compound
expect(value).to be > 5
expect(name).to start_with("A").and end_with("z")
expect(status).to eq(:ok).or eq(:pending)

# Predicate matchers
expect(3).to be_odd
expect({a: 1}).to have_key(:a)
expect(user).to have_unread_notifications
```

## Hooks

```ruby
RSpec.describe Article do
  before(:suite) { DatabaseCleaner.clean_with(:truncation) }
  before(:each)  { DatabaseCleaner.start }
  after(:each)   { DatabaseCleaner.clean }

  before { sign_in(user) }  # shorthand for before(:each)

  around do |example|
    some_transaction { example.run }
  end
end
```

## Subject

```ruby
RSpec.describe BlogPost do
  # Implicit subject: BlogPost.new
  it { is_expected.not_to be_published }

  # Explicit subject
  subject(:blog_post) { create(:blog_post) }
  it { is_expected.not_to be_published }

  it "can be published" do
    blog_post.publish!
    expect(blog_post).to be_published
  end
end
```

## Skipping / Pending

```ruby
it "will be implemented" # pending - no block

xit "is temporarily disabled" do  # skip
  expect(true).to be false
end

it "is skipped" do
  skip "not ready"
end

it "is pending" do
  pending "depends on other feature"
  expect(2 + 2).to eq 5  # runs but failure is expected
end
```

## System Tests (Integration)

```ruby
require "rails_helper"

RSpec.describe "Articles", type: :system do
  let(:user) { create(:user) }

  before { login_as user }

  it "creates an article" do
    visit new_article_path
    fill_in "Title", with: "My Article"
    fill_in "Body",  with: "Content here"
    click_button "Publish"

    expect(current_path).to eq(article_path(Article.last))
    expect(page).to have_content("My Article")
  end

  it "searches for articles" do
    create(:article, title: "Rails Guide")
    visit articles_path
    fill_in "Search", with: "Rails"
    click_button "Search"
    expect(page).to have_content("Rails Guide")
  end
end
```

## Factory Bot

```ruby
# spec/factories/users.rb
FactoryBot.define do
  factory :user do
    first_name { Faker::Name.first_name }
    last_name  { Faker::Name.last_name }
    email      { Faker::Internet.unique.email }
    password   { "password123" }
    admin      { false }

    trait :admin do
      admin { true }
    end

    factory :admin_user do
      admin { true }
    end
  end
end

# spec/factories/articles.rb
FactoryBot.define do
  factory :article do
    title  { Faker::Lorem.sentence }
    body   { Faker::Lorem.paragraphs(number: 3).join("\n") }
    status { "draft" }
    author factory: :user

    trait :published do
      status { "published" }
      published_at { 1.day.ago }
    end
  end
end
```

### Using Factories

```ruby
# Saved to DB
user = create(:user)
admin = create(:user, :admin)

# Not saved (faster)
user = build(:user)
user = build_stubbed(:user)  # fastest - stubs DB methods

# With overrides (ALWAYS pass relevant data - avoid mystery guests)
user = create(:user, first_name: "Alice", email: "alice@example.com")

# Attributes hash (for controller tests)
attrs = attributes_for(:user)
```

### Include FactoryBot Methods

```ruby
# spec/rails_helper.rb
RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods
end
```

## Shared Examples

```ruby
# spec/support/shared_examples/validatable.rb
shared_examples "a validatable model" do
  it "is valid with valid attributes" do
    expect(subject).to be_valid
  end

  it "is invalid with no name" do
    subject.name = nil
    expect(subject).not_to be_valid
  end
end

# Usage
RSpec.describe Article do
  subject { build(:article) }
  it_behaves_like "a validatable model"
end
```

## Shared Context

```ruby
# spec/support/authenticated_user.rb
RSpec.shared_context "authenticated user" do
  let(:current_user) { create(:user) }
  before { sign_in current_user }
end

# Usage
context "user is authenticated" do
  include_context "authenticated user"
  it "can see the dashboard" do
    visit dashboard_path
    expect(page).to have_content("Dashboard")
  end
end
```

## Test Doubles (Mocks & Stubs)

```ruby
# Stub a method
allow(user).to receive(:admin?).and_return(true)
allow(PaymentGateway).to receive(:charge).and_return(success_response)

# Expect a method to be called
expect(Mailer).to receive(:send_welcome).with(user)
expect(logger).to receive(:error).once

# Verifying double (checks method exists on class)
user_double = instance_double(User, id: 1, name: "Alice", admin?: false)

# Null object (accepts any message)
null = double("logger").as_null_object

# Stub a chain of methods
allow(Article).to receive_message_chain(:recent, :published, :limit)
  .and_return([double, double])
```

## Database Cleaner

```ruby
# spec/rails_helper.rb
RSpec.configure do |config|
  config.before(:suite) { DatabaseCleaner.clean_with(:truncation) }

  config.before(:each) { DatabaseCleaner.strategy = :transaction }
  config.before(:each, js: true) { DatabaseCleaner.strategy = :truncation }

  config.before(:each) { DatabaseCleaner.start }
  config.after(:each)  { DatabaseCleaner.clean }
end
```

## WebMock (Block external HTTP)

```ruby
# spec/rails_helper.rb
require 'webmock/rspec'
WebMock.disable_net_connect!(allow_localhost: true)

# In tests
stub_request(:post, "https://api.stripe.com/v1/charges")
  .with(body: { amount: 1000, currency: "usd" })
  .to_return(status: 200, body: { id: "ch_123" }.to_json)
```

## Time Helpers

```ruby
# spec/support/time.rb
RSpec.configure do |config|
  config.include ActiveSupport::Testing::TimeHelpers
end

# In tests
it "sends reminder 3 days before deadline" do
  travel_to(3.days.before(deadline)) do
    expect { SendReminder.call }.to change { sent_emails.count }.by(1)
  end
end
```

## Running Specs

```bash
rspec                                    # all specs
rspec spec/models/                       # specific directory
rspec spec/models/user_spec.rb           # specific file
rspec spec/models/user_spec.rb:42        # specific line
rspec -fd                                # documentation format
rspec -t type:model                      # by metadata tag
rspec --fail-fast                        # stop on first failure
```

## Best Practices

- One expectation per `it` block (unless testing remote/slow operations)
- Use `describe` for objects/methods, `context` for situations
- Use `let` (not instance variables) for test data
- Always pass explicit values in factories to avoid Mystery Guest anti-pattern
- Use `build` or `build_stubbed` when the record doesn't need to be saved
- Use `create` only when persistence is needed - it's slowest
- Limit `before(:all)` and `let!` - prefer lazy evaluation
- Use verifying doubles (`instance_double`) over plain doubles
- Block external HTTP with WebMock in all tests
- Use shared examples to DRY up repeated spec patterns
- Test behavior, not implementation details
