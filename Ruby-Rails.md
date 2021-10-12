# ActiveRecord Queries
```ruby
# Get all Things sorted by creation time
latest_things = Thing.where(some_column: "some value").sort_by(&:created_at)
```