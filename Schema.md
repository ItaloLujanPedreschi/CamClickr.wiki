# Postgres Database Schema

## users

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|fname|string|not null, indexed, unique|
|lname|string|not null, indexed, unique|
|age|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|date|not null|
|updated_at|date|not null|
 * index on email, unique: true
 * index on session_token, unique: true

## photos

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|description|text|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on user_id

## albums

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|name|string|not null|
|description|text|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on author_id

## album_photo_link

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|album_id|integer|not null, indexed, foreign key|
|photo_id|integer|not null, indexed, foreign key|
|created_at|date|not null|
|updated_at|date|not null|
 * photo_id references photo
 * index on photo_id
 * album_id references album
 * index on album_id

## comments

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|photo_id|integer|not null, indexed, foreign key|
|body|string|not null|
|created_at|date|not null|
|updated_at|date|not null|
 * user_id references users
 * index on author_id
 * photo_id references photos
 * index on photo_id

## tags

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|date|not null|
|updated_at|date|not null|

## tag_photo_link

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|tag_id|integer|not null, indexed, foreign key|
|photo_id|integer|not null, indexed, foreign key|
|created_at|date|not null|
|updated_at|date|not null|
 * photo_id references photo
 * index on photo_id
 * tag_id references album
 * index on tag_id