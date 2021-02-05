# users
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

# stocks
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| ticker| string |not null, indexed, unique|
| company | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index ticker, unique: true
* Price history will be requested from an external source 


# user_stocks
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| user_id| integer |not null|
| stock_id | integer |not null| 
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id is a foreign key that will be used to join with users table
* stock_id is a foreign key that will be used to join with stocks table
