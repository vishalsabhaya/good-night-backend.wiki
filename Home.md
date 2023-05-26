### To implement the "Good Night" application.

Here's an example of how you can structure the RESTful API
- Clock In operation:
Endpoint: POST /users/{userId}/clock-in
Description: Allows users to record their bedtime and wake-up time.

- Get all clocked-in times:
Endpoint: GET /users/{userId}/clock-in
Description: Retrieves all clocked-in times of the user, ordered by created time.

- Follow a user:
Endpoint: POST /users/{userId}/follow
Description: Allows a user to follow another user.

- Unfollow a user:
Endpoint: POST /users/{userId}/unfollow
Description: Allows a user to unfollow a previously followed user.

- Get sleep records of following users:
Endpoint: GET /users/{userId}/sleep-records
Description: Retrieves the sleep records of all users the specified user is following from the previous week. The records are sorted based on the duration of all friends' sleep length.
