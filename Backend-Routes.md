# Backend Routes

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
* `GET /api/sets` - gets all sets to display in a list (filtered by data/params)
* `GET /api/sets/:id` - gets set info to display on user pages and in `SetItem` components
* `POST /api/sets` - create set
* `PATCH /api/sets/:id` - edit set
* `DELETE /api/sets/:id` - delete set

### `set_studies`
* `GET /api/sets/:set_id/set_studies/` - get all sets that a user has studied and display it in a list
* `GET /api/sets/:set_id/set_studies/:id` - gets study progress to show user
* `POST /api/sets/:set_id/set_studies` - study (follow) a set
* `PATCH /api/sets/:set_id/set_studies/:id` - edit progress

### `ratings`
* `GET /api/sets/:set_id/ratings` - show aggregate rating to a user
* `POST /api/sets/:set_id/ratings` - create a rating for a set
* `PATCH /api/sets/:set_id/ratings/:id` - update a rating for a set

### `cards`
* `GET /api/cards` - get all cards to display in list (filtered by data/params)
* `GET /api/cards/:id` - get card to display when studying
* `POST /api/cards` - create card
* `PATCH /api/cards/:id` - edit card
* `DELETE /api/cards/:id` - delete card

### `card_studies`
* `GET /api/cards/:card_id/card_studies/:id` - get correctness count for a card to show to user
* `POST /api/cards/:card_id/card_studies` - create a card study to keep track of card mastery
* `PATCH /api/cards/:card_id/card_studies/:id` - edit correctness count for a card

### `card_stars`
* `GET /api/cards/:card_id/card_stars` - get all the cards that a user starred
* `POST /api/cards/:card_id/card_stars` - star a card
* `PATCH /api/cards/:card_id/card_stars/:id` - edit card's starred status

### `folders`
* `GET /api/folders` - get all folders to display in list (filtered by data/params)
* `GET /api/folders/:id` - get folder to display in folder header
* `POST /api/folders` - create folder
* `PATCH /api/folders/:id` - edit folder title and description
* `DELETE /api/folders/:id` - delete folder

### `folder_sets`
* `GET /api/folders/:folder_id/folder_sets` - get all sets in a folder to show in list
* `POST /api/folders/:folder_id/folder_sets` - create a card study to keep track of card mastery
* `PATCH /api/folders/:folder_id/folder_sets/:id` - edit correctness count for a card
* `DELETE /api/folder_sets/:id` - remove a set from a folder

### `classes`
* `GET /api/classes` - get all classes to display in list (filtered by data/params)
* `GET /api/classes/:id` - get class to display in class header
* `POST /api/classes` - create class
* `PATCH /api/classes/:id` - edit class settings
* `DELETE /api/classes/:id` - delete class

### `class_memberships`
* `GET /api/classes/:class_id/class_memberships` - display all classes for a user in a list
* `POST /api/classes/:class_id/class_memberships` - add a user to a class
* `DELETE /api/class_memberships/:id` - remove a user from a class

### `schools`
* `GET /api/schools` - get all schools to display in search list
* `GET /api/schools/:id` - get school to display in class item
* `POST /api/schools` - create school
