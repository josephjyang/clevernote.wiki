## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| email          | string        | not null, unique      |
| hashedPassword | string.binary | not null              |

## Notebooks

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |
| userId      | int       | not null, foreign key |

* `userId` references `users` table

## Notes

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |
| content     | text      |                       |
| userId      | int       | not null, foreign key |
| notebookId  | int       | foreign key           |

* `userId` references `users` table
* `notebookId` references `notebooks` table

## Tags

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |
| userId      | int       | not null, foreign key |

* `userId` references `users` table

## NoteTags 

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| noteId      | int       | not null, foreign key |
| tagId       | int       | not null, foreign key |

* `noteId` references `notes` table
* `tagId` references `tags` table