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

  - redirect to the root '/' route as an unauthorized user

## Logout Acceptance Criteria

1. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unauthorized user

2. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route


# Matches

As a logged-in user, want to land of a random potential match to begin swiping

## Questions
 * What routes will be used for potential matches?
    * The `/matches/:id` route will be used for posting
 * Will the user be able skip or match?
    * yes
 * What content will the match display?
    * "Swipe-able" pictures
    * Distance
    * Age
    * Bio
 * What Happens if other user has matched the current user?
    * A message chat bubble is bought up (Maybe a modal?)
    * User will be able to exit and redirected to another /matches/:id route
 * What Happens if other user has *NOT* matched the current user?
    * redirected to another match 
 * Will users be able to see a list of matches to message?
    * Yes indeed!


## Acceptance Criteria
 1. Given that I'm a logged-out user and
    * When I'm on the `/` route
    * Then there will be a landing page that will direct logged-out users to a login or signup form
 2. Given that I'm a logged-out user and
    * When I'm on the `/matches/:id` route
    *  I will be redirected to the `/login` route
 3. Given that I'm a logged-in user and
    * When I'm on the `/matches/:id` route
    * Then I will see a match/skip other users
 4. When I try to submit the form without providing an image
    * Then I will see an error message at the top of the form that displays `Please provide an Image`
 5. When I try to submit the form without providing an acceptable image type
    * Then I will see an error message at the top of the form that displays `Please select an approved image type`
 5. When I try to submit the form without providing a Bio
    * Then I will see an error message at the top of the form that displays `Please provide text `
 6. When I fill out the form and it is successfully submitted
    * Then I will be redirected to the `/matches/:id` route

# Filtering preferences

As a logged-in user, I want to be search by preferences and distances
## Questions
 * Where will I able able to filter from?
    * Users will be able to filter from /matches/:id route
    * Users will be able to filter from /users/:id
* Will Users be able to see anyone other than preferences
 * no


# Messages
As a logged-in user, I want to be able to message matched Users

## Questions
 * What routes will be used for messaging?
    * The `/messages` route will be used for messaging users
 * Will users be able to message users multiple times?
    * As many as they'd like!
 * Will users be able to delete a message?
    * No! Once it is sent it is sent! 




# Photos

As a logged-in user, I want to be able to add up to 6 photos to my profile, in and order I'd like
## Questions
 * What routes will be used for a user's photos?
    * The `/users/:id/` route will be used
 * What order will the users' photos be displayed?
    * any order order the user wants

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
 