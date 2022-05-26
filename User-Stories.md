user stories...

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to create a new account

Acceptance Criteria: When a user visits the website, they can click `Sign Up` and will be provided a form to enter their user account information. Upon submitting the form, they will be redirected to the home page as a session user. The form will only submit if there are no validation errors and will let the user know what they need to fix if errors are present

### Sign In
* As an unregistered and unauthorized user, I want the ability to sign into my existing account

Acceptance Criteria: When a user visits the website, they can click `Sign In` and can enter their username and password to access their account. If there are no validation errors, they will be redirected to their home page, otherwise, error messages will be displayed to prompt the user to fix their credentials. 

### Sign out
* As a signed-in user, I want to be able to easily sign out so that others cannot accessor make changes to my account

Acceptance Criteria: While signed in, there is a `Sign Out` button accessible from every page. Upon clicking, this will end my session and make it so the account is not accessible until the correct credentials are provided again. Once the user is logged out, they will be redirected to the splash page

### Demo User
* As an unregistered and unauthorized user, I would like to visit the website as a demo user, so I have access to the same features of a registered user without signing up or logging in

Acceptance Criteria: The splash page will have a `Try a Demo` button that allows the user to enter and access all features of the website without entering credentials.

## Channels 

### Create Channels
* As an authorized user, I would like to be able to create a new channel 

Acceptance Criteria: The main page will have channels listed in a side menu. When the user hovers next to the channels, a `+` will appear. When clicked, a form modal will pop up, allowing the user to create a new channel once they enter a name and submit

### View Channels
* As an authorized user, I would like to be able to view posts in a channel that I am subscribed to or find channels to join

Acceptance Criteria: Channels the user is already subscribed to will appear in a navigation list. The user can click on one of these channels, and will be redirected to the channel page. At the bottom of the navigation list, there will be a `Browse Channels` button that the user can use to show a page with all existing channels. The user will be able to join as they like. 

### Edit and Delete Channels
* As an authorized user, I would like to be able edit and delete channels 

Acceptance Criteria: Once a user has navigated to a channel page, they can click the channel name, and a modal will pop up. The modal will display different options depending on whether the user created the channel or not. If they did create the channel, the will be able to edit and delete. If they are only a member of the channel, they will be able to edit or leave the channel. 

## Real-Time Chat 

### Create Message Posts
* As an authorized user, I would like the ability to create a new message in a channel in which I am a member 

Acceptance Criteria: On the channel page, the user will be able to post a message that will be visible to all channel members. The message will only post if there is a message body. 

### View Message Feed
* As an authorized user, I would like to see all posts in a channel where I am a member 

Acceptance Criteria: When a user is on a particular channel page, all message posts will be displayed in reverse chronological order and the user will be able to scroll through to view all messages. 

### Edit Message Posts
* As an authorized user, I would like the option to edit a post I have already made 

Acceptance Criteria: When hovering over messages that the user has posted, an `Edit` button will be visible that allows the user to change the message body as needed. 

### Delete Message Posts 
* As an authorized user, I would like the option to delete a post I have created 

Acceptance Criteria: When hovering over a message the user has created, a `delete` option will appear. Upon clicking delete, the user can confirm and the message will no longer appear in the channel. 

## Direct Messages and Group Messages

### Create Direct or Group Messages
* As an authorized user, I would like to be able to create a direct and private message to another user or group of users

Acceptance Criteria: On the navigation menu, there will be a section for direct messages where the user can click the `+` to start a new message thread with one or more users.

### View Direct or Group Message Threads
* As an authorized user, I'd like to see all message threads between myself and other users

Acceptance Criteria: Under the direct messages section on the navigation menu, a list of all message threads will be shown unless they are set to hidden (See below for more on this feature). When they click a message thread, they will see the full conversation history. 

### Edit Direct or Group Messages
* As an authorized user, I would like to be able to edit a message in direct message thread 

Acceptance Criteria: When on a message thread page, the user will have the option to edit messages that they have authored. When they hover over one of their messages, an `Edit` button will appear and allow the user to change their message body. 

### Edit Direct or Group Message Users
* As an authorized user who created a group, I would like to be able to edit the users currently in that group message

Acceptance Criteria: When on a message thread page, the user will have the option to edit group members of groups they have created. This option will be displayed near the group link

### Delete Direct or Group Messages
* As an authorized user who created a group, I would like to be able to delete message threads that I no longer want to use.

Acceptance Criteria: On the main page, when hovering over the list of existing message threads, an `x` will appear that will allow the user to hide that conversation. If they start a new conversation with the same individuals from that hidden conversation, the message history will already be preserved and the thread will be shown on the main page again. 