# Home

* `GET /` - Homepage

# API Endpoints

## users
* `GET /api/users` - returns all users information (user search)
* `POST /api/users` - Sign Up
* `PATCH /api/users/:userId` - Update user information
* `DELETE /api/users/:userId` - Delete user

## session
* `POST /api/session` - Sign In
* `DELETE /api/users` - Sign Out

## channels

* `GET /api/channels/` - returns return all channels in workspace
* `GET /api/channels/:channel_id` - returns channel information
* `POST /api/channels` - create channel
* `PATCH /api/channels/:channel_id` - update channel
* `DELETE /api/channels/:channel_id` - delete channel