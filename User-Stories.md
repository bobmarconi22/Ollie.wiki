# Users

***

## Sign Up
* As a unregistered, unauthorized user, I want to be able to create an account via a signup modal.
  * When on ANY page that does not require AUTH a user profile drop down will give the options of Log In/Sign Up when opening the 'Sign Up' modal:
    * I can enter my username and password, along with other details such as my name, email, and phone.
    * I am immediatley logged into my new account after sign-up, and I can access my now created account with my credentials 
  * When invalid data is entered into the modal
    * The site should inform tme what entries are incorrect and how to correct them.

## Log In
* As a registered, unauthorized user, I want to be able to log into my existing account via the log-in modal
  * When on ANY page that does not require AUTH a user profile drop down will give the options of Log In/Sign Up when opening the 'Log In' modal:
    * 2 Entries apprear for me to enter my username/email and my password
    * When my data is entered, I should be redirected to the landing page and authorized under my account
  * When incorrect data is passed in:
    * The site should inform that the credentials (but not specify which credentials for security purposes)

## Demo User
* As an unregistered, unauthorized tester, I want to be able to log into an example account via the log-in modal
  * When on ANY page that does not require AUTH a user profile drop down will give the options of Log In/Sign Up when opening the 'Log In' modal:
    * A button labeled 'Demo User' appears, upon clicking this button I should be logged into a demo account for me to continue testing the site

## Log Out
* As a logged in user, I want to be able to end my session via an easily accessible logout button.
  *  When on ANY page in the user menu dropdown, located in the nav bar, a button labeled 'logout' appears, upon clicking this button:
    * My session will end and I will be redirected to the landing page as an unauthorized user

# Pets

***

## Create Pets
* As a logged in user, I want to be able to add a pet to my account.
  * When on the `/profile` page:
    * A button appears to add a new pet, whuch opens a 'New Pet Modal'
      * I can enter my pets information to add them to my account

## Render Pets
* As a logged in pet owner, I want to view my pets.
  * When on the `/profile` page a list of my existing pets exists.
* As a logged in sitter, I want to view all of my past/current/booked pets that I have or will work with.
  * When on the `/profile` page a list of those pets exists. 

## Update Pets
* As a logged in pet owner, I want to change my pets information and details.
  * The list of my pets on the `/profile` page, under each pet there is an 'Update' button, when clicking this button:
    * A modal identical to the create pet modal opens, but it is pre-populated with the existing information for the specified pet.
    * Any changes made to the information is saved to the pet when the update button is clicked.

## Delete Pets
* As a logged in pet owner, I want to be able to remove a pet from my account.
  * The list of my pets on the `/profile` page, under each pet there is a 'Delete' button, when clicking this button:
    * A confirm delete modal opens, when confirming, the pet profile is removed from my account, and a keep button allows me to cancel the deletion.

# Reviews

***

## Create Review
* As a Pet Owner, I want to be able to write reviews for Sitters that I have used.
  * On either `/pets/:id` or `sitters/:id` for sitters that have been used by me in the past, a button to leave a review appears, when clicking this button:
    * A review modal appears to let me specify a 1-5 rating and leave a comment about my experience.
    * When filling out the form, a new review is created with the entered data and displayed on `/pets/:id` and `sitters/:id`

## Render Review
* As a Sitter, I want to be able to display my reviews for pet owners to see how previous sessions turned out, and attract more business.
  * On `/` the average rating of all of my reviews, as well as number of reviews is deisplayed for pet owners to compare me to other Sitters.
  * On my Sitter Details page `/sitters/:id` my avg reviews are displayed above all of my reviews that are sorted by date posted.
* As a Pet Owner, I want to be able to view these Reviews.

## Update Reviews
* As a Pet Owner, I want to be able to edit my existing reviews for Sitters that I have used.
  * On either `/pets/:id` or `sitters/:id` for sitters that I have placed a review for, a button to edit my review, when clicking this button:
    * A review modal appears to let me specify a 1-5 rating and leave a comment about my experience, pre populated with all of the existing review information.
    * Changes made to this information are saved to the existing review when hitting the update button.

