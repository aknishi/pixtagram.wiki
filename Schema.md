## Users
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| name            | string      | not null, unique, indexed     |
| username        | string      | not null, unique, indexed     |
| email           | string      | not null, unique, indexed     |
| password_digest | string	| not null                      |
| session_token	  | string	| not null, unique, indexed     |
| date_created	  | integer	| not null                      |

* Users have many posts, and many comments.
* User also have many liked_posts through posts.
* Users follow many users, as well as have many followers.

## Posts
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| body            | text        |                               |
| location        | string      |                               |
| user_id         | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

* Posts belong to a user and have many likes and many comments.

## Likes
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| liker_id        | integer     | not null, index, foreign_key  |
| likeable_id     | integer     | not null, index, foreign_key  |
| likeable_type   | string      | not null                      |
| date_created	  | integer	| not null                      |

* A like belongs to a post or to a comment.

## Comments
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| body            | text        | not null,                     |
| author_id       | integer     | not null, index, foreign_key  |
| post_id         | integer     | not null, index, foreign_key  |
| comment_id      | integer     | not null, index, foreign_key  |
| like_count	  | integer	| default: 0, not null          |
| date_created	  | integer	| not null                      |


* A comment belongs to a user and to a post. 
* A comment can have many replies which are also comments, i.e. a comment can belong to a parent comment.

## Notifications
|     Column        |  Data-Type  |           Details             |
| ----------------- | ----------- | ----------------------------- |
| id                | integer     | not null, primary_key, unique |
| creator_id        | integer     | not null, index, foreign_key  |
| receiver_id       | integer     | not null, index, foreign_key  |
| post_id           | integer     | not null, index, foreign_key  |
| notification_type | string      | not null                      |
| date_created	    | integer	  | not null                      |


* A comment belongs to a user and to a post. 
* A comment can have many replies which are also comments, i.e. a comment can belong to a parent comment.