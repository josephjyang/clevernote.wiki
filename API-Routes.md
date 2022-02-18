`/api/session`
* GET - restores logged-in user
* POST - logs in user
* DELETE - logs out user

`/api/users`
* POST - signs up a new user

`/api/users/:id`
* PUT - updates a user's information

`/api/users/:id/notes`
* GET - retrieves notes that a user has created
* POST - creates a new note for a user

`/api/users/:id/notebooks`
* GET  - retrieves notebooks that a user has created
* POST - creates a new notebook for a user

`/api/users/:id/notebooks/:notebookId`
* PUT - updates a notebook that a user has created
* DELETE - deletes a notebook that a user has created

`/api/users/:id/notebooks/:notebookId/notes`
* GET - retrieves notes that are in a notebook that a user has created

`/api/users/:id/tags`
* GET - retrieves tags that a user has created
* POST - creates a new tag for a user

`/api/users/:id/tags/:tagId`
* PUT - updates a tag that a user has created
* DELETE - deletes a tag that a user has created

`/api/notes/:id`
* PUT - updates a note
* DELETE - deletes a note