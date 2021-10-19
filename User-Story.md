## Replace default README File
- As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
    - Readme located at the root of your project has been updated with info from the wiki.  

## Replace default favicon File
- As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
    - Favicon has been updated from the default icon provided by the project starter.

## Deploy for the first time
- As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
    - The cloned starter app has been deployed to Heroku.

## Create about links on the Home Page
- As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
    - Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 

## Error Handling
- As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
    - (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
    - (Log In) A message is displayed to the end user indicating which fields are invalid. 
    - (Sign Up) If the username/email already exists, the signup form fails
    - (Sign Up) A message is displayed to the end user indicating which fields are invalid. 

## Splash page
- As an unregistered and/or unauthorized user, I want to be able to interact with multiple things:
    - I would like to be able to click a button that allows me to log in:
        - When I click this, a form should pop up so that I may enter my credentials
            - So that I can access the main site
    - I would like to be able to click a button that allows me to sign up:
        - When I click this, a form should pop up so that I may create an account
            - So that I can access the main site
    - I would like to be able to view the main functionality and get a feel for how the site works

## Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the sign-up page:
        - I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
            - So that I can log in properly in the future
        - I would like the website to log me in upon successful completion of the sign-up form.
            - So that I can access the site's main functionality
        - When I enter invalid information into the sign-up form
            - I would like the website to inform me of the necessary changes to make the specific inputs valid
            - I would like the form to repopulate itself with the past valid inputs
                - So that I can try again without needing to refill the inputs that I already had valid information in

## Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the log-in page:
        - I would like to be able to enter my email on a clearly laid out form.
            - I would like to be able to enter my password if my email is found in the database.
        - I would like the website to log me in upon successful completion of the log-in form.
            - So that I can seamlessly access the site's functionality
        - When I enter invalid information into the log-in form:
            - I would like the website to inform me of the validation I failed to pass,
              and repopulate the form with my valid entries (except my password).
                - So that I can try again without needing to refill the forms I entered valid information into.

## Log out
- As a logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
    - A link/button appears in the navigation for Log Out (only when logged in)
        - When clicking this button/link the session ends and the user is logged out. 
    - When refreshing the page or traveling to other pages the user does not appear to be logged in 
    - The logged out user can log in with a separate account without issue. 

## Demo User
- As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
    - A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
    - When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
    - The user is redirected as if they successfully completed the Log In form.

## Auth Styling
- As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
    - Sign up and Login forms have been styled appropriately. 

## Dashboard
- As a logged in user:
    - I want to see recently uploaded photos displayed on the main page, as well as the albums.
    - I want to be able to click on an upload form that allows me to post a photo/album.
    - I want to have a favorites section that shows all of my favorited photos or albums.
        - When I access the Favorites List:
            - I should be able to add multiple albums
            - I should be able to navigate to each album and see all of the photos in that album.
                - I should be able to access each album and see the photos in that album specifically on a separate page
                - I should have the option to interact with each photo, such as deleting it from my album
- As a newly registered logged in user I want my dashboard to be filled with recent photos that I can add to my favorites

## Photo Page
- As a logged in user:
    - I should be able to click on an individual photo in an album or the dashboard and view it on a separate page with its relevant information
        - If the photo belongs to me:
            - I should be able to edit/delete the photo
        - I should be able to add the photo to my favorites or to an album
        - I should be able to view comments under the photo I clicked on.
            - I should be able to create/edit/delete my own comment on each individual photo.

## Album Page
- As a logged in user:
    - I should be able to click on an individual album in the list of albums or the dashboard and view it on a separate page with its relevant information
        - If the album belongs to me:
            - I should be able to edit/delete the album
        - I should be able to add the album to my favorites
        - I should be able to view comments under the album I clicked on.
            - I should be able to create/edit/delete my own comment on each individual album.

## Search Bonus
- I should be able to search for any tag or album currently available on our site.
- The search should dynamically update the results based on what I have entered into the search field.