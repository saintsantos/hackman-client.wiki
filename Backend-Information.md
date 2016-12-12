# Schema formats:
All schemas are in descriptive directory with format *_model.js
ex: `app/users/user_model.js`
# Backend Endpoints:

## User calls:


`/api/user/check/hi`
* Request type: `GET`
* `auth: admin`
* Returns JSON object saying hi

`/api/user/login`
* Request type: `GET`
* `auth: none`
* Params:
`{
username: String,
email: String
}`
* Updates jwt on backend if user exists, creates new user if user does not exist

`/api/user/:username`
* Request type: `GET`
* `auth: standard`
* Returns: `user` object
* Grabs user information from database

`/api/user/multi`
* Request type: `GET`
* `auth: standard`
* Returns: array of `user` objects
* Grabs all users from a teammate array passed to the endpoint

`/api/user/:id`
* Request type: `POST`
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
* Request type: `DELETE`
* `auth: standard`
*Returns none, deletes user on backend

## Administrator calls

`/api/admin/:id`
* Request type: `POST`
* `auth: admin`
* params:
`{
role: String,
}`
* Updates user permission to admin or user

`/api/admin/sponsor/new`
* Request type: `POST`
* `auth: admin`
* Returns new `sponsor` object
* Create a new Sponsor

`/api/admin/sponsor/:id`
* Request type: `POST`
* `auth: admin`
* params:
`{
sponsorName: String,
sponsor_desc: String
}`
* Returns update `sponsor` object
* Edit a sponsor

`/api/admin/sponsor/:id`
* Request type: `DELETE`
* `auth: admin`
* Removes sponsor from backend

`/api/admin/prize/new`
* Request type: `POST`
* `auth: admin`
* Returns new `prize` object
* Create a prize

`api/admin/prize/:id`
* Request type: `POST`
* `auth: admin`
* params:
`{
prizeName: String,
prize_desc: String
}`
* Returns updated `prize` object
* Edit a prize

`/api/admin/prize/:id`
* Request type: `DELETE`
* `auth: admin`
* Removes prize from backend

`/api/alert/new`
* Request type: `POST`
* `auth: admin`
* params:
`{
text: String
}`
* Pushes a new alert to database

##Teams calls:

`/api/teams/`
* Request type: `GET`
* Returns array with all teams in backend

`/api/teams/teammates`
* Request type: `GET`
* `auth: standard`
* params:
`{
teammates: Array of Strings
}`
* Returns array of teammates

`/api/teams/:name`
* Request type: `POST`
* `auth: standard`
* Returns a new team
* Create a team

`/api/teams/:id/modify`
* Request type: `POST`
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
* Request type: `DELETE`
* `auth: standard`
* Deletes team on backend

`/api/teams/:id/modify/:username`
* Request type: `POST`
* `auth: standard`
* params:
`{
username: String
}`
* Adds username to teammate array in specified team

`/api/teams/:id/modify/:username`
* Request type: `DELETE`
* `auth: standard`
* params:
`{
username: String
}`
* Removes username from teammate array in specified team

`/api/teams/:id/help`
* Request type: `POST`
* `auth: standard`
* params:
`{
help: String
}`
* Sets specified team's help boolean on backend


## Sponsor's calls

`/api/sponsors/`
* Request type: `GET`
* Returns all sponsors in the database

## Prizes calls

`/api/prizes`
* Request type: `GET`
* Returns all prizes in the database

## Alerts calls

`/api/alerts/`
* Request type: `GET`
* Returns all prizes in the database
