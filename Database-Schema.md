![capstone (1)](https://user-images.githubusercontent.com/60331384/172293367-ded67860-83b5-4484-a58f-9728490ebf85.png)

## User
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| first_name    | string(40)    | not null |
| last_name    | string(40)    | not null |
| email       | string     | unique, not null |
| hashedPassword    | string  | not null |

## Block
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| user_id | integer | not null |
| name | string(40) | |
| number | integer | not null |

* `**user_id**` references `**user**` table

## Week
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| number | integer | not null |

## Day
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| number | integer | not null |
| notes | text(400) | |
| date | datetime | not null |

## Exercise
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name | string | not null |
| weight | integer | not null |
| sets | integer | not null |
| reps | integer | not null |
| rpe | integer | not null |

## Chat
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| room_id | integer | not null |
| user_id | integer | not null |
| message | string | not null |
| created_at | datetime | not null |

## Room 
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| user_id | integer | not null |