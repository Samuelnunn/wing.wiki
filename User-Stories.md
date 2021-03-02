# Login

---

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Login Questions

- Will the user enter a username or an email address to login?

  - User will login via email and password.

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- Will we allow OAuth authentication via a third party?

  - No

- What happens if the user doesn't exist yet?

  - Display the message "User authentication failed. Please try again."

- What happens if the user enters the wrong password?

  - Display the message "User authentication failed. Please try again."

- Should this story include allowing a user to reset their password?

  - Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Login Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button

   - **Then** I will be redirected to the homepage at the "/" route.

5. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

6. **Given** that I am an unauthorized user
   - **When** I am at the "/login" route
   - **Then** I can click a button to register an account at the "/register" route

# Signup


As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Wing.

## Signup Questions

- Will the user enter a username and an email address to signup?

  - The user will need a username (alias) and an email address to signup

- Will we confirm their password during signup?

  - Yes. We will require the user to enter their password twice.

- What routes should we use for signup?

  - We will use "/register" route

- Where should the user be redirected after signup?

  - The user should be redirected to "/" route

- Will we allow OAuth authentication via a third party?

  - Not yet -- maybe in a future story

- What happens if the user with the username or email already exists?

  - If the username exists, the user will be prompted with a message that says "That username already exists, please choose another"
  - If the email exists, the user will be prompted with a message that says "That email already exists, please choose another"
  - The correct form fields will not reset except for the ones that drew an error

- What happens if the user enters the wrong password confirmation?
  - The user will be prompted with a message that says "Password not recognized."

## Signup Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the /signup route
   - **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message User with that email or username already exists.

3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message Password must be at least 6 characters long.

4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button

   - **Then** I will be redirected to the homepage at the / route.

5. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the / route
   - **Then** I will still be logged in

# Demo User

---

As a first-time user who just wants to demo Wing, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Wing without having to go through the trouble of creating a new account.

## Demo User Questions

- Will the user enter a username or an email address to login?

  - User will login via email 'demo@demo.com' and password 'password'

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- Will we allow OAuth authentication via a third party?

  - Not yet -- we haven't learned it

- What happens if the user doesn't exist yet?

  - Display the message User authentication failed. Please try again.

- What happens if the user enters the wrong password?

  - Display the message User authentication failed. Please try again.

- Should this story include allowing a user to reset their password?

  - Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Demo User Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

# Logout

---

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- how will the user logout?

  - by clicking a logout button

- where will the user redirect after logging out?

  - redirect to the root '/' route as an unathorized user

## Logout Acceptance Criteria

1. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unathorized user

2. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route


# Posts

As a logged-in user, I want to be able to post images(/videos) with captions to the website via a form.

## Questions
 * What routes will be used for posting?
    * The `/posts/new` route will be used for posting
    * (Maybe a modal on `/posts`, if we have time)
 * Will the user be able to tag other users in a new post?
    * (Maybe)
 * What content will the post display?
    * The post will display a snippet of comments
    * (Tags)
    * Number of likes
    * Profile picture and username
 * What is required for a user to post?
    * Users must be logged in to post
    * Users must have a caption for each new post
    * Users must upload a valid picture(/video) file for each new post
 * Will users be able to upload multiple pictures(/videos) for new posts?
    * Users will be able to upload multiple pictures(/videos), up to 4, at once for a new post
    * Users will have one caption for a set of pictures(/videos) in a new post

## Acceptance Criteria
 1. Given that I'm a logged-out user and
    * When I'm on the `/` route
    * Then there will be a landing page that will direct logged-out users to a login or signup form
 2. Given that I'm a logged-out user and
    * When I'm on the `/posts/new` route
    * Then I will receive an error that notifies me that I need to be logged in to post
    * And I will be redirected to the `/login` route
 3. Given that I'm a logged-in user and
    * When I'm on the `/posts/new` route
    * Then I will see a form that allows me to create a new post
 4. When I try to submit the form without providing an image
    * Then I will see an error message at the top of the form that displays `Please provide an image your post`
 5. When I try to submit the form without providing an acceptable image type
    * Then I will see an error message at the top of the form that displays `Please select an approved image type`
 6. When I try to submit the form with more than 4 appended images
    * Then I will see an error message at the top of the form that displays `Maximum of 4 images allowed`
 7. When I fill out the form and it is successfully submitted
    * Then I will be redirected to the `/users/:id/posts` route

# Commenting on posts

As a logged-in user, I want to be able to comment on my own and other users' posts.

