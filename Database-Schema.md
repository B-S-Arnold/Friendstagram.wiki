
![Friendstagram](https://user-images.githubusercontent.com/89806866/158439632-20777478-0216-4190-aacd-98689857837b.png)


# Users

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| email | string | not null, unique |
| user_name | string | not null, unique |
| full_name | string | not null |
| hashed_password | string | not null |
| profile_image_id | int | foreign key |
| bio | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* profile_image_id references **images** table

# Images

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| user_id | int| not null, foreign key |
| picture | string | not null |
| caption | text |  |
| edited | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references **users** table

# Comments

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| content | text | not null |
| edited | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references **users** table
* image_id references **images** table


# Likes

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references **users** table
* image_id references **images** table