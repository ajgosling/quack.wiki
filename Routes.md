# Frontend Routes
* `/` - Homepage
* `/signup` - Sign Up
* `/login` - Login
* `/channel/:channelId` - Channel display page
* `/:channelId/info` - Channel display page with info

# Backend Routes

## Home

* `GET /` - Homepage

## users
* `GET /api/users` - returns all users information (user search)
* `POST /api/users` - Sign Up
* `PATCH /api/users/:user_id` - Update user information
* `DELETE /api/users/:user_id` - Delete user

## session
* `POST /api/session` - Login
* `DELETE /api/users` - Logout

## channels

* `GET /api/channels/` - returns return all channels in workspace
* `GET /api/channels/:channel_id` - returns channel information
   * `GET /api/channels/:channel_id/users` - returns all users of channel
   * `GET /api/channels/:channel_id/messages` - returns all messages of channel
* `POST /api/channels` - create channel
* `PATCH /api/channels/:channel_id` - update channel (includes adding/deleting member subscriptions)
* `DELETE /api/channels/:channel_id` - delete channel

## messages

* `POST /api/messages` - create message
* `PATCH /api/messages/:message_id` - edit message
* `DELETE /api/messages` - delete message