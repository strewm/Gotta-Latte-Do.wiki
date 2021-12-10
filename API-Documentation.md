# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may add, edit, and delete one of their own tasks without causing a refresh/redirect.
  * `POST /api/tasks`
  * `PUT /api/tasks/:id`
  * `DELETE /api/tasks/:id`

## Lists
* A logged in user may add, edit, and delete one of their own lists without causing a refresh/redirect.
  * `POST /api/lists`
  * `PUT /api/lists/:id`
  * `DELETE /api/lists/:id`

## Comments
* A logged in user may add, edit, and delete a comment on tasks that belong to them or were created by them without causing a refresh/redirect.
  * `POST /api/tasks/:id`
  * `PUT /api/comments/:id`
  * `DELETE /api/comments/:id`

## Contacts
* A logged in user may add and/or remove one of their contacts without causing a refresh/redirect.
  * `POST /api/contacts`
  * `DELETE /api/contacts/:id`
