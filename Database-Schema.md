<img width="953" alt="Screen Shot 2022-04-12 at 3 16 33 PM" src="https://user-images.githubusercontent.com/81934894/163063951-377133bb-bc01-4607-b2fd-1010af7c3368.png">

## Users

| Column Name | Datatype | Details |
|-------------|----------|---------|
| id | integer | primary key |
| email | string | not null |
| username | string | not null |
| hashed_password | binary | not null |


## Forms

| Column Name | Datatype | Details |
|-------------|----------|---------|
| id | integer | primary key |
| form_url | string | |
| title | string | |
| field_type | json | not null |
| field_labels | json | |
| input_labels | json | |
| user_id | int | foreign key |
| all_entries | int | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Form Entries

| Column Name | Datatype | Details |
|-------------|----------|---------|
| id | integer | primary key |
| date | json | |
| email | json | |
| number | json | |
| telephone | json | |
| text | json | |
| textarea | json | |
| url | json | |
| form_id | int | foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