## Questions
 * What routes will be used for commenting?
    * The `/comments` route will be used for commenting
 * Will users be prevented from commenting on certain posts?
    * Users will be able to comment on any post
 * Will users be able to comment an unlimited number of times?
    * Users will not be limited to a certain number of comments
 * Will users be able to post comments that are not text-only?
    * Users will only be able to comment with text, (tags), (emojis)
 * Will users be able to comment on their own posts?
    * Users will be able to comment on their own posts
 * Will users be able to update their comments?
    * Users will be able to delete their comments, (but not edit)

## Acceptance Criteria
 1. Given that I'm a logged-out user and
    * When I'm on the `/posts/:id` route
    * Then I will receive an error that notifies me that I need to be logged in to view the post
    * And I will be redirected to the `/login` route
 2. Given that I'm a logged-in user and
    * When I'm on the `/posts/:id` route
    * Then I will see an input field below the post where I can fill out the content for a new comment
    * And I will see a `Post` button that, when clicked, will append my new comment to the list of existing comments on the post
 3. When the input field is empty
    * Then the `Post` button will be disabled
 4. Given that I'm a logged-in user and
    * I have an existing comment on the post
    * Then I will see a `Delete` button that, when clicked, will remove the comment from the post's comments section
 5. Given that I'm a logged-in user 
    * Then I will be able to see all of the comments associated with a specific post and the users who posted those comments
      * Include user's username and profile photo with comment

# Like photos and comments

As a logged-in user, I want to be able to like posts and comments.

## Questions
 * What routes will be used for liking posts and comments?
    * The `/likes` route will be used for liking posts and comments
       * Columns: id, c_or_p, c/p_id, liker_id
 * Will users be able to like multiple times on the same post or comment?
    * Users will be able to like each unique post or comment once
 * Will users be able to unlike a post or comment that has been liked before?
    * Users will be able to unlike any post or comment that they have already liked

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * I am on the `/posts/:id` route or the `/` route
    * I will see a heart icon under each post, and next to each comment, that, when clicked, will turn red and trigger a POST request to the `Likes` table
 2. When I have already liked a post or comment
    * Then the red heart icon, when clicked, will turn the heart gray and trigger a DELETE request to the `Likes` table
 3. Given that I'm a logged-in user
    * I will be able to see the total number of `Likes` underneath each post and next to each comment


# Follows/feed

As a logged-in user, I want to be able to follow other users and see their posts on my feed on the homepage.

## Questions
 * What routes will be used for a user's feed?
    * The `/` route will be used for each users' feeds
 * What routes will be used for new follows?
    * The `/follows` route will be used to handle new follows
 * What order will the users' posts be displayed?
    * The users' posts will be ordered by most recent
 * Will users be able to change the order by which they view posts?
    * (Users will be able to sort posts by number of likes)
 * Will users be able to follow other users?
    * Users will be able to follow other users if that user is not currently being followed
 * Will users be able to view their followers?
    * Users will be able to view all other users that are currently followers
       * The `/user/:id/followers` route will be used to view all of a particular user's followers
 * Will users be required to accept follow request?
    * Users will not be required to accept new follow requests
 * Will users be able to unfollow other users?
    * Users will be able to unfollow other users if that user is currently being followed

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * When I'm on the `/` route
    * Then there will be a personalized feed including posts from followed users
 2. When I'm on another user's profile page
    * Then I will see a `Follow` button near the top of the page that, when clicked, will send a POST request to the `Follows` table
    * And the `Follow` button will turn gray and be renamed to `Unfollow`, indicating that I have followed the user
 3. When I have already followed another user
    * Then the gray `Unfollow` button will, when clicked, turn blue and be renamed to `Follow`
    * And send a DELETE request to the `Follows` table 
 4. When I'm on a user's profile page
    * Then I will see a blue `Followers` button that, when clicked, will redirect me to the `/users/:id/followers` route
    * And show a list of all followers
 5. When I'm on a user's profile page
    * Then I will see a blue `Following` button that, when clicked, will redirect me to the `/users/:id/following` route
    * And show a list of all users followed
 

# Search for users (and tags)

As a logged-in user, I want to be able to search for other users (and posts related to a tag)

## Questions
 * What routes will be used for searching?
    * The `/search?=` route will be used to search for other users (and tags)
 * What will users see after a search query?
    * Users will see only a username, profile picture
 * What will happen if you search for a user that does not exist?
    * Users will see a message that states, `User not found`
 * How will users be able to search for other users?
    * Users will search for other users by username

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * When I'm on the `/` route
    * Then I will see a search bar at the top of the page that I can fill out with a search term
    * And when I press `Enter`, I will be redirected to the `/search?=` route
 2. When I'm on the `/search?=` route
    * Then I will see a list of all users with usernames that match the search query