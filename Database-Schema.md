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

## Albums

## Comments

## Visual
![Database Schema](https://i.imgur.com/gHQ43WV.png)