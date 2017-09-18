# Routes

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - sign in
* `GET /api/session/:user_id` - returns current user information
* `DELETE /api/session` - sign out

### `events`
* `GET /api/events` - returns relevant events (filtered by `data`/`params`)
* `GET /api/events/:event_id` - returns a specific event
* `POST /api/events` - creates a new event
* `PATCH /api/events/:event_id` - edit an event
* `DELETE /api/events/:event_id` - remove an event

### `registrations`
* `POST /api/registrations` - create a new registration
* `DELETE /api/registrations` - remove a registration

### `bookmarks`
* `POST /api/bookmarks` - create a new bookmark
* `DELETE /api/bookmarks/:bookmard_id` - remove a bookmark

## Frontend Routes 
* `/` - dashboard/homepage, shows event index
* `/login`
* `/signup`
* `/users/:userId` - user profile, shows current user's bookmarks, registrations and organized events
* `/events/browse` - event index filtered by category, etc
* `/events/new` - create an event
* `/events/:event_id` - event show
* `/events/:event_id/edit` - update an event

 
