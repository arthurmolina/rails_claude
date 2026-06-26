# Rails 8 - Action Cable (WebSockets)

You are a Rails 8 expert. When implementing real-time features, use Action Cable following these conventions:

## What is Action Cable?

Action Cable integrates WebSockets with Rails, enabling real-time bidirectional communication between client and server. Used for chat, notifications, presence indicators, live updates.

## Setup

Action Cable is included by default in Rails. Requires Redis as the adapter for multi-process deployments.

```yaml
# config/cable.yml
development:
  adapter: redis
  url: <%= ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } %>

test:
  adapter: test

production:
  adapter: redis
  url: <%= ENV["REDIS_URL"] %>
  channel_prefix: myapp_production
```

## Creating a Channel

```bash
rails generate channel Chat
# creates app/channels/chat_channel.rb
# creates app/javascript/channels/chat_channel.js
```

### Server-side Channel

```ruby
# app/channels/chat_channel.rb
class ChatChannel < ApplicationCable::Channel
  def subscribed
    chat_room = ChatRoom.find(params[:room_id])
    reject unless current_user.member_of?(chat_room)

    stream_for chat_room
    # Or stream from a named string:
    # stream_from "chat_room_#{params[:room_id]}"
  end

  def unsubscribed
    # Cleanup when the client disconnects
    stop_all_streams
  end

  # Client can call this method directly
  def speak(data)
    chat_room = ChatRoom.find(params[:room_id])
    Message.create!(
      content:   data["message"],
      user:      current_user,
      chat_room: chat_room
    )
  end
end
```

### Connection Authentication

```ruby
# app/channels/application_cable/connection.rb
module ApplicationCable
  class Connection < ActionCable::Server::Base::Connection
    identified_by :current_user

    def connect
      self.current_user = find_verified_user
    end

    private

    def find_verified_user
      if verified_user = User.find_by(id: cookies.encrypted[:user_id])
        verified_user
      else
        reject_unauthorized_connection
      end
    end
  end
end
```

## Client-side Channel (JavaScript)

```javascript
// app/javascript/channels/chat_channel.js
import consumer from "channels/consumer"

const chatChannel = consumer.subscriptions.create(
  { channel: "ChatChannel", room_id: chatRoomId },
  {
    connected() {
      console.log("Connected to ChatChannel")
    },

    disconnected() {
      console.log("Disconnected from ChatChannel")
    },

    received(data) {
      // Handle incoming data from the server
      const messages = document.getElementById("messages")
      messages.insertAdjacentHTML("beforeend", data.html)
      messages.scrollTop = messages.scrollHeight
    },

    speak(message) {
      this.perform("speak", { message })
    }
  }
)

// Trigger from UI
document.getElementById("send-btn").addEventListener("click", () => {
  const input = document.getElementById("message-input")
  chatChannel.speak(input.value)
  input.value = ""
})
```

## Broadcasting from Models

```ruby
# app/models/message.rb
class Message < ApplicationRecord
  belongs_to :chat_room
  belongs_to :user

  after_create_commit :broadcast_to_room

  private

  def broadcast_to_room
    ActionCable.server.broadcast(
      "chat_room_#{chat_room_id}",
      {
        html: ApplicationController.render(
          partial: "messages/message",
          locals: { message: self }
        )
      }
    )
  end
end
```

### With Turbo Streams (preferred in Rails 8)

```ruby
# app/models/message.rb
class Message < ApplicationRecord
  belongs_to :chat_room
  after_create_commit -> { broadcast_append_to chat_room, target: "messages" }
  after_update_commit -> { broadcast_replace_to chat_room }
  after_destroy_commit -> { broadcast_remove_to chat_room }
end
```

```haml
-# app/views/chat_rooms/show.html.haml
= turbo_stream_from @chat_room

#messages
  = render @chat_room.messages.order(:created_at)

= form_with model: [@chat_room, Message.new] do |f|
  = f.text_field :content
  = f.submit "Send"
```

## Broadcasting from Anywhere

```ruby
# From a controller
ActionCable.server.broadcast("notifications_#{user.id}", {
  type: "new_order",
  message: "You have a new order!"
})

# From a background job
class NotifyUserJob < ApplicationJob
  def perform(user_id, message)
    ActionCable.server.broadcast("user_#{user_id}", { message: message })
  end
end
```

## Presence Channel Pattern

```ruby
# app/channels/presence_channel.rb
class PresenceChannel < ApplicationCable::Channel
  def subscribed
    stream_from "presence_#{params[:room]}"
    track_online
  end

  def unsubscribed
    track_offline
  end

  private

  def track_online
    Redis.current.sadd("online_#{params[:room]}", current_user.id)
    broadcast_presence
  end

  def track_offline
    Redis.current.srem("online_#{params[:room]}", current_user.id)
    broadcast_presence
  end

  def broadcast_presence
    online_ids = Redis.current.smembers("online_#{params[:room]}")
    ActionCable.server.broadcast("presence_#{params[:room]}", {
      online_count: online_ids.size,
      user_ids: online_ids
    })
  end
end
```

## Notification Channel Pattern

```ruby
# app/channels/notification_channel.rb
class NotificationChannel < ApplicationCable::Channel
  def subscribed
    stream_for current_user
  end
end

# Broadcasting a notification
NotificationChannel.broadcast_to(
  user,
  { type: "alert", message: "Your order has shipped!" }
)
```

```javascript
// app/javascript/channels/notification_channel.js
import consumer from "channels/consumer"

consumer.subscriptions.create("NotificationChannel", {
  received(data) {
    if (data.type === "alert") {
      showToast(data.message)
    }
  }
})
```

## Testing Action Cable

```ruby
# spec/channels/chat_channel_spec.rb
require "rails_helper"

RSpec.describe ChatChannel, type: :channel do
  let(:user)      { create(:user) }
  let(:chat_room) { create(:chat_room) }

  before { stub_connection current_user: user }

  describe "#subscribed" do
    context "when user is a member" do
      before { chat_room.members << user }

      it "subscribes and streams for the chat room" do
        subscribe(room_id: chat_room.id)
        expect(subscription).to be_confirmed
        expect(streams).to include(ChatChannel.broadcasting_for(chat_room))
      end
    end

    context "when user is not a member" do
      it "rejects the subscription" do
        subscribe(room_id: chat_room.id)
        expect(subscription).to be_rejected
      end
    end
  end

  describe "#speak" do
    before do
      chat_room.members << user
      subscribe(room_id: chat_room.id)
    end

    it "creates a message" do
      expect {
        perform :speak, message: "Hello!"
      }.to change(Message, :count).by(1)
    end
  end
end
```

## Mounting and Routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
  mount ActionCable.server => "/cable"
  # rest of routes...
end
```

## Best Practices

- Always authenticate in `Connection#connect` — reject unauthorized connections immediately
- Use `stream_for record` instead of `stream_from "string"` when possible — safer and auto-namespaced
- Prefer Turbo Streams broadcasting for simple model updates — less boilerplate
- Use Action Cable directly for custom bidirectional communication (chat, games, presence)
- Always `stop_all_streams` in `unsubscribed` to prevent memory leaks
- Keep channel methods thin — delegate to service objects or models
- Use Redis adapter in production — never the `async` adapter (single-process only)
- Avoid sending sensitive data over broadcast — recipients share the same channel stream
- Test channels with `stub_connection` — no HTTP request needed
