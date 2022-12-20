## Posts

### Create Post

* When I am a logged in user, I want to be able to create a new post:
  * When I'm on the `/new/:postType` page:
    * I can choose to create a text, image, quote, or link post.
      * So I can share my thoughts, ideas, and opinions to the world.

* When I am a logged in user, I want to be able to reblog another post:
  * When I'm on the `/reblog/:blogName/:postId` page:
    * I can choose to reblog a post with additional text.
      * So I can share a post with others that I found interesting.

### View Posts

* When I'm a logged in user, I want to see posts from people I follow:
  * When I'm on the `/dashboard` page:
    * I want to be able to scroll down through posts made by my followers.
      * So I can view the thoughts, ideas, opinions of the world around me.

* When I'm not a logged in user, I want to see posts from everyone:
  * When I'm on the `/` landing page:
    * I want to be able to scroll down through posts made by everyone.
      * So I can view the thoughts, ideas, opinions of the world around me before making a decision to signup/login.

### Edit Post

* As a logged in user, I want to be able to edit any posts that I have made:
  * When I'm on the `/edit/:blogName/:postId` page:
    * I can edit the contents of a post.
      * So that I can fix any previous errors I made or add additional context/info to a post.

### Delete Post

* As a logged in user, I want to be able to delete a post:
  * When I'm on the `/edit/:blogName/:postId` page:
    * I can click a delete button to remove a post from my blog.
      * So I can freely choose what I want to share to others on the site. 

## Comments

### Create Comment

* When I am a logged in user, I want to be able to add a comment to another users posts:
  * When I'm on the `/dashboard` page:
    * I can create a text comment for any post I choose from.
      * So I can share my input or like/dislike for a post I'm interested in.

### View Comment

* Whether logged in or not, I want to see comments for any post on the dashboard:
  * When I'm on the `/dashboard` or `/` page:
    * I want to be able to click and view all comments made by users on a post.
      * So I can see what others have to say about the post.

### Edit Comment

* As a logged in user, I want to be able to edit a comment that I have made:
  * When I'm on the `/:blogName/:postId/comments` page:
    * I want to be able to click on the edit button to edit my comment.
      * So that I can fix any previous errors I made or add additional context/info to a post.

### Delete Comment

* As a logged in user, I want to be able to delete a post:
  * When I'm on the `/:blogName/:postId/comments` page:
    * I can easily click the delete button to remove a comment from a post.
      * So I can freely choose to remove my thoughts and input on another user's post. 