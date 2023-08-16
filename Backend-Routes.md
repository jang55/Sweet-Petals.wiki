[◄RETURN HOME](https://github.com/jang55/Sweet-Petals/wiki)

## AUTHENTICATION

### GET THE CURRENT USER
* Method: "GET"
* URL: "api/auth"

### LOGIN A USER
* Method: "POST"
* URL: "api/auth/login"

### SIGNUP A USER
* Method: "POST"
* URL: "api/auth/signup"

### LOG OUT A USER
* Method: ”DELETE”
* URL: “api/auth/logout”


## Orders


### GET ALL ORDERS

Returns all orders for logged in admin user to see

* Method: “GET”
* URL: “api/orders”

### GET ALL ORDERS OF A USER

Returns all orders by user ID

* Method: “GET”
* URL: “api/users/orders”

### GET DETAILS OF A ORDER SPECIFIED BY ITS ID

Returns the details of a order by its ID

* Method: “GET”
* URL: “api/orders/<int:id>”

### CREATE A ORDER

Creates and returns a new order

* Method: “POST”
* URL: “api/orders”

### EDIT A ORDER

Updates and returns an existing order

* Method: “PUT”
* URL: “api/orders/<int:id>”

### DELETE A ORDER

Deletes an existing order

* Method: “DELETE”
* URL: “api/orders/<int:id>”


## REVIEWS


### GET ALL reviews

Returns all reviews

* Method: “GET”
* URL: “api/reviews”

### GET A REVIEW DETAILS BY ITS ID

Returns the details of a review by its ID

* Method: “GET”
* URL: “api/reviews/<int:id>”

### CREATE A REVIEW

Creates and returns a new review

* Method: “POST”
* URL: “api/reviews”

### EDIT A REVIEW

Updates and returns an existing review

* Method: “PUT”
* URL: “api/reviews/<int:id>”

### DELETE A review

Deletes an existing review

* Method: “DELETE”
* URL: “api/reviews/<int:id>”

## RECIPES


### GET ALL RECIPES

Returns all recipes for the admin users

* Method: “GET”
* URL: “api/recipes”

### GET A RECIPE DETAILS BY ITS ID

Returns details of a recipe by its id

* Method: “GET”
* URL: “api/recipes/<int:id>”


### CREATE A RECIPE

Creates and returns a recipe

* Method: “POST”
* URL: “api/recipes”

### EDIT A RECIPE

Updates and returns an existing recipe

* Method: “PUT”
* URL: “api/recipe/<int:id>”

### DELETE A RECIPE

Deletes an existing recipe

* Method: “DELETE”
* URL: “api/recipes/<int:id>”


## MESSAGES


### GET All MESSAGES

Returns messages

* Method: “GET”
* URL: “api/channels/<channelID>/messages”

### GET A DIRECT MESSAGE BY ITS ID

Returns the details of a message by its ID

* Method: “GET”
* URL: “api/messages/<int: id>”

### CREATE A DIRECT MESSAGE

Creates and returns a direct message

* Method: “POST”
* URL: “api/channels/<int:id>/messages”


### DELETE A DIRECT MESSAGE

Deletes an existing direct message

* Method: “DELETE”
* URL: “api/messages/<int:id>”
