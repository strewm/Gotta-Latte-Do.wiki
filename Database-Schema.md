![](https://cdn.discordapp.com/attachments/834283703039033359/938232852221411348/splittabilldbschema.JPG)

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Tasks
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| description   | text          | not null  |
| isCompleted   | boolean       | default false  |
| dueDate       | datetime      | default never |
| givenTo       | integer       | not null, foreign key  | 
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `users` table
* `givenTo` references `users` table

# Lists
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| title         | string(50)    | not null  |
| isFavorite    | boolean       | default false  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `users` table

# Comments
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| taskId        | integer       | not null, foreign key  | 
| message       | text          | not null  | 
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `users` table
* `taskId` references `tasks` table

# TasksLists (join)
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| taskId        | integer       | not null, foreign key  | 
| listId        | integer       | not null, foreign key  | 
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `taskId` references `tasks` table
* `listId` references `lists` table

# Contacts (join)
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| contactId     | integer       | not null, foreign key  | 
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `users` table
* `contactId` references `users` table


