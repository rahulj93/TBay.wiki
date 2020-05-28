### Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|username|string|not null, indexed, unique|
|session_token|string|not null|
|password_digest|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Products
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|description|string|not null|
|price|integer|not null|

### Cart_items
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|---|---|---|

### Reviews
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|review|string|not null|
|reviewer_id|integer|not null|
|product_id|integer|not null|
