# Database Schema

## `users`

| column name   | data type     |details|
:--- |:---:|:---
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null
avatar_url | string | not null

* index on `username, unique: true`
* index on `session_token, unique: true`

## `listings`

| column name   | data type     |details|
:--- |:---:|:---
id | integer | not null, primary key
host_id | integer | not null, indexed, foreign key
name | string | not null, indexed, unique
description | textarea | not null
cost | integer | not null
check_in | date | not null, default (current_date + 1)
check_out | date | not null, default (current_date + 3)
geolocation | ? | not null
listing_preview_image_url | string | not null

* `host_id` references `users`
* index on `host_id`
* index on `session_token, unique: true`
* index on `name, unique: true`

## `listing_images`

| column name   | data type     |details|
:--- |:---:|:---
id | integer | not null, primary key
listing_id | string | not null, indexed, foreign key
image_url | string | not null

* `listing_id` references `listings`
* index on `listing_id`

## `reservations`

| column name   | data type     |details|
:--- |:---:|:---
id | integer | not null, primary key
camper_id | integer | not null, indexed, foreign key
listing_id | integer | not null, indexed, foreign key
check_in | date | not null
check_out | date | not null
created_at | datetime | not null
updated_at | datetime | not null

* `camper_id` references `users`
* index on `camper_id`
* `listing_id` references `listings`
* index on `listing_id`

## `reviews`
| column name   | data type     |details|
:--- |:---:|:---
id | integer | not null, primary key
reviewer_id | integer | not null, indexed, foreign key
listing_id | integer | not null, indexed, foreign key
text | textarea | not null

* `reviewer_id` references `users`
* index on `reviewer_id`
* `listing_id` references `listings`
* index on `listing_id`


