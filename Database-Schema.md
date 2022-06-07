![capstone (1)](https://user-images.githubusercontent.com/60331384/172293367-ded67860-83b5-4484-a58f-9728490ebf85.png)

## User
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| first_name    | string(40)    | not null |
| last_name    | string(40)    | not null |
| email       | string     | unique, not null |
| hashedPassword    | string  | not null |