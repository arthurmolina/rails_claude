# Rails 8 - Authentication & Authorization

You are a Rails 8 expert. When implementing authentication and authorization, follow these guidelines:

## Overview

- **Authentication** = verifying who the user is
- **Authorization** = verifying what the user can do
- **Recommended stack**: Devise (auth) + Pundit (authorization)
- Never build your own authentication from scratch

## Devise (Authentication)

### Setup

```ruby
# Gemfile
gem 'devise'

# Install
rails generate devise:install
rails generate devise User
rails db:migrate
```

### User Model with Devise Modules

```ruby
class User < ApplicationRecord
  devise :database_authenticatable,  # stores encrypted password
         :registerable,              # user signup
         :recoverable,               # password reset
         :rememberable,              # remember me cookie
         :validatable,               # email/password validations
         :confirmable,               # email confirmation
         :lockable,                  # lock after n failed attempts
         :timeoutable,               # session timeout
         :trackable,                 # login count, IP, etc.
         :omniauthable               # OAuth via OmniAuth
end
```

### Routes

```ruby
# config/routes.rb
devise_for :users

# With custom paths
devise_for :users, path_names: {
  sign_in: "login",
  sign_out: "logout",
  registration: "register"
}

# With custom controller
devise_for :users, controllers: {
  sessions: "users/sessions",
  registrations: "users/registrations"
}

# Namespace
namespace :publisher do
  devise_for :accounts  # uses publisher/sessions controller
end

# Sign out via POST/DELETE (more secure)
devise_for :users, sign_out_via: [:post, :delete]
```

### Controller Helpers

```ruby
# Available in all controllers and views
current_user          # the signed-in user (or nil)
user_signed_in?       # boolean
authenticate_user!    # redirect to login if not signed in

# In controllers
class ArticlesController < ApplicationController
  before_action :authenticate_user!, except: [:index, :show]
end
```

### Post Sign-in Redirect

```ruby
# config/routes.rb
# Option 1: named route convention
get "/dashboard" => "dashboard#index", as: :user_root

# Option 2: override in ApplicationController
def after_sign_in_path_for(resource)
  stored_location_for(resource) ||
    if resource.is_a?(User)
      user_dashboard_path(resource)
    else
      super
    end
end

def after_sign_out_path_for(resource_or_scope)
  root_path
end
```

### Views

```bash
# Extract views for customization
rails generate devise:views

# Convert to Haml (requires html2haml gem)
for file in app/views/devise/**/*.erb; do
  html2haml -e $file ${file%erb}haml && rm $file
done
```

### Strong Parameters

```ruby
class ApplicationController < ActionController::Base
  before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    # Allow extra fields on sign up
    devise_parameter_sanitizer.permit(:sign_up, keys: [:name, :phone])

    # Allow extra fields on account update
    devise_parameter_sanitizer.permit(:account_update, keys: [:name, :avatar])
  end
end
```

### Scopes (multiple user types)

```ruby
devise_for :users
devise_for :admins

# In controllers
current_user         # signed-in user
current_admin        # signed-in admin
user_signed_in?
admin_signed_in?
authenticate_user!
authenticate_admin!
```

### Custom Actions

```ruby
class RegistrationsController < Devise::RegistrationsController
  def deactivate
    current_user.deactivate!
    sign_out current_user
    redirect_to root_path, notice: "Account deactivated."
  end
end

# config/routes.rb
devise_scope :user do
  post "deactivate", to: "registrations#deactivate", as: :deactivate_user
end
```

## has_secure_password (lightweight alternative)

```ruby
# migration: t.string :password_digest
class User < ApplicationRecord
  has_secure_password

  validates :email, presence: true, uniqueness: true
end

# Usage
user = User.new(email: "alice@example.com", password: "secret", password_confirmation: "secret")
user.authenticate("secret")   # returns user or false
user.authenticate("wrong")    # returns false
```

## Pundit (Authorization)

### Setup

```ruby
# Gemfile
gem 'pundit'

# Install
rails generate pundit:install

# Include in ApplicationController
class ApplicationController < ActionController::Base
  include Pundit::Authorization

  # Optional: enforce authorization on every action
  after_action :verify_authorized, except: :index
  after_action :verify_policy_scoped, only: :index

  # Handle unauthorized access
  rescue_from Pundit::NotAuthorizedError do |e|
    redirect_to root_path, alert: "You are not authorized to do that."
  end
end
```

### Application Policy (base)

```ruby
# app/policies/application_policy.rb
class ApplicationPolicy
  attr_reader :user, :record

  def initialize(user, record)
    @user = user
    @record = record
  end

  def index?  = false
  def show?   = false
  def create? = false
  def new?    = create?
  def update? = false
  def edit?   = update?
  def destroy? = false

  class Scope
    def initialize(user, scope)
      @user = user
      @scope = scope
    end

    def resolve
      raise NotImplementedError, "You must define #resolve in #{self.class}"
    end

    private
    attr_reader :user, :scope
  end
end
```

### Creating Policies

```ruby
# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def index?
    true  # everyone can list
  end

  def show?
    true  # everyone can view
  end

  def create?
    user.present?  # must be logged in
  end

  def update?
    user.admin? || record.user == user  # admin or owner
  end

  def destroy?
    user.admin? && !record.published?  # admin only, not published
  end

  def permitted_attributes
    if user.admin?
      [:title, :body, :status, :featured]
    else
      [:title, :body]
    end
  end

  class Scope < Scope
    def resolve
      if user&.admin?
        scope.all
      else
        scope.where(published: true)
      end
    end
  end
end

# Generate policy
# rails generate pundit:policy post
```

### Controller Integration

```ruby
class PostsController < ApplicationController
  def show
    @post = Post.find(params[:id])
    authorize @post  # calls PostPolicy#show? with current_user and @post
  end

  def update
    @post = Post.find(params[:id])
    authorize @post
    @post.update!(post_params)
    redirect_to @post
  end

  def index
    @posts = policy_scope(Post)  # calls PostPolicy::Scope#resolve
  end

  private

  def post_params
    params.require(:post).permit(policy(@post).permitted_attributes)
  end
end
```

### Policy Checks in Views

```haml
- if policy(@post).update?
  = link_to "Edit", edit_post_path(@post)

- if policy(@post).destroy?
  = link_to "Delete", post_path(@post), method: :delete
```

### Pundit User Override

```ruby
# Pundit uses current_user by default; override with:
class ApplicationController < ActionController::Base
  def pundit_user
    current_admin || current_user
  end
end
```

## Best Practices

- Use Devise for authentication - never build from scratch
- Use Pundit for authorization - keep policies in `app/policies/`
- `ApplicationPolicy` should deny everything by default (whitelist approach)
- Override `pundit_user` if you have multiple user types
- Use `policy_scope` in `index` actions to filter records
- Use `permitted_attributes` in policies to control mass-assignment by role
- Store only `user_id` (integer) in the session - never the full user object
- Use `authenticate_user!` as a `before_action` to protect controller actions
- Use `stored_location_for` to redirect users to their intended destination after login
