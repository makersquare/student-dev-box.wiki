One of the features we have packed into your student dev box is Postgres running on Vagrant's Linux Box.

Students will need this to mirror Heroku's Production environment on their local machine, since Rails uses SQLite by default.

In a Rails project follow these steps.  

In your `Gemfile`, include: 

```ruby
gem 'pg'
```

Take out: 

```ruby
gem 'sqlite3'
```

Then in the `config/` directory, create a file called `config/database.yml`.

This file will look like:

```ruby
development:
  adapter: postgresql
  database: myappname-development
  host: localhost

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  adapter: postgresql
  database: myappname-test
  host: localhost

production:
  adapter: postgresql
  database: myappname-production
  host: localhost
```

## How to set keys on Postgres on Heroku

```ruby
heroku config:set SAMPLE_API_KEY=xxxxxxxxxxxxxxxxx
```