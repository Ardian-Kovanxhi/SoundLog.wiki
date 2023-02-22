## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, date of birth and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/register` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

### User Page

* As a logged in user I would like to be able to view my profile name, picture, header image, uploaded songs, and likes all on one page


## Songs

### Creating Songs

* As a logged in user, I want to be able to upload a new Song when I click the upload button in the navbar.
  * When I'm on the new song page/form:
    * I can upload an mp3 file
    * I can write the song name
    * I can write a description
    * I can upload an image for the song
    * I can edit (shorten) the song (bonus)


### Viewing Songs

* As a logged in user, I want to be able to see songs currently available on the website.
  * When I'm on the `/home`:
    * to play songs from the home page (bonus)
  * Or click into a song to see more details

### Updating Songs

* As a logged in user, I want to be able to edit my Songs by clicking an Edit button.
  * When I am on the `/songs/:songId/edit` page:
    * I can change the song name
    * I can change the length of the song (bonus)
    * I can change the song image (bonus)


### Deleting Songs

* As a logged in user, I want to be able to delete my Songs by clicking a Delete button on the `/user/songs` page.

## Comments

### Writing Comments

* As a logged in user I want to be able to Leave a comment on a song
  * I can write text
  * there is a timestamp of when the comment was posted
  * There is a timestamp of the song when I post the comment (bonus)
  * There is tag indicating if I was the creator of the song

### Reading Comments

* When I view a song I want to be able to see peoples thoughts on the song

### Editing Comments
(this isn't even a feature on the website but I couldn't think of another full CRUD feature that I was comfortable having as my main 2)

* As a logged in user I would like to be able to edit the text in my comments


### Deleting Comments

* As a logged in user I would like to delete my comments when viewing the song the comment was left under via a button on the comment (with confirmation)