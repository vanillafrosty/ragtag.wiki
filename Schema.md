# Database Schema

(All tables will have timestamps columns [created_at, updated_at])

## Users

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique
first_name      | string    | not null
last_name       | string    | not null

## Images

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_url       | string    | not null


## Posts

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed
user_id         | integer   | not null, indexed
body            | text      | 

## Comments

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
post_id         | integer   | not null, indexed
user_id         | integer   | not null, indexed
body            | text      | not null

## Hashtags

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | text      | not null

## Hashtags_Posts

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
post_id         | integer   | not null, indexed
hashtag_id      | integer   | not null, indexed

## Likes

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
post_id         | integer   | not null, indexed
user_id         | integer   | not null, indexed

## Follows

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
follower_id     | integer   | not null, indexed
followee_id     | integer   | not null, indexed

## Tags

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, unique
user_id         | integer   | not null, unique, indexed

## Tags_Posts

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
post_id         | integer   | not null, indexed
tag_id          | integer   | not null, indexed


