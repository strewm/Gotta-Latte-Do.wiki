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
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

• `userId` references `users` table

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |