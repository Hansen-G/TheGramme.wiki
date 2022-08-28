# API Documentation

## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```
## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User is not permitted to perform this action",
      "statusCode": 403
    }
    ```
## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: Post
  * URL: users/log-in
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential"(email/phone/username): "john.smith@gmail.com",
      "password": "secret password"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": John248,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Sorry, your password was incorrect. Please double-check your password.",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * front end: login button will be gray out
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Images
* Description: get all images feeds once a user is log in 
* Method: GET
* Route: /images

* Description: get all Images posted by the current user
* Method: GET
* Route: /images/username

* Description: create a new post
* Method: POST
* Route: /:images

* Description: edit a post
* Method: DELETE
* Route: /images/:id

* Description: delete a post
* Method: PUT
* Route: /images/:id

## Comments
* Description: get all comments related to an image specific by id.
* Method: GET
* Route: /images/:id/comments

* Description: create and return a comment related to an image specific by id.
* Method: POST
* Route: /:images/:id/comments

* Description: edit and return a comment related to an image specific by id.
* Method: PUT
* Route: /comments/:id

* Description: delete a comment related to an image specific by id.
* Method: DELETE
* Route: /comments/:id

## Likes
* Description: get the total likes associated with an image specific by id. 
* Method: GET
* Route: /images/:id/likes

* Description: create a new like related to an image specific by id.
* Method: POST
* Route: /:images/:id/likes

* Description: delete a like or unlike
* Method: DELETE
* Route: /likes/:id

## Following

* Description: get a list of followings by the current user
* Method: GET
* Route: /followings/username

* Description: add a new following 
* Method: POST
* Route: /followings/username

* Description: edit a post
* Method: DELETE
* Route: /followings/:id


