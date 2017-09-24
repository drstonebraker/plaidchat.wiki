#### Users
+ password_digest
  + null: false
  + index (scope: username)
+ session_token
  + null: false
  + index
  + unique
+ username
  + null: false
  + index
  + unique
+ avatar_url
  + null: false
+ default_team_id
  + null: false

#### Teams
+ name
  + null: false
  + unique

#### Channels
+ name
  + unique (scope: team_id)
  + null: false
+ is_direct_message:boolean
  + default: false
  + null: false
+ team_id:integer
  + index
  + null: false

#### Messages
+ author_id:integer
  + null: false
  + index
+ channel_id:integer
  + null: false
  + index
+ body:text
  + null: false

#### TeamMemberships
+ team_id:integer
  + null: false
  + index
+ user_id:integer
  + null: false
  + index
  + unique (scope: team_id)
+ default_channel_id
  + null: false

#### ChannelMemberships
+ channel_id:integer
  + null: false
  + index
+ user_id:integer
  + null: false
  + index
  + unique (scope: channel_id)
