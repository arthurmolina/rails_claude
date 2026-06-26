# Rails 8 - REST & Resources

You are a Rails 8 expert. When creating RESTful routes and resources, follow these guidelines:

## RESTful Routes Table

`resources :photos` generates these 7 routes:

| Helper | Route | Verb | Action |
|--------|-------|------|--------|
| photos_path | /photos | GET | index |
| photos_path | /photos | POST | create |
| new_photo_path | /photos/new | GET | new |
| edit_photo_path(:id) | /photos/:id/edit | GET | edit |
| photo_path(:id) | /photos/:id | GET | show |
| photo_path(:id) | /photos/:id | PATCH/PUT | update |
| photo_path(:id) | /photos/:id | DELETE | destroy |

## Basic Resource Declaration

```ruby
resources :photos
resources :photos, :videos, :articles  # multiple at once
```

## Singular Resources (Singletons)

For resources that exist as a single instance per user/context:

```ruby
resource :profile
resource :cart
resource :account
```

Generates all routes except `index` (no `:id` needed).

## Nested Resources

**Rule: Maximum 1 level of nesting** (Jamis Buck's rule):

```ruby
# Good - 1 level deep
resources :magazines do
  resources :ads
end
# generates /magazines/:magazine_id/ads/:id

# Avoid - too deep
resources :magazines do
  resources :ads do
    resources :clicks  # Don't do this
  end
end
```

## Shallow Nested Routes

```ruby
resources :posts do
  resources :comments, shallow: true
end
# /posts/:post_id/comments      (index, new, create)
# /comments/:id                 (show, edit, update, destroy)
```

Or use `shallow do`:
```ruby
shallow do
  resources :posts do
    resources :comments
  end
end
```

## Routing Concerns

Extract common nested routes:

```ruby
concern :commentable do
  resources :comments
end

concern :image_attachable do
  resources :images, only: :index
end

resources :messages, concerns: :commentable
resources :articles, concerns: [:commentable, :image_attachable]
```

## Custom Member & Collection Routes

```ruby
resources :photos do
  member do
    get :preview        # /photos/:id/preview
    post :approve       # /photos/:id/approve
  end

  collection do
    get :search         # /photos/search
    post :import        # /photos/import
  end
end

# Shorthand
resources :photos do
  get :preview, on: :member
  get :search, on: :collection
end
```

## Custom Action Names

```ruby
resources :photos, path_names: {
  new: "add",
  edit: "modify"
}
# /photos/add instead of /photos/new
```

## Mapping to Different Controllers

```ruby
resources :photos, controller: "images"
resources :user_permissions, controller: "admin/permissions"
```

## Controller-Only Resources

```ruby
resources :photos, only: [:index, :show]
resources :photos, except: [:destroy]
```

## Different Representations (Formats)

```ruby
# In controller
respond_to do |format|
  format.html
  format.json { render json: @photo }
  format.xml  { render xml: @photo }
end

# Route format constraint
resources :photos, constraints: { format: :json }
```

## to_param for Custom URLs

```ruby
class Article < ApplicationRecord
  def to_param
    "#{id}-#{title.parameterize}"
  end
end
# generates /articles/42-my-cool-article
```

## Best Practices

- Follow REST principles: stateless, uniform interface, CRUD maps to HTTP verbs
- Use `resources` (plural) for collections, `resource` (singular) for singletons
- Keep nesting to maximum 1 level deep
- Use `shallow: true` to reduce URL depth while maintaining context
- Extract repeated nested resource patterns with `concern`
- Only generate needed routes with `only:` or `except:` for better performance
- `GET` requests should never modify state (idempotent)
- Use `PATCH` for partial updates, `PUT` for full replacement
