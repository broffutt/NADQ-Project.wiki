# Database Schema

## `users`

| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| username | string | not null, | 
| email  | string | not null |
| password  | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`

## `questions`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| topicId  | integer | not null, foreign key |
| userId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `topicId` references `topics` table
* `userId` references `users` table

## `answers`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| questionId  | integer | not null, foreign key |
| userId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `questionId` references `questions` table
* `userId` references `users` table

## `topics`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| name | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null |


## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| answerId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `answerId` references `answers` table
