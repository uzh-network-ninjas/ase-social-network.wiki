# MS Authenticate

The `ms-authenticate` is used for all on-boarding features such as registration, login and updating security information like the password. It is separated into its own microservice to encapsulate authentication, including JWT token generation and password hashing. However, it uses the same database as `ms-user` to enable easy access to newly added users. `ms-authenticate` provides the following endpoints:
- POST `authenticator/user`: used for registration
- POST `authenticator/token`: used for login
- PATCH `authenticator/password`: used to update the user's password

# MS User

The `ms-user` is used for all operations on users in the database such as searching, adding information and follow / unfollow users. The microservice uses the same database as `ms-authenticate` to enable easy access to newly added users and their IDs. It provides the following endpoints:
- GET `users/{user_id}`: used to get a user by ID
- GET `users/?username={username}`: used to get a user by username
- PATCH `users/`: used to update the user's profile (for example with preferences, username, email)
- PATCH `users/image`: used to update the user's profile picture
- DELETE `users/`: used to delete the user
- PATCH `users/following/
- GET `user/{user_id}/following`: used 

# MS Review

# MS Frontend