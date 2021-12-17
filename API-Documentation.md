# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may get, add, edit, and delete one of their own tasks without causing a refresh/redirect.
  * `GET /tasks`
  * `POST /tasks`
  * `PUT /tasks/:id`
  * `DELETE /tasks/:id`

## Lists
* A logged in user may get, add, edit, and delete one of their own lists without causing a refresh/redirect.
  * `GET /lists`
  * `POST /lists`
  * `PUT /lists/:id`
  * `DELETE /lists/:id`

## Comments
* A logged in user may read, add, edit, and delete a comment on tasks that belong to them or were created by them without causing a refresh/redirect.
  * `GET /tasks/:id/comments`
  * `POST /comments/:id`
  * `PUT /comments/:id`
  * `DELETE /comments/:id`

## Contacts
* A logged in user may view, add, and remove one of their contacts without causing a refresh/redirect.
  * `GET /contacts`
  * `POST /contacts`
  * `DELETE /contacts/:id`
