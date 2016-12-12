# Schema formats:
All schemas are in descriptive directory with format *_model.js
ex: `app/users/user_model.js`
# Backend Endpoints:

## User calls:


`/api/user/check/hi`
* `GET`
* `auth: admin`
* Returns JSON object saying hi

`/api/user/login`
* `GET`
* `auth: none`
* Params:
`{
username: String,
email: String
}`
* Updates jwt on backend if user exists, creates new user if user does not exist

`/api/user/:username`
* `GET`
* `auth: standard`
* Returns: `user` object
* Grabs user information from database

`/api/user/multi`
* `GET`
* `auth: standard`
* Returns: array of `user` objects
* Grabs all users from a teammate array passed to the endpoint

`/api/user/:id`
* `POST`
* `auth: standard`
* params:
`{
first_name: String,
last_name: String,
github: String,
linkedIn: String,
resume: String
}`
* Returns updated `user` object
* Updates a user entry in the database

`/api/user/:id`
* `DELETE`
* `auth: standard`
*Returns none, deletes user on backend

## Administrator calls

`/api/admin/:id`
* `POST`
* `auth: admin`
* params:
`{
role: String,
}`
* Updates user permission to admin or user

`/api/admin/sponsor/new`
* `POST`
* `auth: admin`
* Returns new `sponsor` object
* Create a new Sponsor

`/api/admin/sponsor/:id`
* `POST`
* `auth: admin`
* params:
`{
sponsorName: String,
sponsor_desc: String
}`
* Returns update `sponsor` object
* Edit a sponsor

`/api/admin/sponsor/:id`
* `DELETE`
* `auth: admin`
* Removes sponsor from backend

`/api/admin/prize/new`
* `POST`
* `auth: admin`
* Returns new `prize` object
* Create a prize

`api/admin/prize/:id`
* `POST`
* `auth: admin`
* params:
`{
prizeName: String,
prize_desc: String
}`
* Returns updated `prize` object
* Edit a prize

`/api/admin/prize/:id`
* `DELETE`
* `auth: admin`
* Removes prize from backend

`/api/alert/new`
* `POST`
* `auth: admin`
* params:
`{
text: String
}`
* Pushes a new alert to database

##Teams calls:

`/api/teams/`
* `GET`
* Returns array with all teams in backend

`/api/teams/teammates`
* `GET`
* `auth: standard`
* params:
`{
teammates: Array of Strings
}`
* Returns array of teammates

`/api/teams/:name`
* `POST`
* `auth: standard`
* Returns a new team
* Create a team

`/api/teams/:id/modify`
* `POST`
* `auth: standard`
* params:
`{
teamname: String,
team_desc: String,
status: String,
location: String
}`
* Returns updated `team` object

`/api/teams/:id`
* `DELETE`
* `auth: standard`
* Deletes team on backend

`/api/teams/:id/modify/:username`
* `POST`
* `auth: standard`
* params:
`{
username: String
}`
* Adds username to teammate array in specified team

`/api/teams/:id/modify/:username`
* `DELETE`
* `auth: standard`
* params:
`{
username: String
}`
* Removes username from teammate array in specified team

`/api/teams/:id/help`
* `POST`
* `auth: standard`
* params:
`{
help: String
}`
* Sets specified team's help boolean on backend


## Sponsor's calls

`/api/sponsors/`
* `GET`
* Returns all sponsors in the database

## Prizes calls

`/api/prizes`
* `GET`
* Returns all prizes in the database

## Alerts calls

`/api/alerts/`
* `GET`
* Returns all prizes in the database
