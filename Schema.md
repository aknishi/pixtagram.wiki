Users
Column	Data-Type	Details
id	integer	not null, primary_key, unique
username	string	not null, unique, indexed
password_digest	string	not null
session_token	string	not null, unique, indexed
date_created	integer	not null
A user has many products, reviews, and a shopping cart.
Username and session_token are indexed