### Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|username|string|not null, indexed, unique|
|session_token|string|not null|
|password_digest|string|not null|
|funds  |integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Products
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|description|text|not null|
|price|integer|not null|
|seller_id| integer | not null|
|customer_id| integer | |

### Cart_items (this should be a joins table between products and users)
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|---|---|---|

### Reviews
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|review|text|not null|
|reviewer_id|integer|not null|
|product_id|integer|not null|
