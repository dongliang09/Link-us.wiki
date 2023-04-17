# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to create new post.
  * When I'm on the `/feed` page:
    * I can write and submit a new post.
      * So that I can share my thought at the moment.

### Viewing Posts

* As a logged in user, I want to be able to view all my posts.
  * When I'm on the `/feed` page:
    * I can view all posted I post.
      * So that I can read and interact with my posts.

### Updating Post

* As a logged in user, I want to be able to edit my post by clicking edit icon.
  * When I'm on the `/feed` pages:
    * I can click "Edit" icon to make permanent changes to post I have created.
      * So that I can fix any errors I make in my post.

### Deleting Post

* As a logged in user, I want to be able to delete my post by clicking a Delete button.
  * When I'm on the `/feed` pages:
    * I can click "Delete" to permanently delete a post I have posted.
      * So that when I realize I don't want the post, I can easily remove it.

## Comments

### Create Comments

* As a logged in user, I want to be able to create new comment for post.
  * When I'm on the `/feed` page:
    * I can write and submit a new comment.
      * So that I can share my reaction to the post.

### Viewing Comments

* As a logged in user, I want to be able to view my comment under the post.
  * When I'm on the `/feed` page:
    * I can view comment I made.
      * So that I can read and interact with my comment.

### Updating Comments

* As a logged in user, I want to be able to edit my comment by clicking edit icon.
  * When I'm on the `/feed` pages:
    * I can click "Edit" icon to make permanent changes to comment I have created.
      * So that I can fix any errors I make in my comment.

### Deleting Comments

* As a logged in user, I want to be able to delete my comment by clicking a Delete button.
  * When I'm on the `/feed` pages:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I don't want the comment, I can easily remove it.

## Education

### Create Education

* As a logged in user, I want to be able to create new education.
  * When I'm on the `/user/:userId` page:
    * I can write and submit a new education.
      * So that I can share my education.

### Viewing Education

* As a logged in user, I want to be able to view my education.
  * When I'm on the `/user/:userId` page:
    * I can view education I made.
      * So that I can read and interact with my education.

### Updating Education

* As a logged in user, I want to be able to edit my education by clicking edit icon.
  * When I'm on the `/user/:userId` pages:
    * I can click "Edit" icon to make permanent changes to education I have created.
      * So that I can fix any errors I make in my education.

### Deleting Education

* As a logged in user, I want to be able to delete my education by clicking a Delete button.
  * When I'm on the `/user/:userId` pages:
    * I can click "Delete" to permanently delete a education I have posted.
      * So that when I realize I don't want the education, I can easily remove it.

