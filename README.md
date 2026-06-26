# Rails Claude Skills

A collection of **Claude Code custom skills** (slash commands) that encode Rails 8 best practices and conventions. Use them inside any Rails project to get consistent, opinionated guidance from Claude Code.

## What's Included

25 skills covering the full Rails 8 stack:

| Category | Skills |
|---|---|
| **Core** | `models`, `controllers`, `views`, `routing`, `config` |
| **Data** | `migrations`, `enums`, `query-objects`, `concerns` |
| **Business Logic** | `services`, `decorators`, `jobs`, `rake-tasks` |
| **Frontend** | `hotwire`, `forms`, `action-cable`, `action-text` |
| **Auth & Security** | `auth`, `security`, `sessions` |
| **Storage & Mail** | `active-storage`, `mailer`, `caching` |
| **Testing** | `rspec` |
| **API** | `resources` |

Each skill is a detailed prompt that teaches Claude Code how to write Rails 8 code following a service-oriented architecture — models handle data, services handle business logic, controllers stay thin.

The commands were built using **"Sustainable Web Development with Ruby on Rails"** by David Bryant Copeland and **"The Rails 8 Way"** by Obie Fernandez as foundational references.

## Installation

Clone this repo and copy the commands into your project's `.claude/` directory:

```bash
# From your Rails project root
mkdir -p .claude/commands
cp -r /path/to/rails_claude/.claude/commands/rails .claude/commands/rails
```

Or symlink if you want to stay in sync:

```bash
mkdir -p .claude/commands
ln -s /path/to/rails_claude/.claude/commands/rails .claude/commands/rails
```

## Usage

Inside Claude Code, invoke any skill with the `/rails:` prefix:

```
/rails:models      — Generate or refactor an Active Record model
/rails:controllers — Build a controller following thin-controller conventions
/rails:services    — Create a service object for business logic
/rails:migrations  — Write a migration with best practices
/rails:rspec       — Write RSpec tests
/rails:hotwire     — Add Turbo + Stimulus interactivity
```

All 25 skills are listed under `/rails:*` in Claude Code's slash command menu.

## Key Conventions

These skills enforce a consistent architecture:

- **Models** are for database access only — associations, validations, scopes, and derived attributes.
- **Services** (`app/services/`) hold all business logic.
- **Controllers** are treated as configuration — they parse params, call services, and render results.
- **Views** use Haml and partials, with decorators/presenters for display logic.
- **Tests** use RSpec with factories, following arrange/act/assert structure.

## Customization

Each skill is a standalone Markdown file in `.claude/commands/rails/`. Edit any file to adjust conventions for your project. You can also add new skills by creating additional `.md` files in the same directory.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed and configured
- A Rails 8 project (skills are written for Rails 8, but most advice applies to Rails 7+)

## License

MIT
