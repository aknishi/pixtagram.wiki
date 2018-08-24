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

* Users have many posts, and many comments.
* User also have many liked_posts through posts.
* Users follow many users, as well as have many followers.

## Posts
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| photo           | img         | not null                      |
| body            | text        |                               |
| location        | string      |                               |
| user_id         | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

* Posts belong to a user and have many likes and many comments.

## Likes
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| user_id         | integer     | not null, index, foreign_key  |
| post_id         | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

* A like belongs to a post or to a comment.

## Comments
|     Column      |  Data-Type  |           Details             |
| --------------- | ----------- | ----------------------------- |
| id              | integer     | not null, primary_key, unique |
| body            | text        | not null,                     |
| user_id         | integer     | not null, index, foreign_key  |
| post_id         | integer     | not null, index, foreign_key  |
| comment_id      | integer     | not null, index, foreign_key  |
| date_created	  | integer	| not null                      |

* A comment belongs to a user and to a post. 
* A comment can have many replies which are also comments, i.e. a comment can belong to a parent comment.