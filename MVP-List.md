WeSlack, a Slack clone, is a communication platform that supports different communication needs. Private messages, public/private channels, sharing media, search chat history...etc.   

:heavy_check_mark: done

### MVP List

#### 1. New account creation, login, and guest/demo login (12/9/2020, 2 days) :heavy_check_mark:
* Database schema
* Basic logic doc
* Users can sign up, sign in, log out
* Users can use a demo login to try the site
* Users can't use certain features without logging in


#### 2. Channels and Main Page(12/11/2020, 2 days)  :heavy_check_mark:
* Users can choose which channels to send messages to
* all users in the channel will see the messages
* Different users have different access to different channels (channel access-controlled)
* can create private/pubic channels
* CSS

#### 3. Messages and Direct Messages (12/13/2020, 2 days)(CRUD on messages):heavy_check_mark:
* log-in and out will not impact the message (messages are stored in the backend database)
* Users can send message to his/her chosen user by clicking on other users' profiles
* The receiver can receive the message (after refreshing the page)
* Users can delete & edit messages that they own
* basic UI & CSS
* Bonus: send emojis

#### 4.Live Chat (12/15/2020, 1 day):heavy_check_mark:
* The messages are live (without refreshing the page, the users can receive updated messages)
* bonus: push notification with chrome (similar to ask permission to geo info?)
* bonus: drop/drag media sharing

#### 5. search channels and users (12/16/2020, 1 day):heavy_check_mark:
* search bar is available to search channels and users
* then the current user can send messages to other users
* then the current user can request join public channels and immediately join without refreshing the webpage
* then the current user can request join private channels and... only have access until approval 

#### 6. Channel Details :heavy_check_mark:
* shows which members are in the channel when clicking

#### 7. Channel Join & Leave :heavy_check_mark:
* When on a channel's page, if the user has not joined the channel, the user will be asked if he/she wants to join
  * if a public channel, the user will join immediately
  * if a private channel, the user has to wait for permission
* Users can leave the channel 





