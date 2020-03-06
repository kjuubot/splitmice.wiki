# Database Schema

## `users`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `friendships`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `friend_id` | integer | not null, foreign key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* `user_id` references `users`
* `friend_id` references `users`
* index on `user_id`
* index on `friend_id`
* index on `user_id` and `friend_id`, `unique: true`

## `expenses`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `amount` | float | not null |
| `date` | date | not null |
| `num_people` | integer | not null |
| `paid_status` | boolean | not null |
| `creator_id` | integer | not null, foreign key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* index on `creator_id`

## `splits`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `amount` | float | not null, foreign key |
| `expense_id` | integer | not null, foreign key |
| `recipient_id` | integer | not null, foreign key |
| `paid_status` | boolean | not null, foreign key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* `expense_id` references `expenses`
* `recipient_id` references `users`
* index on `expense_id`
* index on `recipient_id`