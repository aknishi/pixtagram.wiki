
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
| user_id         | integer     | not null                      |