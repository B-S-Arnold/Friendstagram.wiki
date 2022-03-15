
![Friendstagram](https://user-images.githubusercontent.com/89806866/158418195-6ea6e555-eb6d-40e3-9b5a-01af7b2c5294.png)

# Users

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| email | string | not null, unique |
| user_name | string | not null, unique |
| full_name | string | not null |
| hashed_password | string | not null |
| profile_imageId | int |  |
| bio | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* profile_picId references **images** table

# Images

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userId | int| not null, foreign key |
| picture | string | not null |
| caption | text |  |
| edited | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* userId references **users** table

# Comments

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userId | integer | not null, foreign key |
| imageId | integer | not null, foreign key |
| content | text | not null |
| edited | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* userId references **users** table
* imageId references **images** table


# Likes

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| imageId | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* userId references **users** table
* imageId references **images** table