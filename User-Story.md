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
- As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
    - A link/button appears in the navigation for Log Out (only when logged in)
        - When clicking this button/link the session ends and the user is logged out. 
    - When refreshing the page or traveling to other pages the user does not appear to be logged in 
    - The logged out user can log in with a separate account without issue. 

## Demo User
- As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
    - A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
    - When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
    - The user is redirected as if they successfully completed the Log In form.

## Auth Styling Complete
- As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
    - Sign up and Login forms have been styled appropriately. 
