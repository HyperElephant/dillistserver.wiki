# API
prefix: /API

## Profiles
prefix: /profiles
### Get

#### /:username

### Post
 
#### /:username/friend
Add user with username as friend to current user
#### /:username/delete
Remove friendship with user with username
#### /:username/request
Request to be friends with user with username
#### /:username/accept
Accept friendship request from user with username

## Users
### Get
#### /:user

#### /friends

#### /users

### Put
#### /:user

### Post
#### /user/login

#### /users

## Wishes
prefix: /wishes
### Get

#### /

#### /user/:user

### /claimed

### Post 

#### /

#### /:wish

#### /:wish/claim

#### /:wish/unclaim

### Delete 
#### /:wish
