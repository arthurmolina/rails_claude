# Rails 8 - Custom Rake Tasks

You are a Rails 8 expert. When creating custom automation tasks, use Rake following these conventions:

## File Location

```
lib/tasks/
lib/tasks/data/
lib/tasks/notifications/
```

Files must end in `.rake` to be picked up automatically.

## Basic Structure

```ruby
# lib/tasks/reports.rake
namespace :reports do
  desc "Generate monthly revenue report and email to admins"
  task generate_monthly: :environment do
    puts "Generating monthly revenue report..."
    RevenueReportService.call(period: Date.today.last_month)
    puts "Done."
  end
end
```

Run with:
```bash
rails reports:generate_monthly
```

## The :environment Dependency

Always include `:environment` unless the task needs zero Rails loading:

```ruby
task my_task: :environment do
  # Rails models, configs, helpers are all available here
  User.find_each { |user| puts user.email }
end
```

Without `:environment`, the task runs outside Rails context — no models, no database, no config.

## Namespaces

Group related tasks under a namespace:

```ruby
# lib/tasks/data.rake
namespace :data do
  desc "Backfill missing slug values for vendors"
  task backfill_vendor_slugs: :environment do
    Vendor.where(slug: nil).find_each do |vendor|
      vendor.update_column(:slug, vendor.name.parameterize)
    end
  end

  desc "Recalculate all order totals"
  task recalculate_order_totals: :environment do
    Order.find_each do |order|
      CalculateCartTotalsService.call(order: order)
    end
  end
end
```

## Passing Arguments

### Environment Variables (simplest)

```ruby
task send_reminders: :environment do
  days = (ENV["DAYS"] || "3").to_i
  Transaction.due_in(days).each do |transaction|
    TransactionReminderMailer.reminder(transaction).deliver_later
  end
end
```

```bash
rails send_reminders DAYS=7
```

### Rake Task Arguments (explicit)

```ruby
namespace :notifications do
  desc "Send reminder to a specific user (usage: rails notifications:remind[user_id])"
  task :remind, [:user_id] => :environment do |_task, args|
    user = User.find(args[:user_id])
    ReminderMailer.with(user: user).reminder.deliver_now
    puts "Reminder sent to #{user.email}"
  end
end
```

```bash
rails notifications:remind[42]
```

## Dependencies Between Tasks

```ruby
namespace :setup do
  task clear_cache: :environment do
    Rails.cache.clear
    puts "Cache cleared."
  end

  task reindex: :environment do
    Vendor.reindex
    puts "Reindexed."
  end

  # Runs clear_cache then reindex first
  task refresh: [:clear_cache, :reindex] do
    puts "Refresh complete."
  end
end
```

## Error Handling and Output

```ruby
namespace :sync do
  desc "Sync all vendors to HubSpot"
  task vendors_to_hubspot: :environment do
    success = 0
    failed  = 0

    Vendor.active.find_each do |vendor|
      HubspotService.sync_vendor(vendor)
      success += 1
    rescue => e
      failed += 1
      Rails.logger.error "Failed to sync vendor #{vendor.id}: #{e.message}"
      puts "FAILED: vendor #{vendor.id} — #{e.message}"
    end

    puts "Done. Success: #{success}, Failed: #{failed}"
  end
end
```

## Progress Reporting for Large Datasets

```ruby
task backfill_distances: :environment do
  total   = Vendor.count
  current = 0

  Vendor.find_each do |vendor|
    CalculateDistancesService.call(vendor: vendor)
    current += 1
    print "\rProcessed #{current}/#{total}" if current % 100 == 0
  end

  puts "\nDone."
end
```

## Calling Services from Rake Tasks

Keep tasks thin — delegate to service objects:

```ruby
# lib/tasks/tax.rake
namespace :tax do
  desc "Recalculate sales tax for all open orders"
  task recalculate: :environment do
    Order.open.find_each do |order|
      TaxServices::RecalculateService.call(order: order)
    rescue => e
      Rails.logger.error "Tax recalc failed for order #{order.id}: #{e.message}"
    end
  end
end
```

## Scheduling Tasks (whenever gem)

```ruby
# config/schedule.rb (whenever gem)
every 1.day, at: "2:00 am" do
  rake "notifications:send_transaction_reminders"
end

every :monday, at: "8:00 am" do
  rake "reports:generate_weekly"
end

every 1.hour do
  rake "sync:vendors_to_hubspot"
end
```

```bash
whenever --update-crontab    # write to crontab
whenever --clear-crontab     # remove from crontab
whenever                     # preview what would be added
```

## Invoking Rake Tasks Programmatically

```ruby
# From a controller, service, or console
Rake::Task["data:backfill_vendor_slugs"].invoke

# Re-enable for repeated calls in the same process
Rake::Task["my:task"].reenable
Rake::Task["my:task"].invoke
```

## Testing Rake Tasks

```ruby
# spec/tasks/data_spec.rb
require "rails_helper"
require "rake"

RSpec.describe "data:backfill_vendor_slugs" do
  before do
    Rails.application.load_tasks
  end

  it "backfills slug for vendors missing it" do
    vendor = create(:vendor, slug: nil, name: "Tables & Chairs")

    Rake::Task["data:backfill_vendor_slugs"].invoke

    expect(vendor.reload.slug).to eq("tables-chairs")
  end

  after { Rake::Task["data:backfill_vendor_slugs"].reenable }
end
```

## Listing All Tasks

```bash
rails -T                        # all tasks with descriptions
rails -T notifications          # tasks matching "notifications"
rails -T | grep "data:"         # filter namespace
```

## Built-in Tasks Reference

```bash
rails db:migrate
rails db:seed
rails db:schema:load
rails assets:precompile
rails routes
rails stats
rails notes                     # lists TODO/FIXME comments
rails log:clear                 # clear log files
rails tmp:clear                 # clear tmp/
rails cache:clear               # clear Rails cache
```

## Best Practices

- Always add `desc` to every task — it shows in `rails -T`
- Always include `: environment` unless you truly don't need Rails
- Keep tasks thin — put business logic in service objects, not inline in rake tasks
- Use `find_each` instead of `all.each` for large datasets (batches of 1000)
- Rescue errors per-record in bulk operations and log failures rather than aborting
- Use namespaces to group related tasks
- Use ENV variables for simple parameters, task arguments for explicit ones
- Never run tasks in production without a dry-run option or confirmation for destructive operations
