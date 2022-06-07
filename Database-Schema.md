![capstone (2)](https://user-images.githubusercontent.com/60331384/172295834-51c3987f-9473-4a7b-a266-1f82be2b18b4.png)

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
| number | integer | not null |

* `user_id` references `user` table

## Week
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| block_id | integer | not null, fk |
| number | integer | not null |

* `block_id` references `block` table

## Day
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| week_id | integer | not null, fk |
| number | integer | not null |
| notes | text(400) | |
| date | datetime | not null |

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

## Notes
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| day_id | integer | not null, fk |
| content | text | |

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


