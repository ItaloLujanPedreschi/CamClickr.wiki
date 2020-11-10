# Postgres Database Schema

## users

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|date|not null|
|updated_at|date|not null|
 * index on username, unique: true
 * index on email, unique: true
 * index on session_token, unique: true

## photos

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|album_id|integer|indexed, foreign key|
|url|string|not null|
|description|text|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on author_id
 * album_id references albums
 * index on album_id

## albums

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|name|string|not null|
|url|string|not null|
|description|text|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on author_id

## comments

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|photo_id|integer|not null, indexed, foreign key|
|parent_comment_id|integer|indexed, foreign key|
|body|string|not null|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on author_id
 * photo_id references photos
 * index on photo_id
 * parent_comment_id references comments
 * index on parent_comment_id