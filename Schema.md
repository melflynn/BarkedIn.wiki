
## `users`
| **Column**                | **Data Type** | **Details**                   |
|---------------------------|---------------|-------------------------------|
| `id`                      | integer       | not null, primary key         |
| `first_name`              | string        | not null, indexed             |
| `last_name`               | string        | not null, indexed             |
| `email`                   | string        | not null, indexed, unique     |
| `job_title`               | string        |                               |
| `about_me`                | string        |                               |
| `password_digest`         | string        | not null, unique              |
| `session_token`           | string        | not null, indexed, unique     |
| `created_at`              | datetime      | not null                      |
| `updated_at`              | datetime      | not null                      |

```has_many :connections
has_many :posts
has_many :comments
has_many :reactions
has_many :user_skills```)


## `connections`
Joins Table
| **Column**      | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `connection_id` | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## `posts`
| **Column**   | **Data Type** | **Details**                    |
|--------------|---------------|--------------------------------|
| `id`         | integer       | not null, primary key          |
| `author_id`  | integer       | not null, indexed, foreign key |
| `body`       | text          | not null                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |

## `comments`
| **Column**          | **Data Type** | **Details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `post_id`           | integer       | not null, indexed, foreign key |
| `author_id`         | integer       | not null, indexed, foreign key |
| `parent_comment_id` | integer       | optional, indexed, foreign key |
| `body`              | string        | not null                       |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

## `reactions`
Joins Table
| **Column**        | **Data Type** | **Details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `post_id`         | integer       | not null, indexed, foreign key |
| `liker_id`        | integer       | not null, indexed, foreign key |
| `reaction_type`   | string        | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## `skills`
| **Column**   | **Data Type** | **Details**           |
|--------------|---------------|-----------------------|
| `id`         | integer       | not null, primary key |
| `title`      | string        | not null, unique      |
| `created_at` | datetime      | not null              |
| `updated_at` | datetime      | not null              |

## `user_skills`
Joins Table
| **Column**   | **Data Type** | **Details**                    |
|--------------|---------------|--------------------------------|
| `id`         | integer       | not null, primary key          |
| `user_id`    | integer       | not null, indexed, foreign key |
| `skill_id`   | integer       | not null, indexed, foreign key |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |


## Bonus

## `endorsements`
| **Column**      | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_skill_id` | integer       | not null, indexed, foreign key |
| `endorser_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## `companies`
| **Column**   | **Data Type** | **Details**           |
|--------------|---------------|-----------------------|
| `id`         | integer       | not null, primary key |
| `name`       | string        | not null              |
| `created_at` | datetime      | not null              |
| `updated_at` | datetime      | not null              |

## `messages`
| **Column**          | **Data Type** | **Details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `author_id`         | integer       | not null, indexed, foreign key |
| `recipient_id`      | integer       | not null, indexed, foreign key |
| `parent_message_id` | integer       | optional, indexed, foreign key |
| `body`              | text          | not null                       |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |
