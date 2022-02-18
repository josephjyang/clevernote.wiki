### `GET "/"`
Home page
This page displays links to sign up for an account or login

### `GET "/signup"`
Sign-up Page
A new user can sign up for an account by providing their information and a password

### `GET "/dashboard"`
User Dashboard
After a user logs in, they are redirected to their dashboard where they can interact with notes and notebooks

### `GET "/notes/new"`
Notes
Logged-in users can view a list of their notes alongside a form to create a new note.

### `GET "/notes/:noteId"`
Note
Logged-in users can view a note that they've created and can edit it.

### `GET "/notebooks"`
Notebooks
Logged-in users can view the notebooks they've created.

### `GET "/notesbooks/:notebookId/notes/new"`
Notebook
Logged-in users can view the notes that are in a notebook, alongside a form to create a new note in that notebook.

### `GET "/notesbooks/:notebookId/notes/:noteId"`
Note in Notebook
Logged-in users can view a note that is in a particular notebook and can update the note.

### `GET "/tags"`
Tags
Logged-in users can view the tags they've created.

### `GET "/tags/:tagId/notes/new"`
Tag
Logged-in users can view the notes that have a particular tag, alongside a form to create a new note with that tag.

### `GET "/tags/:tagId/notes/:noteId"`
Note in Tag
Logged-in users can view a note that has a particular tag and can update the note.