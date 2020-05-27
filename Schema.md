### Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|username|string|not null, indexed, unique|

### Products
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|---|---|---|

### Carts
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|---|---|---|

### Reviews
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
|review|string|---|
|reviewer_id|integer|---|
