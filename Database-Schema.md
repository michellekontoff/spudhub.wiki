# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword |  string(255)  | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |



# Shopping Cart
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | not null |
| userId | integer | not null, FK(Users) |
| createdAt | date | not null |
| updatedAt | date | not null |



# Products
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | unique |
| userId | integer | not null, FK(Users) |
| description | string(255) | not null |
| price | integer | not null |
| quantity | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |



# Shopping List (joins table)
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| productId | integer| not null, FK(Products)|
| shoppingCartId | integer | not null, FK(Shopping Cart) |
| createdAt | date | not null |
| updatedAt | date | not null |



# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer| not null, FK(Users)|
| productId | integer | not null, FK(Products)|
| review | text | not null |
| rating | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

