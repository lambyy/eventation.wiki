# Routes

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `events`
* `GET /api/events` - returns relevant events (filtered by `data`/`params`)
* `GET /api/events/:event_id` - returns a specific event
* `POST /api/events` - creates a new event and its tickets
* `PATCH /api/events/:event_id` - edit an event and its tickets
* `DELETE /api/events/:event_id` - remove an event

### `registrations`
* `POST /api/event/:event_id/registrations` - create a new registration
* `DELETE /api/registrations/:registration_id` - remove a registration

### `bookmarks`
* `POST /api/bookmarks` - create a new bookmark
* `DELETE /api/bookmarks/:bookmark_id` - remove a bookmark

## Frontend Routes 
* `/` - dashboard/homepage, shows event index
* `/login` - auth route
* `/signup` - auth route
* `/profile/:filter` - user profile, shows current user's bookmarks, registrations and organized events, protected route
* `/events/browse` - event index filtered by category, etc
* `/events/create` - create an event, protected route
* `/events/:eventId` - event show
* `/events/:eventId/edit` - update an event, protected route
* `/events/:eventId/` - registration modal - create a registration, protected

 
