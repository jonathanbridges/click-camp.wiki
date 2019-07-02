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
* index on `location_id`

## `categories`
| column name   | data type     |details|
:--- |:---:|:---
`id` | integer | not null, primary key
`category` | string | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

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