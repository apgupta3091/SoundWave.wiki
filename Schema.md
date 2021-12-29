# Postgres Database Schema

## `Users`
|**column name**|**data types**|**details**|
|---|---|---|
|`id`|integer   |not null, primary key   |
|`username`|string   |not null,  indexed, unique   |
|`email`|string    |not null,indexed, unique   |
|`password_digest`|string    |not null   |
|`session_token`|string    | not null, indexed, unique  |
|`created_at`|datetime  |not null   |
|`updated_at`|datetime   |not null   |

- index on `username, unique:true`
- index on `email, unique:true`
- index on `session_token, unique:true`
- `has_many songs`
- `has_many comments`

## `Songs`
|**column name**|**data types**|**details**|
|---|---|---|
|`id`|integer   |not null, primary key   |
|`artist_id`|integer   |not null,  indexed, foreign_key   |
|`title`|string    |not null, indexed   |
|`created_at`|datetime  |not null   |
|`updated_at`|datetime   |not null   |

- `artist_id` references `users`
- index on `artist_id`
- index on `title`
- `belongs_to user`
- `has_many comments`

## `Comments`
|**column name**|**data types**|**details**|
|---|---|---|
|`id`|integer   |not null, primary key   |
|`content`|string   |not null  |
|`artist_id`|integer   |not null,  indexed, foreign_key   |
|`song_id`|integer    |not null, indexed, foreign_key  |
|`created_at`|datetime  |not null   |
|`updated_at`|datetime   |not null   |

- `user_id` references `users`
- `song_id` references `songs`
- index on `user_id`
- index on `song_id`
- `belongs_to user`
- `belongs_to song`