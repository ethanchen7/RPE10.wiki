![capstone](https://user-images.githubusercontent.com/60331384/172437537-cf47ce15-4c7b-4dd3-9f8d-89f5e375c78b.png)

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
| user_id | integer | not null, fk |
| name | string(40) | |

* `user_id` references `user` table

## Week
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| block_id | integer | not null, fk |
| start_date | datetime | not null |

* `block_id` references `block` table

## Day
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| week_id | integer | not null, fk |
| notes | text(400) | |

* `week_id` references `week` table

## Exercise
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| day_id | integer | not null, fk |
| name | string | not null |
| weight | integer | not null |
| sets | integer | not null |
| reps | integer | not null |
| rpe | integer | not null |

* `day_id` references `day` table

## Room 
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| user_id | integer | not null |

* `user_id` references `users` table

## Chat
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| room_id | integer | not null |
| user_id | integer | not null |
| message | string | not null |
| created_at | datetime | not null |

* `room_id` references `room` table
* `user_id` references `users` table


