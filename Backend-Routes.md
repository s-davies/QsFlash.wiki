# Backend Routes (Not Finished)

## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - gets user info to display on user page and in `SetItem` components
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user
* `DELETE /api/users/:id` - delete user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `sets`
* `GET /api/sets/:id` - gets set info to display on user pages and in `SetItem` components
* `POST /api/sets` - create set
* `PATCH /api/sets/:id` - edit set
* `DELETE /api/sets/:id` - delete set

### `set_studies`
* `GET /api/set_studies/:id` - gets study progress to show user
* `POST /api/set_studies` - study (follow) a set
* `PATCH /api/set_studies/:id` - edit progress

### `ratings`

### `cards`
### `card_studies`
### `folders`
### `folder_sets`
### `classes`
### `class_memberships`
### `schools`