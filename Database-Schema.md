## `Users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique|
| email | string | not null, unique |
| hashedPassword | string | not null  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `Spots Table`
| column name | data type | details
| --- | --- | --- |
| id | integer | not null, primary key|
| userId | integer | not null, foreign key |
| city | varchar| not null |
| state | varchar| not null |
| country | varchar| not null |
| title| varchar| not null |
| details| varchar| not null |
| aboutThePlace | varchar| not null |
| price | varchar | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `userId` references `users` table

## `Reviews`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| review | text | not null |
| userId | integer | not null, foreign key |
| spotId | integer | not null, foreign key |
| score | integer | |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `userId` references `users` table
* `spotId` references `sports` table

## `Images`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| url | varchar | not null |
| spotId | integer | not null, foreign key |
* `spotId` references `spots` table
