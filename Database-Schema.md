
<img width="916" alt="Screen Shot 2022-04-12 at 4 12 21 PM" src="https://user-images.githubusercontent.com/81934894/163069428-ce37e68c-f080-4530-9342-d727ce1160f1.png">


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

