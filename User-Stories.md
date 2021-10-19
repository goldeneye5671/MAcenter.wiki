***Replace default README File***
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 


***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 


***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 


***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 


***Splash Page Functionality***
**User Story**
As a new user, I want to see a splash page that clearly and effectively explains what the website's purpose is so that I can use the website correctly.
**Acceptance Criteria**
- [ ] A nav bar that helps me navigate the website
- [ ] A log in and sign up buttons present on the nav bar when logged out, and a user profile button on the nav bar 
      when I am signed in
- [ ] A search bar to allow me to search for a Dojo/Studio by style, region, studio location, studio address, or studio 
     name
- [ ] A link to show all studios and styles on another page
- [ ] The page being scrollable with content about the website


***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 


***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign-up and Login forms have been styled appropriately. 

***User Feed Page Complete***
**User Story**
As a logged-in user, I expect to be brought to a feed filled with information from the studio that I am a part of and from any studios that I follow so I can inform myself about what is going on in the martial arts community.
- [ ] A side-panel with 2 react components that have user information
- [ ] A feed that has information from the user's studio and anywhere they're following
- [ ] A search bar that can search for studios by name, location, master/studio instructor, art type
- [ ] A link that leads me to a more advanced search page

***Search Page Complete***
**User Story**
As a user, I expect to see a three-column layout with the martial art types on the left column, and 2 empty columns on the right, so that I can find out more info on a martial art.
- [ ] Three panels
- [ ] Left panel containing martial art types
- [ ] When no art is selected, two empty panels in the middle and right
- [ ] When an art is selected, middle pannel with info on the art, and right panel with all studios that practice the art in my area
- [ ] Studio on the right should have Name, Address, and average raiting
- [ ] When an art is selected, right panel will have a search bar at the top that will search the studios grabbed for the art
- [ ] Studio on the right is clicked, I should be brought to that studio's page


***Studio Page Complete***
**User Story**
As any user I expect the studio page to contain all of the information about the studio on the left and a map of where the studio is and the address of the studio on the right so that I can learn more about the studio
- [ ] A top div that contains basic info about the studio (Name, master, art, etc)
- [ ] Two panels
- [ ] Left panel contains all of the information about the studio (Bio, reviews, events, photos in a carousel)
- [ ] Right panel contains 2 containers.
- [ ] Top container contains the map of where the studio is
- [ ] Bottom container contains the address of the studio

***Studio Page Signed In User Complete***
**User Story**
As any signed-in user, I expect to see everything mentioned in the prior story, and also a button in the nav that allows me to leave a review of the studio
- [ ] A button on the right in the nav bar with a label "Leave a review" that brings me to a leave review page


***Studio Page Signed In User Owner Complete***
**User Story**
As a signed in user and owner of the studio, I expect to see everything mentioned in the previous story along with an edit and delete button in the nav bar so that I can edit or delete my studio info if needed
- [ ] A button on the right in the nav bar with the label edit studio information that will bring me to an edit version of the page
- [ ] A button on the right in the nav bar with the label delete studio that will delete my studio

***Basic Search***
**User Story**
As any user, I expect that a search bar will be present anywhere on the nav bar that will allow me to search for a user, studio, or martial art so that I can find the information I am looking for
- [ ] A search input in the middle of the nav bar
- [ ] A search button next to the search input on the nav bar
- [ ] When clicking the search button, a search page with all of the results from my search


***User Page***
**User Story**
As any user I expect to see a picture of the user, the name of the user, the art that the user practices, the user’s rank and federation id, and the studio that the user belongs to in a component at the top of the page below the nav bar, and any other information about the user below that so that I can learn more about the user
- [ ] A container below the nav bar that contains a picture, name, art, studio, and rank of the user
- [ ] a container below the basic info container that has a bio
- [ ] A container below the bio with an image carousel

***User Page Signed In User owner***
**user story**
As a signed in user that owns the user profile, I expect to see everything from the previous story and also an edit and delete button in the nav so that I can edit or delete my user profile
- [ ] An edit button in the nav bar that shows an edit form of the user profile page
- [ ] A delete button in the nav bar next to the edit button that allows me to delete my account

***Signed In Review Form***
**User Story**
As a signed in user, I expect to see a review moadel that contained 2 inputs, a submit button, and an x button that will allow me to leave a review on a studio
- [ ] An X button in the upper left hand container of the moadel that allows me to close the moadel
- [ ] A title input that lets me put a title in for the review
- [ ] A textarea input that lets me put in the content of my review
- [ ] A star area that lets me put in my rating score
- [ ] A submit button that submits my review
- [ ] Any appropriate validators for creating a review

***Signed In Studio Form***
**User Story**
As a signed in user, I expect to see a guided form to create a studio under my name


