# HTML
* `GET /` - `StaticPagesController#root`

# API endpoints
## `users`
* `GET /api/user/:emailOrPhoneNumber` - get user based on email or phone number `users#show`
* `GET /api/user_id/:id` - get user based on id `users#show_by_id`
* `POST /api/users` - create user `users#create`

## `likes`
* `POST /api/like/:id` - get like based on like_params `likes#show`
* `POST /api/likes/:id` - get likes based on likable_id, and likable_type `likes#index`
* `POST /api/likes` - create like `likes#create`
* `PATCH /api/likes/:id` - update like to different emote `likes#update`
* `DELETE /api/likes/:id` - delete like `likes#destroy`

## `posts`
* `POST /api/posts/all` - get all post with certain parameters to limit fetching all post and instead batch size `posts#index`
* `POST /api/posts` - create post `posts#create`
* `GET /api/posts/:id` - get post based on post id `posts#show`
* `PATCH /api/posts/:id` - update post `posts#update`
* 'DELETE /api/posts/:id` - delete post `posts#destroy`

## `comments`
* `GET /api/comments/:id` - get all comments based on post id `comments#index`
* `POST /api/comments` - create a comment `comments#create`
* `GET /api/comments/:id` - get a comment based on id `comments#show`
* `PATCH /api/comments/:id` - update a comment `comments#update`
* `DELETE /api/comments/:id` - delete a comment `comments#destroy`

## `session`
* `GET /api/session` - get session `sessions#show`
* `DELETE /api/session` - delete session `sessions#destroy`
* `POST /api/session` - create session `sessions#create`

 