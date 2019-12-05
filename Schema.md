## APP SCHEMA

### Users Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|username   | string        |null: false, index: true, unique: true |
|email   | string        |null: false, index: true, unique: true |
|password_digest   | string  |null: false, index: true         |
|session_token   | string        |null: false, index: true |
|timestamps (created_at/updated_at)   | datetime        | |
-------------------------------------------------------------

### Movies Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|title   | string        |null: false, index: true |
|year   | date  |null: false, index: true         |
|description   | string        |null: false |
|img_url   | string  |null: false         |
|video_url   | string  |null: false         |
|rating   | string        |null: false |
|runtime   | integer        |null: false |
|timestamps (created_at/updated_at)   | datetime        | |
-------------------------------------------------------------

### Genres Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|name   | string        |null: false, index: true, unique: true |
|timestamps (created_at/updated_at)   | datetime        | |
-------------------------------------------------------------

### GenreLinks Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|movie_id   | integer        |null: false, index: true |
|genre_id   | integer        |null: false, index: true |
|timestamps (created_at/updated_at)   | datetime        | |
|{movie_id, genre_id}   | integer        |index: true, unique: true |
-------------------------------------------------------------
*movie_id references movies

*genre_id references movies

### Profile Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|name   | string        |null: false, index: true |
|user_id   | integer        |null: false, index: true |
|timestamps (created_at/updated_at)   | datetime        | |
-------------------------------------------------------------
*user_id references user

### Watchlist Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|profile_id   | integer        |null: false, index: true |
|movie_id  | integer        |null: false, index: true |
|timestamps (created_at/updated_at)   | datetime        | |
|{movie_id, profile_id}   | integer        |index: true, unique: true |
-------------------------------------------------------------


### Likes Table
| Columns   |   Data Type   |   Notes                               |
|:---------:|:-------------:|:--------------------------------------|
|id         | bigInt        |primary key                            |
|profile_id   | integer        |null: false, index: true |
|movie_id  | integer        |null: false, index: true |
|timestamps (created_at/updated_at)   | datetime        | |
|{movie_id, profile_id}   | integer        |index: true, unique: true |
-------------------------------------------------------------