# MS Authenticate

The `ms-authenticate` is used for all on-boarding features such as registration, login and updating security information like the password. It is separated into its own microservice to encapsulate authentication, including JWT token generation and password hashing. However, it uses the same database as `ms-user` to enable `ms-user` to easily access newly added users.

# MS User

# MS Review

# MS Frontend