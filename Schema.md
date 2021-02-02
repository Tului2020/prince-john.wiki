# Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| username| string |not null, indexed, unique|
| email | string |not null, indexed, unique|
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index username, unique: true
* index email, unique: true
* index session_token, unique: true

# Stocks
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| ticker| string |not null, indexed, unique|
| price_history | string |not null, unique| 
| company | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index ticker, unique: true
* price_history will point to a JSON file


# User_Stock
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| user_id| integer |not null|
| stock_id | integer |not null| 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index ticker, unique: true
* price_history will point to a JSON file

