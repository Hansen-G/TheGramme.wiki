# Users Stories

## Sign Up

### As a unregistered user
* I want to be able to sign up for the site

### When I’m on the ‘/Sign-Up’ page
* I want to enter my email, username, name, and password in a simple form
* I also want a successful response when I click submit, so I know my account was created
So that I can access the site and interact with other users

### When I enter invalid data
* I want the website to show me where the errors are so I can easily identify them and fix them
* I also want to know what the specific errors are so I do not have to look for them
* I also do not want my inputted data to persist on the form so I do not have to retype it
So that I can easily fix errors and continue with the sign up process

## Log in

### As a registered user
* I want to be able to easily login to the website through a form

### When I’m on the ‘/Log-in’ page
* I want to enter my email/username and password into a simple form 
* I want the website to show me a successful response when I log in
So that I can login and access the sites full functionality
When I enter the wrong credentials
* I want the site to tell me what the errors are (besides the password)
* I want the data I inputted to persist so I do not have to reenter it
So that I can easily fix any mistakes

## Demo user

### As an unregistered user
* I want to access all of the sites features without going through the process of creating a new account

### When I’m on the ‘/Log-In’ page
* I want to be able to click a easily visible ‘Demo User’ button
So that I can quickly login to a premade account to view the sites content

## Logout

### As a logged in user
* I want to be able to log out of my account

### When I’m on any page
* I want to be able to logout and leave the site safely 
So that nobody else can use my account

# Images

## Post 

### As a logged in user
* I want to be able to make a post

### When I’m on any page
* I can include an image and optional caption, as well as submit my post 
So I can share my experiences with other users

## View posts

### As a logged in or logged out user
* I want to be able to view a profile and its associated posts

### When I’m on the ‘/<<str:username>>’ page
* I can view a users profile and all of their posts 
So that I can read and interact with friends or pages I am interested in

### As a logged in user
* I want to be able to view a specific post

### When I’m on '/post/<<int:image_id>>' page
* I can view the post 
So that I can see a more detailed look at a post that intrigued me

## Update post

### As a logged in user
* I want to be able to edit my post

### When I’m on the '/post/<<int:image_id>>' page
* I can change my post image and caption
So that I can fix any mistakes or just edit a post if I change my mind about it

## Delete post

### As a logged in user
* I want to be able to delete my post

### When I’m on the ‘/post/<<int:image_id>>’ page
* I can delete a post I have made
So that I don’Ït have to keep a post on my profile that I do not want

# Comments

## Add a comment

### As a logged in user
* I want to be able to add a comment to a post
### When I’m on the ‘/post/<<int:image_id>>’ or '/' page
* I can fill in the add comment field and click the submit button
So that I can share my opinion about a post or respond to comments

## View comments

### As a logged in or logged out user
* I want to be able to view a specific posts comments

### When I’m on the ‘/post/<<int:image_id>>’ or '/' page
* I can view the post and its comments 
So that I can see what people are saying about the post

## Update my comments

### As a logged in user
* I want to be able to edit my comment

### When I’m on the ‘/post/<<int:image_id>>’ page
* I can click the edit button to change the contents of my comment
So I can fix any mistakes or change a comment I changed my mind about

## Delete comments

### As a logged in user
* I want to be able to delete my comment
### When I’m on the ‘/post/<<int:image_id>>’ page
* I can click the delete button on the comment
So I can delete a comment I don’t like anymore or changed my mind about

# Likes

## Like a post

### As a logged in user
* I want to be able to like a post

### When I’m on the ‘/’ or ‘/post/<<int:image_id>>’ page
* I can click the heart icon on a post
So I can show that I enjoyed a post or give support

## See a posts likes

### As a logged in or logged out user
* I want to be able to view a specific posts likes

### When I’m on the ‘/’ or ‘/post/<<int:image_id>>’ page
* I can click the number of likes on a post to see a modal with all users who liked it
So I can see who enjoyed the post

## ‘Unlike a post’

### As a logged in user
* I want to be able to ‘unlike’ a post
### When I’m on the ‘/’ or ‘/post/<<int:image_id>>’ page
* I can click the ‘heart’ icon on a post I already liked
So that I can stop liking a post I don’t enjoy anymore or remove an accidental like

# Following

## Follow an account

### As a logged in user
* I want to be able to follow another user’s account
### When I’m on the ‘/username' page
* I can click the follow button on their profile page
So that I can stay in contact with friends and family or see interesting content from pages I enjoy

## See an accounts followers and who is following them

### As a logged in or logged out user
* I want to be able to view who is following a certain account and who that account follows

### When I’m on the ‘/username’ page
*I can click the followers or following buttons to see a modal with users in it
So that I can see mutual contacts or find interesting pages to follow

## ‘Unfollow’ an account

### As a logged in user
* I want to be able to unfollow another user’s account
### When I’m on the ‘/username’ page
* I can click the unfollow button in the user’s profile
So that I can unfollow accounts I no longer want to see content from
