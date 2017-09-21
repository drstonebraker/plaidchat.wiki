<!--
### REST
index
show
new
create
edit
update
destroy
-->
# All restful routes
+ 'X' = independent route not needed
+ '?' = bonus
+ **bold** = required

## Backend

### Static

+ root

### Api

#### users
+ ~~/api/users/, #index, GET, X~~
+ /api/users/:user_id/, #show, GET, ?
+ **/api/users/:user_id/, #create, POST**
+ /api/users/:user_id/, #update, PATCH/PUT, ?
+ /api/users/:user_id/, #destroy, DELETE, ?

#### teams
+ /api/teams/, #index, GET, ?
+ **/api/teams/:team_id/, #show, GET**
+ **/api/teams/, #create, POST**
+ /api/teams/:team_id/, #update, PATCH/PUT, ?
+ /api/teams/:team_id/, #destroy, DELETE, ?

#### team memberships
+ **/api/team/:team_id/team_memberships/, #create, POST**

#### channels
+ **/api/:team_id/channels/, #index, GET, X(teams#show)**
+ **/api/channels/:channel_id/, #show, GET**
+ **/api/channels/:channel_id/, #create, POST**
+ /api/channels/:channel_id/, #update, PATCH/PUT, ?
+ /api/channels/:channel_id/, #destroy, DELETE, ?

#### messages
+ **/api/:channel_id/messages/, #index, GET, X(channel#show)**
+ /api/messages/:message_id/, #show, GET, ?
+ **/api/messages/:message_id/, #create, POST**
+ **/api/messages/:message_id/, #update, PATCH/PUT**
+ **/api/messages/:message_id/, #destroy, DELETE**


## Frontend

#### users
+ /users/, #index, ?
+ /users/:userId/, #show, ?
+ **/signup/, #new**
+ /users/:userId/edit/, #edit, ?

#### session
+ **/login/, #new**

#### teams
+ **/teams/, #index, X(channel#show)**
+ **/:teamId/, #show, X(default channel#show)**
+ **/new/, #new**
+ /:teamId/edit/, #edit, ?

#### channels
+ **/:teamId/channels/, #index, X(channel#show)**
+ **/chat/:teamId/:channelId/, #show**
+ **/:teamId/channels/new/, #new, X(channel#show modal)**
+ /:teamId/channels/:channelId/edit/, #edit, ?

#### messages
+ **/:teamId/:channelId/messages, #index, X(channel#show)**
+ /:teamId/:channelId/:messageId/, #show, ?
+ **/:teamId/:channelId/messages/new/, #new, X(channel#show)**
+ **/:teamId/:channelId/messages/:messageId/edit/, #edit, X(channel#show)**

#### 404
+ **/404, #show, ?**
