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
+ /api/users/:userId/, #show, GET, ?
+ **/api/users/:userId/, #create, POST**
+ /api/users/:userId/, #update, PATCH/PUT, ?
+ /api/users/:userId/, #destroy, DELETE, ?

#### teams
+ /api/teams/, #index, GET, ?
+ **/api/teams/:teamId/, #show, GET**
+ **/api/teams/:teamId/, #create, POST**
+ /api/teams/:teamId/, #update, PATCH/PUT, ?
+ /api/teams/:teamId/, #destroy, DELETE, ?

#### channels
+ **/api/channels/, #index, GET, X(teams#show)**
+ **/api/channels/:channelId/, #show, GET**
+ **/api/channels/:channelId/, #create, POST**
+ /api/channels/:channelId/, #update, PATCH/PUT, ?
+ /api/channels/:channelId/, #destroy, DELETE, ?

#### messages
+ **/api/messages/, #index, GET, X(channel#show)**
+ /api/messages/:messageId/, #show, GET, ?
+ **/api/messages/:messageId/, #create, POST**
+ **/api/messages/:messageId/, #update, PATCH/PUT**
+ **/api/messages/:messageId/, #destroy, DELETE**


## Frontend

#### users
+ /:teamId/users/, #index, ?
+ /:teamId/users/:userId/, #show, ?
+ **/:teamId/signup/, #new**
+ /:teamId/users/:userId/edit/, #edit, ?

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
