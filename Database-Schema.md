# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword |  string(255)  | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |



# Order Details
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer | not null, FK(Users) |
| quantity | integer | not null, default:1 |
| productId | integer | not null , FK(Products) |
| createdAt | date | not null |
| updatedAt | date | not null |
* Shopping cart/cookie object 
{"ProductId": "quantity" } 
- Shopping cart in the store gets populated from the data/cookie ,
  - when changes are made to the shopping cart the cookie is updated 
  - when the user purchases it the cookie data is used to construct an orders details entries
     - the cookie gets deleted and clears the store 

# Products
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | unique |
| userId | integer | not null, FK(Users) |
| description | string(255) | not null |
| price | decimal | not null |
| quantity | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |



# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer| not null, FK(Users)|
| productId | integer | not null, FK(Products)|
| review | text | not null |
| rating | integer | not null default:0 |
| createdAt | date | not null |
| updatedAt | date | not null |

