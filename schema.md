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

#### Teams
+ name
  + null: false
  + unique

#### Channels
+ name
  + unique (scope: team_id)
+ is_direct_message:boolean
+ team_id:integer
  + index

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
+ is_default:boolean
  + null: false
  + index (scope: user_id)
  + default: true

#### ChannelMemberships
+ channel_id:integer
  + null: false
  + index
+ user_id:integer
  + null: false
  + index
  + unique (scope: team_id)
+ is_default:boolean
  + null: false
  + index
  + default: true

