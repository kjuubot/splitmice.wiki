# Database Schema

## `users`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `groups`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

## `memberships`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `group_id` | integer | not null, foreign key |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* `user_id` references `users`
* `group_id` references `groups`

## `expenses`
| **column name** | **data type** | **details** |
|---|:-:|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `amount` | float | not null |
| `payer_id` | integer | not null |
| `group_id` | integer | not null |
| `created at` | datetime | not null |
| `updated at` | datetime | not null |

* payer_id references `users`
* group_id references `groups`