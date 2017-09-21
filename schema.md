# Database Schema

## users
| column name | data type | details |
| ---------- | --------- | --------|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## events
| column name | data type | details |
| ---------- | --------- | --------|
| `id` | integer | not null, primary key |
| `organizer_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `location` | string | not null |
| `start_date` | datetime | not null |
| `end_date` | datetime | not null |
| `image_url` | string | not null |
| `description` | string | not null |
| `category` | string | not null |
| `event_type` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `organizer_id` references `users`
* event model validates `category` inclusion in pre-determined array of categories

## tickets
| column name | data type | details |
| ---------- | --------- | --------|
| `id` | integer | not null, primary key |
| `event_id` | integer | not null, indexed, foreign key |
| `name` | string | not null |
| `quantity` | integer | not null |
| `price` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `event_id` references `events`

## registrations
| column name | data type | details |
| ---------- | --------- | --------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `ticket_id` | integer | not null, indexed, foreign key |
| `num_tickets` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `ticket_id` references `tickets`

## bookmarks
| column name | data type | details |
| ---------- | --------- | --------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `event_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `event_id` references `events`
* index on `[:user_id, :event_id], unique: true`