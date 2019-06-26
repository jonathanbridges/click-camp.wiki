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
avatar_img_url | string | not null

* index on `username, unique: true`
* index on `session_token, unique: true`

