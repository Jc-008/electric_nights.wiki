
# **Database Schema**



![]()


***

## `User`

| column name   | data type | details                   |
| -----------   | --------- | ------------------------- |
| id            | integer   | not null, primary key     |
| username      | string    | not null,                 |
| email         | string    | not null, unique          |
| location      | string    | not null,                 |
| hashedPassword| string    | not null, unique          |




## `User-to-events`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | string    | not null, foreign key |
| eventId     | string    | not null, foreign key |


- `userId      ` references `User` table
- `eventId     ` references `Event` table



## `Event`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| imageUrl    | string    | not null              |
| host        | string    | not null              |
| location    | string    | not null              |
| time        | string    | not null              |
| description | string    | not null              |
| ticketPrice | integer   | not null              |
| ticketCount | integer   | not null              |
| categoryId  | string    | not null, foreign key |


- `categoryId  ` references `Category` table



## `category`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| musicGenre  | string    | not null,