## Delete Reviews
* As a Pet Owner, I want to be able to remove my existing reviews for Sitters that I have used.
  * On either `/pets/:id` or `sitters/:id` for sitters that I have placed a review for, a button to delete my review, when clicking this button:
    * A confirm delete modal appears eith 2 options, Delete and Keep. The Keep button cancels the deletion and closes the modal.
    * Pressing thye delete button removes the review from both `/pets/:id` and `sitters/:id`. It also removes the data from the db.


# Addresses

***

## Create Address
* As a Logged in user, I want to be able to create multiple Addresses, as a pet owner I want to assign a 'Home Address' to each pet on my account
  * When on the `/profile` page a button to add a new address, on click a modal opens:
    * When entering the address information, and pressing the create button, the address info is saved and added to my account.

## Render Address
* As a Logged in user, I want to be able to view my addresses.
    * When on the `/profile` page a list of saved addresses appears

## Update Address
  * The list of my addresses on the `/profile` page, under each address there is an 'Update' button, when clicking this button:
    * A modal identical to the create address modal opens, but it is pre-populated with the existing information for the specified address.
    * Any changes made to the information is saved to the address when the update button is clicked.

## Delete Address
* As a logged in user, I want to be able to remove an address from my account.
  * The list of my addresses on the `/profile` page, under each address there is a 'Delete' button, when clicking this button:
    * A confirm delete modal opens, when confirming, the address is removed from my account, and a keep button allows me to cancel the deletion.


# Bookings

***

## Create Booking
* As a Pet Owner, I want to be able to create a booking with a selected Sitter.
  * On the `sitters/:id` page, a button labeled 'Book Now!', when pushing this button:
    * A booking modal opens for me to select the pet, the term of dropoff/at home, overnight and select all different options that the sitter offers
    * When filling out the form, a new booking request is created with the entered data and sent to the sitter to accept or deny.
* As a Sitter I want to approve bookings before them being added to my account, in a seperate page accessibly throught the bookings section on my `/profile` page 

## Render Booking
* As a Sitter, I want to be able to view my upcoming bookings
  * On my `/profile` page, I have a list of pets and the date that I am  scheduled to sit them.
* As a Pet Owner, on my pet profile page `/pets/:id` their next sitting appointment is displayed.
  * A contact button displays the information for the sitter.

## Update Booking
* As a Pet Owner, I want to be able to edit my existing Bookings.
  * On my `/pets/:id` page an edit details button appears, when clicking this button:
    * A booking modal appears, prepopulated with all the booking info.
    * Changes made to this information are sent through as an edit request to the sitter when hitting the update button.

## Delete Booking
* As a Pet Owner, I want to be able to remove my existing Bookings.
  * On `/pets/:id` a delete booking button shows, on click:
    * A confirm delete modal appears eith 2 options, Delete and Keep. The Keep button cancels the deletion and closes the modal.
    * Pressing the delete button opens another modal with a text box, that is a message for the sitter about the cancelation, then pressing delete again removes the review from both `/pets/:id` and `sitters/:id`. It also removes the data from the db.

# Bonus

***

## Search
* As a user (registered or unregistered / authorized or unauthorized) I want to be able to search for Sitters.
  * 3 options in the search bar allow me to filter results by them:
    * Name
    * Distance
    * Avg Rating
  * When specifying any of these filters, the page populates with only sitters that fit my specifications.

## Google Maps API
* As a Sitter I want to be able to add my location so local pet owners can see my convienient location.
  * My Sitter City and state are public, but my street address only get revealed to users who book a drop off sitting appointment
* As a pet owner, I want to add my private address, and see sitters nearby and know if it is more convienent for at home or drop off depenging on sitter distance.
  * My Pet address stays fully private, until i make a request for at home sitting, at which point the requested sitter gains access to my full address and can approve or deny the booking 
