# Rails 8 - Routing

You are a Rails 8 expert. When creating or modifying `config/routes.rb`, follow these guidelines.

## Core Principles

1. **Always use canonical `resources` routes** — never hand-craft routes with `get`, `post`, etc. for your own resources
2. **Never configure routes that aren't being used** — always use `only:` to list the actions you actually implement
3. **Vanity/custom URLs should redirect to canonical routes**
4. **Don't create custom actions — create more resources**
5. **Use nested routes strategically**

## Basic Structure

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root "home#index"

  resources :widgets, only: [:index, :show, :new, :create, :edit, :update, :destroy]
  resources :manufacturers, only: [:show, :index]

  namespace :admin do
    resources :users, only: [:index, :show, :destroy]
  end
end
```

## Always Use `resources` with `only:`

Using `resources` without `only:` creates 8 routes, most of which your app may not support. This makes `bin/rails routes` misleading:

```ruby
# WRONG - creates 8 routes, only 1 is implemented
resources :widgets

# RIGHT - only configure routes you actually implement
resources :widgets, only: [:show]
```

Never configure a route your app doesn't respond to. It creates confusion, wastes memory, and allows URL helpers to generate routes that return 404.

Never use `except:` — prefer `only:` which is explicit and unambiguous.

## Never Hand-Craft Routes for Your Own Resources

```ruby
# WRONG - loses URL helpers, creates inconsistency
get "manufacturer/:id", to: "manufacturers#show"

# RIGHT - use resources
resources :manufacturers, only: [:show]
```

Hand-crafted routes require you to either build URLs with string interpolation or create your own URL helpers. `resources` gives you `manufacturer_path(@manufacturer)` for free.

## Vanity URLs Redirect to Canonical Routes

User-facing URLs (for marketing, SEO, etc.) should be created **in addition to** canonical routes, and redirect to them:

```ruby
# config/routes.rb

resources :widgets, only: [:index, :show]

####
# Custom routes start here
#
# For each new custom route:
#   * Be sure you have the canonical route declared above
#   * Document why it's needed
#   * Explain anything non-standard

# Used in podcast ads for the 'amazing' campaign
get "/amazing", to: redirect("/widgets")
```

The canonical route is for developers. The vanity URL is for users. Keep them separate.

## Don't Create Custom Actions — Create More Resources

When you need a new action that doesn't fit the standard 7, don't add a custom action to an existing resource. Create a new resource instead.

```ruby
# WRONG - proliferates custom actions, diverges from Rails conventions
resources :widgets, only: [:show] do
  post "update_rating"  # custom action
end

# RIGHT - model the rating as its own resource
resources :widgets, only: [:show]
resources :widget_ratings, only: [:create]
```

Resource-focused design keeps controllers small, routes predictable, and aligns with how HTTP works (resources + standard verbs).

## Nested Routes

Use nested routes for resources that only make sense in context of a parent:

```ruby
resources :manufacturers, only: [:show] do
  resources :widgets, only: [:index, :show]
end
# => /manufacturers/:manufacturer_id/widgets
# => /manufacturers/:manufacturer_id/widgets/:id
```

Keep nesting to one level. Deep nesting creates long, complex URLs and couples controllers tightly.

## Namespace for Admin Sections

```ruby
namespace :admin do
  resources :users, only: [:index, :show, :destroy]
  resources :widgets, only: [:index, :edit, :update]
end
# => /admin/users, Admin::UsersController
```

## Listing Routes

```bash
bin/rails routes              # all routes
bin/rails routes -g widgets   # filter by name
bin/rails routes -c users     # filter by controller
```

Run this frequently to verify your routes are accurate. If the output of `bin/rails routes` doesn't match what your app actually handles, fix it.

## Best Practices

- Use `resources` with `only:` for every resource — always
- `bin/rails routes` should be an accurate description of your app
- Group related resources together in `config/routes.rb`
- Vanity/marketing URLs go in a clearly-marked section at the bottom with comments explaining them
- Never add a custom action — define a new resource instead
- Prefer `namespace` over `scope` for admin sections
- Comments in `config/routes.rb` are valuable — routes are stable and comments won't go stale
