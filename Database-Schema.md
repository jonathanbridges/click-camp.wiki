## `users`

| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `session_token, unique: true`

* `camper` has_many `reservations`
* `host` has_many `listings`
* `camper` has_many `reviews`

## `listings`

| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`host_id` | integer | not null, indexed, foreign key
`location_id` | integer | not null, indexed, foreign key
`name` | string | not null
`description` | textarea | not null
`cost` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `host_id` references `users`
* index on `host_id`
* `location_id` references `locations`
* index on `location_id`
* index on `name, unique: true`

* `listing` has_one `host`
* `listing` has_many `locations`
* `listing` has_many `reservations`
* `listing` has_many `categories` through `category_listing`
* `listing` has_many `reviews`

## `locations`
| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`listing_id` | integer | not null, indexed, foreign key
`lat` | float | not null
`long` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `listing_id` references `listings`
* index on `listing_id`

* `location` belongs_to `listing`

## `categories`
| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`category` | string | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `category` belongs_to `listing` through `category_listings`

## `category_listings`
| column name   | data type     |details|
:--- |:---:|:---
`category_id` | integer | not null, indexed, foreign key
`listing_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `category_id` references `categories`
* index on `category_id`
* `listing_id` references `listings`
* index on `listing_id`

* `category_listing` has_one `category`
* `category_listing` has_one `listing`

## `reservations`

| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`camper_id` | integer | not null, indexed, foreign key
`listing_id` | integer | not null, indexed, foreign key
`confirmed` | boolean | not null, default false
`check_in` | date | not null
`check_out` | date | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `camper_id` references `users`
* index on `camper_id`
* `listing_id` references `listings`
* index on `listing_id`

* `reservation` belongs_to `camper`
* `reservation` belongs_to `listing`

## `reviews`
| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`reviewer_id` | integer | not null, indexed, foreign key
`listing_id` | integer | not null, indexed, foreign key
`text` | textarea | not null
`recommends` | boolean | not null, default false

* `reviewer_id` references `users`
* index on `reviewer_id`
* `listing_id` references `listings`
* index on `listing_id`

* `review` belongs_to `user`
* `review` belongs_to `listing`