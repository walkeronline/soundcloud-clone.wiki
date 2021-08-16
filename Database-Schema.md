# Database Schema

## Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| userName       | varchar(50)  | not null, unique      |
| email          | varchar(100) | not null, unique      |
| hashedPassword | varchar      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

## Songs
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| albumId     | int       |                       |
| url         | varchar   | not null              |
| title       | varchar   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
- userId references Users.id
- albumId references Albums.id


## Albums
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| title       | varchar   | not null              |
| imageUrl    | varchar   |                       |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
- userId references Users.id

## Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| songId      | int       | not null              |
| body        | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedat   | timestamp | not null              |
- userId references Users.id
- songId references Songs.id

## Visual
![Database Schema](https://i.imgur.com/gHQ43WV.png)