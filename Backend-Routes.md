## HTML
- `GET /StaticPagesController#root`

## API Endpoints
### `Users`
- `GET /api/users`  - list of people you may know, user search feature
- `GET /api/user/:id`   - user profile page
- `POST /api/users` - sign up new user
- `PATCH /api/users/:id` - Edit a user's info, such as location, job_title or bio

### `Session`
- `GET /api/session` - login
- `DELETE /api/session` - logout

### `Connections`
- `GET /api/connections` - _Do I need this? I think I can just obtain this using an includes when querying for a user via the has_many connections relationship_
- `POST api/connections` - connect two users who were not previously connected
- `DELETE api/connections/:id` - remove an existing connection (can only be performed by the current_user with the user_id or connection_id from the connection)

### `Posts`
- `GET /api/posts` - list of all posts - for news feed. _This can include reactions and comments, thus get requests for those data pieces should not be necessary_
- `POST /api/posts` - Add a post to the news feed/user activity (should be linked by author_id to the current_user)
- `PATCH /api/posts/:id` - Edit an existing post (should only be accessible if the author_id is the current_user's id)
- `DELETE /api/posts/:id` - Remove a post (and all its dependent comments) from the news feed/user activity (should only be accessible if the author_id is the current_user's id)

### `Comments`
- `GET /api/comment/:id` - _Do I need this? I will need a way to fetch all reactions and replies associated with a comment. This could potentially be obtained when fetching the posts, but that could get messy?_
- `POST /api/comments` - Add a comment to a post, or reply to a comment
- `PATCH /api/posts/:id` - Edit a comment (only accessible if the author_id matches the current_user's id)
- `DELETE /api/posts/:id` - Remove a comment (and all its dependent replies) from a post (only accessible if the author_id matches the current_user's id)

### `Reactions`
- `POST /api/comments` - Add a comment to a post, or reply to a comment
- `PATCH /api/posts/:id` - Edit a comment (only accessible if the author_id matches the current_user's id)
- `DELETE /api/posts/:id` - Remove a comment (and all its dependent replies) from a post (only accessible if the author_id matches the current_user's id)

### `skills`
- `POST /api/skills` - Add a user_skill that is not already defined

### `user_skills`
- `POST /api/user_skills` - Add a skill to a user's list of skills
- `DELETE /api/user_skills/:id` - Remove a skill from a user's list of skills


 