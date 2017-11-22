## Functional Component Hierarchy
- ```Root```
    - ```App```
        - ```NavBar```
        - ```MainContent```
            * This will hold all other components

## NavBar
- Components
    - ```NavBarContainer``` + ```NavBar```
        - State: ```session```
    - ```UserImg```
        - State: ```session[currentUser]```
* _NB: Will reconsider 'new story' function from nav_

## Session
* ```SessionFormContainer``` + ```SessionForm```
    * Route: ```/#/signin``` and ```/#/signup```
    * State: ```errors.session```

## Story Feed
* ```StoryIndexContainer``` + ```StoryIndex```
    * Route: ```/#```
    * State: ```stories``` and ```users```
    * Components:
        * ```StoryIndexItem```

## Story Show
* ```StoryShowContainer``` + ```StoryShow```
    * Route: ```/#/stories/:storyId```
    * State: ```stories[:id]``` and ```users[:id]```
    * Components:
        * ```LikesContainer``` + ```LikesCounter```
        * ```FollowsContainer``` + ```FollowsCounter```
            * _TODO Figure out routes_
        - ```CommentsFormContainer``` + ```CommentsForm```
            - Route: ```/#/stories/:storyId/comments/new```
            - State: ```errors.comment_form```
        - ```CommentsContainer``` + ```Comments```
            - Route: ```/#/stories/:storyId/comments```
            - State: ```comments```

## Story New/Edit
- ```StoryFormContainer``` + ```StoryForm```
    - Route: ```/#/stories/new```, ```/#/stories/edit```
    - State: ```errors.post_form```
    + _NB: Access these through ```UserProfile```_

## User
- ```UserProfile```
    - Route: ```/#/users/:userId```
    - State: ```users[:id]``` and ```stories[:id]```
    - Components:
        + ```StoryIndexContainer``` + ```StoryIndex```
            * _NB: These stories belong to the user; will probably have to nest these under users and will fix later_

