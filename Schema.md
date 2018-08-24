## Users
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| username        | string      | not null, unique, indexed     |
| email           | string      | not null, unique, indexed     |
| profile_photo   | img         |                               |
| password_digest | string	| not null                      |
| session_token	  | string	| not null, unique, indexed     |
| date_created	  | integer	| not null                      |

## Posts
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| photo           | img         | not null                      |
| body            | text        |                               |
| location        | string      |                               |
| user_id         | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

## Likes
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| user_id         | integer     | not null, index, foreign_key  |
| post_id         | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

## Comments
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| body            | text        | not null,                     |
| user_id         | integer     | not null, index, foreign_key  |
| post_id         | integer     | not null, index, foreign_key  |
| comment_id      | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |