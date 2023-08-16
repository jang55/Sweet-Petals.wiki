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

### GET A SERVER CHANNEL DETAILS BY ITS ID

Returns the details of a channel by its ID

* Method: “GET”
* URL: “api/channels/<int:id>”

### CREATE A SERVER CHANNEL

Creates and returns a new server channel

* Method: “POST”
* URL: “api/server/<int:id>/channels”

### EDIT A SERVER CHANNEL

Updates and returns an existing server channel

* Method: “PUT”
* URL: “api/channels/<int:id>”

### DELETE A SERVER CHANNEL

Deletes an existing server channel

* Method: “DELETE”
* URL: “api/channels/<int:id>”

## LIVE CHAT (Chat Rooms)


### GET A LIVE CHAT BY CHANNEL ID

Returns a live chat by channel Id

* Method: “GET”
* URL: “api/channels/<int:id>/messages”


### CREATE A LIVE CHAT

Creates and returns a live chat

* Method: “POST”
* URL: “api/channels/<int:id>/messages”

## DIRECT MESSAGES


### GET All DIRECT MESSAGES

Returns direct messages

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
