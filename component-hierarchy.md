# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`

## NavBar
* `NavBar`
    * Components:
        * `SessionButtonsContainer` + `SessionButtons` + `CreateButton`
            * State: `session`

**Note:** All other components are rendered inside of `MainPage`

## Events
* `DashboardContainer` + `DashboardEventsIndex` (no filter on events index)
    * Route: `/#/`
    * State: `events`, `users[:user_id]`
    * Components: 
        * `EventIndexItem`
            * State: `event[:event_id]`, `users[:user_id]`, `ui`
* `EventBrowseContainer` + `BrowseEventsIndex` (filter events by category, etc.)
    * Route: `/events/browse`
    * State: `events`, `users[:user_id]`
    * Components: 
        * `EventIndexItem`
            * State: `event[:event_id]`, `users[:user_id]`, `ui`
* `ProfileIndexContainer` + `ProfileEventsIndex` (only events bookmarked, registered or organized by current user)
    * Route: `/#/users/:userId`
    * State: `events`, `users[:user_id]`
    * Components: 
        * `EventIndexItem`
            * State: `event[:event_id]`, `users[:user_id]`, `ui`
* `EventShowContainer` + `EventShow`
    * Route: `/#/events/:eventId`
    * State: `events[:event_id]`, `users[:user_id]`, `ui`
* `EventFormContainer` + `EventForm`
    * Route: `/#/events/new` and `/#/events/:event_id/edit`
    * State: `errors.eventForm`, `events[:event_id]`

## Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` and `/#/signup`
    * State: `session`, `errors.session`,