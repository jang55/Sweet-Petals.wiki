[◄RETURN HOME](https://github.com/jang55/Sweet-Petals/wiki)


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
    * I can log out of my account and be redirected to landing page.
      * So that I can easily log out to keep my information secure.


***

# Sweet-Petals

## Orders

### Create a order

* As a logged in user, I want to be able to create an order buy filling out forms for either cupcakes, cookies, or cheesecakes. 
   * Pressing submit on the form will add the form information into a cart/
   * By clicking the submit buttons for the cart, it will create an order that was sent to the admin user.
      * Items can be removed from the cart by pressing the remove button


### View orders

* As a logged in admin user, I can view all orders created in a list of orders

* As a logged in user, I can view all the orders that I have created.


### Update a order 

* As a logged in user, I can select the order that I want to update and make changes to it by clicking the update button on the order.
   * I am only allowed to make changes as long as the order is still 2 days prior before the pickup date or earlier
   * A form should appear with the type of order you are wanting to update with it's field already prefilled and ready to edit.


### Delete a order

*As a logged in user, I can select the order that I want to delete by pressing the delete button
   * If the order is within a two days of the pickup day and time, then you are not allowed to delete the order and a error message will appear.
   * If an order is allowed to be deleted, a confirmation modal will appear.
      * By clicking confirm, my order will be successfully deleted.
      * By clicking cancel the modal will close and the order will be kept.
   

## Reviews

### Create a review

* As a logged in user, I can create review as long as I have placed an order and have passed my pickup day and time.
   * As I write a review I need to write a message and rate with a star rating from 1 - 5. 
   * Images are not required for me to write a review.


### View reviews

* Everyone is allowed to review all reviews.


### Update a review

* As a logged in user, I can select the review that I want to update and make changes to it by clicking on the update button next to the review.
   * A review form with prefilled information of my review will be set.
      * By clicking submit, I will be able to see the changes I made to my review.
      * By clicking cancel, I will still see my original review without any changes I may have made.


### Delete a review

* As a logged in user, I can begin to delete my review by pressing on the delete button near my own review. 
   * A delete confirmation modal will appear before I can continue to delete my review
      * By clicking confirm, my review will be successfully deleted.
      * By clicking cancel the modal will close and the review will be kept.


## Recipes 

### Create a recipe

* As a logged in admin user, I can go to my recipe page press a button to create a new recipe.
   * A form will appear asking for a title, ingredients, and description for the recipe that I am creating.
   * I will see the new recipe be added onto the list of my other recipes.


### View recipes

* As a logged in admin user, only I can see all the recipes that are listed.


### Update a recipe.

* As a logged in admin user, I can update and make changes to a recipe by clicking on the update button next to it.
   * A form with prefilled information of my recipe will appear.
      * By clicking submit, I will be able to see the changes I made to my recipe.
      * By clicking cancel, I will still see my original recipe without any changes I may have made.


### Delete a recipe

* As a logged in admin user, I can begin to delete a recipe by pressing on the delete button near my own review. 
   * A delete confirmation modal will appear before I can continue to delete my review
      * By clicking confirm, my review will be successfully deleted.
      * By clicking cancel the modal will close and the recipe will be kept.


## Messages (inbox or livechat)

### Create a message

* As a logged in admin user, I want to be able to create and send messages to any other users.
* As a logged in user, I can only create and send messages to the admin user.


### View messages

* As a logged in admin user, I want to be able to view all messages created between another user.
* As a logged in user, I can only view the message between myself and the admin.


