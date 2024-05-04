# Microservice Architecture
## MS Authenticate
The `ms-authenticate` is used for all on-boarding features such as registration, login and updating security information like the password. It is separated into its own microservice to encapsulate authentication, including JWT token generation and password hashing. However, it uses the same database as `ms-user` to enable easy access to newly added users. `ms-authenticate` provides the following endpoints:
- POST `authenticator/user`: used for registration
- POST `authenticator/token`: used for login
- PATCH `authenticator/password`: used to update the user's password

A new user is required to provide a username, an email address and a password upon registration. The username as well as the email address must be unique. To log in a user can then use either their email address or their username in combination with their password. When saving the user in the database the following fields are instantiated:
- username
- email
- password (hashed before saved in the database)
- image / profile picture
- preferences (like `italian`)
- restrictions (like `vegan`)
- following
- followers
- created_at
- updated_at

## MS User
The `ms-user` is used for all operations on users in the database such as searching, adding information and follow / unfollow users. The microservice uses the same database as `ms-authenticate` to enable easy access to newly added users and their IDs. It provides the following endpoints:
- GET `users/{user_id}`: used to get a user by ID
- GET `users/?username={username}`: used to get a user by username
- PATCH `users/`: used to update the user's profile (for example with preferences, username, email)
- PATCH `users/image`: used to update the user's profile picture
- DELETE `users/`: used to delete the user
- PATCH `users/following/{user_id}`: used to follow another user
- DELETE `users/following/{user_id}`: used to unfollow another user
- GET `users/{user_id}/following`: used to get a list of users the user is following
- GET `users/{user_id}/followers`: used to get a list of users who follow the user
- GET `users/dietary_criteria`: used to get a list of possible preferences and restrictions

Upon log in the user is able to change their data including username, email, profile picture, preferences and restrictions. The password is changed via `ms-authenticate` to separate responsibility.

## MS Review
The `ms-review` is used for all operations on reviews in the database such as creating, filtering, feed listing and liking / unliking. The microservice uses its own database. It provides the following endpoints:
- POST `reviews/`: used to create a review
- PATCH `reviews/image`: used to add an image to a review
- GET `reviews/{review_id}`: used to get a review
- GET `reviews/feed`: used to get all reviews written by users the user is following
- GET `reviews/users`: used to get all reviews written by the user
- GET `reviews/locations`: used to get all reviews connected to a certain place
- PATCH `reviews/{review_id}/likes`: used to like a review
- DELETE `reviews/{review_id}/likes`: used to unlike a review

When a new review is created a test, the rating and the corresponding place are required. Additionally, when saving the review in the database the following fields are instantiated:
- user_id / author
- username
- image
- like_count
- liked_by
- created_at

## MS Frontend