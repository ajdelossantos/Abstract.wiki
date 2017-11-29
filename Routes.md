## HTML
- ```GET /``` ```StaticPagesController#root```

## API Endpoints

### users
- ```GET /api/users/:id``` - user profile
- ```POST /api/users``` - sign up

### session
- ```POST /api/session``` - sign in
- ```DELETE /api/session``` - sign out

### stories
- ```GET /api/stories``` - gets stories to populate feed
- ```POST /api/stories``` - creates a new story
- ```GET /api/stories/:id``` - shows a single story
- ```PATCH /api/stories/:id``` - updates a story
- ```DELETE /api/stories/:id``` - deletes a story

### comments
- ```GET /api/stories/:id/comments``` - gets a story's comments
- ```POST /api/stories/:id/comments``` - creates new comment
- ```DELETE /api/comments/:id``` - deletes a comment
    * Note: no GET request due to route nested within stories

### follows
- ```POST /api/users/:id/follows``` - follows a user
- ```DELETE /api/follows``` - unfollows a user

### likes
- ```POST /api/stories/:id/likes``` - like a story
- ```DELETE /api/likes``` - unlike a story

## Frontend Routes
- ```/signin```
- ```/signup```
- ```/feed``` - stories feed, homepage
- ```/users/:userId``` - user profile, used to access new/edit story function
- ```/stories/new``` - create a new story
- ```/stories/:storyId``` - show a single story
- ```/stories/:storyId/edit``` - update a story

