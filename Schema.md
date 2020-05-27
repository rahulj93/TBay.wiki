### Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|username|string|not null, indexed, unique|

### Products
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|description|string|---|

### Cart_items
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|---|---|---|

### Reviews
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|review|string|not null---|
|reviewer_id|integer|not null---|
