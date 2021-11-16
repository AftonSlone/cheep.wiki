## users

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| username       | string        | not null, unique        |
| name           | string        |                         |
| email          | string        | not null, unique        |
| hashedPassword | string        | not null                |
| profile_photo  | string        |                         |
| bio            | text          |                         |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |


## cheeps

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| user_id        | integer       | not null, foreign key   |
| content        | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* user_ud references users

## cheep_photos

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| cheep_id       | integer       | not null, foreign key   |
| photo_url      | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* cheep_id references cheeps







## replies

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| user_id        | integer       | not null, foreign key   |
| cheep_id       | integer       | not null, foreign key   |
| content        | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* user_ud references users
* cheep_id references cheeps

## reply_photos

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| reply_id       | integer       | not null, foreign key   |
| photo_url      | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* reply_id references replies









## messages

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| user_id        | integer       | not null                |
| content        | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* user_ud references users

## message_photos

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| message_id     | integer       | not null, foreign key   |
| photo_url      | string        | not null                |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

* message_id references cheeps








## cheep_likes

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| user_id        | integer       | not null, foreign key   |
| cheep_id       | integer       | not null, foreign key   |

* user_id references users
* cheep_id references cheeps



## recheeps

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| user_id        | integer       | not null, foreign key   |
| cheep_id       | integer       | not null, foreign key   |

* user_id references users
* cheep_id references cheeps


## follows

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| follower_id    | integer       | not null, foreign key   |
| followed_id    | integer       | not null, foreign key   |

* follower_id references users
* followed_id references users
