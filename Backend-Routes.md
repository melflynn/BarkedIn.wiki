## HTML
- `GET /StaticPagesController#root`

## API Endpoints
### `Users`
- `GET /api/users`  - list of people you may know, user search feature
- `GET /api/user`   - user profile page
- `POST /api/users` - sign up new user

### `Session`
- `GET /api/session` - login
- `DELETE /api/session` - logout

### `Connections`
- `GET /api/connections` - <mark>Do I need this? I think I can just obtain this using an includes when querying for a user via the has_many connections relationship</mark>
- `POST api/connections` - connect two users who were not previously connected
- `DELETE api/connections` - remove an existing connection


 