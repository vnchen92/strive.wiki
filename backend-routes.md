## HTML
    * `GET /` - `StaticPagesController#root`


## API Endpoints


### `users`
    * `GET /api/users` returns the user information of displayed posts
    * `POST /api/users` is for sign up


### `session`
    * `POST /api/session` is for log in
    * `DELETE /api/session` is for log out


### `posts`
    * `GET /api/posts` returns all posts filtered by follows
    * `GET /api/posts/:id` returns a post
    * `POST /api/posts` creates a post
    * `PATCH /api/posts/:id` edits a post
    * `DELETE /api/posts/:id` removes a post


### `comments`
    * `POST /api/comments` creates a comment
    * `PATCH /api/comments/:id` edits a comment
    * `DELETE /api/comments/:id` removes a comment


### `kudos`
    * `POST /api/kudos` gives kudos to a post
    * `DELETE /api/kudos/:id` removes kudos from a post


### `follows`
    * `GET /api/follows` returns all users who follow the current user
    * `POST /api/follows` follows a user
    * `DELETE /api/follows/:id` removes a follow