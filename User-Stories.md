## Users

* As an unregistered user I want to be able to sign up for a new account. 
  * A link/button will render for Signup
  * When clicking this button a form renders to take my information. 
  * Submitting this form with incorrect information will render errors. 
  * Submitting this form with correct information will create a new user account and log me into it. 

* As an logged out user I want to be able to login to my account.
  * A button will render for Login
  * When clicking this button a form renders to take my login information. 
  * Submitting this form with incorrect information will render errors.
  * Submitting this form with correct information will log me into my user account.

* As a logged in user I want to be able to edit my user account.
  * A button will render on my profile page for edit. 
  * Clicking the edit button will render a form populated with my current info. 
  * If I submit this form with incorrect info errors will render. 
  * Submitting this form with correct information will update my user profile to reflect the changes.

## Cheeps
 
* As a logged in user I want to be able to post a new cheep.
  * On the main page a button will render for cheep
  * Clicking this button will make a modal appear with an input for your message. 
  * Clicking the Img or Gif icons will allow you to attach that type of file to your message. 
  * Submitting the cheep with no message or more than 280 characters will render errors. 
  * Submitting the cheep with correct info will cause it to appear on your timeline. 

* As a logged in user I want to be able to delete one of my cheeps.
  * Each cheep will have a options button.
  * Clicking this button will give you the option to delete the specific cheep. 
  * Confirming your delete request will cause the cheep to be deleted and your timeline will be updated. 

## Replies

* As a logged in user I want to be able to reply to a specific cheep.
  * Each cheep will have a reply button. 
  * Clicking this button will cause a modal to appear with a field to enter your reply. 
  * Submitting a reply with no message or a message of more than 280 characters will render errors.
  * Submitting a reply with correct information will update your timeline and add your reply to the cheep. 

* As a logged in user I want to be able to delete one of my replies
  * Each reply will have a options button.
  * Clicking this button will give you the option to delete the specific reply.
  * Confirming your delete request will cause the reply to be deleted and your timeline will be updated. 

## Likes

* As a logged in user I want to be able to like a specific cheep or reply. 
  * Each cheep or reply will have a like button. 
  * Clicking this button will add a like to the specific cheep or reply. 

* As a logged in user I want to be able to delete my like from a specific cheep or reply.
  * Each cheep or reply will have a like button. 
  * Clicking this button if you have previously liked the cheep or reply will delete your like. 

## Messages

* As a logged in user I want to be able to send a direct message to one of my followers who also follows me.
  * The main page will render a button for messages. 
  * Clicking this button will open the messages page. 
  * The Messages page will render a button to create a new message.
  * Clicking this button will allow you to chose a follower that also follows you. once you select the follower you can enter a message. 
  * Submitting the message will cause it to update the message timeline

* As a logged in user I want to be able to delete a direct message I have sent. 
  * Each direct message will have an options button. 
  * Clicking this button will give you the option to delete your message.
  * Confirming your delete option will cause the message to be deleted and the message timeline to update.

## Mentions

* As a logged in user I want to be able to see any cheep that mentions me specifically.
  * The main page will render a button for mentions
  * Clicking this button will open the mentions page. 
  * Mentions page will contain a timeline of cheeps that mention the users specifically.  