# Database Schema

# users
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| userName    | STRING    | NOT NULL              |
| email       | STRING    | NOT NULL              |
| hashed_password | STRING, BINARY  | NOT NULL    |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* users.id references comments.userId

# comments
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| userId      | INTEGER   | NOT NULL              |
| songId      | STRING    | NOT NULL              |
| body        | TEXT      | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* comments.userId references songs.id

# myStems
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| songId      | INTEGER   | NOT NULL              |
| title       | STRING    | NOT NULL              | 
| imageUrl    | STRING    | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* myStems.id references songs.myStemsId

# songs
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| userId      | INTEGER   | NOT NULL              |
| myStemsId   | INTEGER   | NOT NULL              |
| url         | STRING    | NOT NULL              |
| title       | STRING    | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* songs.userId references users.id
* songs.id references comments.userId
