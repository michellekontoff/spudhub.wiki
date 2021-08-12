# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| hashed_password |  string(255)  | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |



# Order Details
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| order_id | integer | not null, FK(Orders) |
| quantity | integer | not null, default:1 |
| product_id | integer | not null , FK(Products) |
| created_at | date | not null |
| updated_at | date | not null |
* Shopping cart/cookie object 
{"product_id": "quantity" } 
- Shopping cart in the store gets populated from the data/cookie ,
  - when changes are made to the shopping cart the cookie is updated 
  - when the user purchases it the cookie data is used to construct an orders details entries
     - the cookie gets deleted and clears the store 

# Products
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | unique |
| user_id | integer | not null, FK(Users) |
| description | string(255) | not null |
| price | decimal | not null |
| quantity | integer | not null |
| created_at | date | not null |
| updated_at | date | not null |

# Orders 
| column name  | datatype |       details       |   
|------------|--------|-------------------|
| id      |  integer |     not null, PK    |   
| user_id   |  integer | not null, FK(Users) |   
| total_price |  decimal |       not null      |   
| created_at  |   date   |       not null      |   
| updated_at  |   date   |       not null      |   

# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | integer| not null, FK(Users)|
| product_id | integer | not null, FK(Products)|
| review | text | not null |
| rating | integer | not null default:0 |
| created_at | date | not null |
| updated_at | date | not null |


![Database Schema](https://i.imgur.com/R17PzpD.png)
