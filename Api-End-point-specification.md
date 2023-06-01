### To implement the "Good Night" application.

Here's an example of how you can structure the RESTful API
- Clock In operation:
Endpoint: POST /users/{userId}/sleep_trackings/clock-in
Description: Allows users to record their bedtime.
Retrieves all clocked-in times of the user, ordered by created time.

- Clock Out operation:
Endpoint: POST /users/{userId}/sleep_trackings/clock-out
Description: Allows users to record their wake-up time.
Retrieves all clocked-in times of the user, ordered by created time.

- Follow a user:
Endpoint: POST /users/{user_id}/follow/{following_user_id}
Description: Allows a user to follow another user.

- Unfollow a user:
Endpoint: DELETE /users/{userId}/unfollow/{following_user_id}
Description: Allows a user to unfollow a previously followed user.

- Get sleep records of following users:
Endpoint: GET /users/{userId}/sleep_trackings
Description: Retrieves the sleep records of all users the specified user is following from the previous week. The records are sorted based on the duration of all friends' sleep length.
