## Requirement specification 2018
Editor: Emil Larsson

### Text saving component for the web.
This application let you save posts on a webpage. This component is using the login part of the system and will use the username from that component.

# UC1 New post.
## Preconditions
A user is authenticated.
## Main scenario
1. Starts when a user have logged in to the system.
2. User click Add new post button.
3. A message is presented to the user and a textarea appears.
4. User writes some text in textarea.
5. Users click save button.
6. System save the text to database and present a message.

# UC2 Delete post.
## Preconditions
A user is authenticated.  
A user have already made a post.
## Main scenario
1. Starts when a user have logged in to the system.
2. User click delete button on a post.
3. System remove the post and present at message to the user.
## Alternate scenario
1. A user tries to delete random posts with `curl`.
2. The system presents a message to user that it did not work.