# Backend Routes

## HTML
-   `GET /`  `StaticPagesController#root`

## API Endpoints

### `users`
-   `GET /api/users`  - returns the user information of displayed chirps and for the User Search feature
-   `POST /api/users`  - sign up

### `session`
-   `POST /api/session`  - log in
-   `DELETE /api/session`  - log out

### `posts`
-   `GET /api/posts`  - returns relevant posts (filtered by  `data`/`params`)
-   `GET /api/posts/:id`  - returns post
-   `POST /api/posts`  - creates a post
-   `PATCH /api/posts/:id`  - edit a post
-   `DELETE /api/posts/:id`  - remove a post

### `likes`
-   `POST /api/posts/:post_id/likes`  - like a post
-   `DELETE /api/posts/:post_id/likes`  - unlike a post

### `reblogs`
-   `GET /api/reblogs`  - returns relevant reblogs (filtered by  `data`/`params`)
-   `GET /api/reblogs/:id`  - returns post
-   `POST /api/reblogs`  - creates a post
-   `PATCH /api/reblogs/:id`  - edit a post
-   `DELETE /api/reblogs/:id`  - remove a post

### `follows`
-   `GET /api/follows`  - returns relevant follows (filtered by  `data`/`params`)
-   `POST /api/follows`  - creates a follow
-   `PATCH /api/follows/:id`  - edit a follow
-   `DELETE /api/follows/:id`  - removes a follow

### `notes`
-   `GET /api/posts/:postId/notes`  - returns relevant post with notes
-   `POST /api/posts/:postId/notes`  - creates a note

### `messages`
-   `GET /api/messages`  - returns relevant messages (filtered by  `data`/`params`)
-   `GET /api/messages/:id`  - returns message
-   `POST /api/messages`  - creates a message
-   `PATCH /api/messages/:id`  - edit a message
-   `DELETE /api/messages/:id`  - remove a message

### `tags`
-   `GET /api/posts/:postId/tags`  - returns relevant tags (filtered by  `data`/`params`)
-   `POST /api/posts/:postId/tags`  - creates tags
-   `PATCH /api/posts/:postId/tags/edit`  - edit tags
