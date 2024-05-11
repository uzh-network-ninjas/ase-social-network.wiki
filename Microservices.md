# Microservice Architecture
## MS Authenticate - FastAPI Microservice 🛡️
### Overview
The `ms-authenticate` microservice is crucial for handling all onboarding functionalities such as user registration, login, and updating security features like password management. It plays a key role in user authentication, generating JWT tokens, and securing password hashes.

It shares a database with `ms-user` to ensure seamless integration and immediate access to user data post-registration.

### Key Features
- **User Registration**: Register with username, email, and password.
- **User Login**: Authenticate using username or email and password.
- **Password Management**: Securely update user passwords.

### API Endpoints
- **POST `/authenticator/user`**: Registers a new user.
- **POST `/authenticator/token`**: Generates a token upon login.
- **PATCH `/authenticator/password`**: Updates a user's password.

### Data Model
A new user is required to provide a username, an email address and a password upon registration. The username as well as the email address must be unique. To log in a user can then use either their email address or their username in combination with their password. When saving the user in the database the following fields are instantiated:
- `username`: Must be unique.
- `email`: Must be unique and used for logging in.
- `password`: Hashed for security.
- `image`: Profile picture or avatar.
- `preferences`: Such as 'Italian cuisine'.
- `restrictions`: Such as 'vegan'.
- `following`: List of followed users.
- `followers`: List of followers.
- `created_at`: Account creation timestamp.
- `updated_at`: Last update timestamp.

### Technology Stack
- **FastAPI**: For high performance and easy API creation.
- **JWT**: For secure token generation.
- **Bcrypt**: For password hashing

## MS User - FastAPI Microservice 👥
### Overview
The `ms-user` microservice is designed to manage all user-related activities within our application. It facilitates user profile management, including search, update, and social features like following and unfollowing users. This microservice shares its database with `ms-authenticate` to ensure seamless integration and access to user data.

### Key Features
- **User Profile Management**: Update user information such as preferences, profile pictures, and personal details.
- **Social Interactions**: Users can follow or unfollow other users, enhancing the social aspect of the application.
- **Search and Retrieval**: Retrieve user information by ID or username.

### API Endpoints
- **GET `/users/{user_id}`**: Retrieve a user by their ID.
- **GET `/users/`**: Search for a user by username with a query like `?username={username}`.
- **PATCH `/users/`**: Update the user's profile information.
- **PATCH `/users/image`**: Update the user's profile picture.
- **DELETE `/users/`**: Delete a user profile.
- **PATCH `/users/following/{user_id}`**: Follow another user.
- **DELETE `/users/following/{user_id}`**: Unfollow a user.
- **GET `/users/{user_id}/following`**: List the users that a user is following.
- **GET `/users/{user_id}/followers`**: List the users who follow the user.
- **GET `/users/dietary_criteria`**: Retrieve a list of potential dietary preferences and restrictions.

### Data Model
User profiles include the following information:
- `username`: A unique identifier chosen by the user.
- `email`: User's email address.
- `profile_picture`: A link to the user's profile image.
- `preferences`: User-selected preferences such as dietary needs.
- `restrictions`: Dietary or other restrictions.
- `following`: List of user IDs that the user is following.
- `followers`: List of user IDs that follow the user.
- All user data can be updated, except the password which is handled by `ms-authenticate`.

### Technology Stack
- **FastAPI**: For high performance and easy API creation.
- **Boto3**: To handle form-data used for the image upload.

## MS Review - FastAPI Microservice 🌟
### Overview
The `ms-review` microservice manages all review-related functionalities within our application. It handles operations such as creating, updating, and querying reviews, and operates with its own dedicated database to maintain independence and performance.

### Key Features
- **Create Reviews**: Users can submit reviews, which include text, ratings, and optionally images.
- **Review Interactions**: Users can like or unlike reviews.
- **Query Reviews**: Supports filtering reviews by various criteria, including author and location.

### API Endpoints
- **POST `/reviews/`**: Create a new review.
- **PATCH `/reviews/image`**: Add an image to an existing review.
- **GET `/reviews/{review_id}`**: Retrieve a specific review.
- **GET `/reviews/feed`**: Fetch all reviews from users the requesting user follows.
- **GET `/reviews/users`**: Obtain all reviews written by the requesting user.
- **GET `/reviews/locations`**: Retrieve reviews linked to a specific location.
- **PATCH `/reviews/{review_id}/likes`**: Like a specific review.
- **DELETE `/reviews/{review_id}/likes`**: Unlike a review.

### Data Model
When a new review is created a test, the rating and the corresponding place are required. Additionally, when saving the review in the database the following fields are instantiated:
- `user_id / author`: The ID of the user who wrote the review.
- `username`: The username of the author.
- `image`: An optional image added to the review.
- `like_count`: The number of likes the review has received.
- `liked_by`: A list of users who have liked the review.
- `created_at`: The timestamp when the review was created.

### Technology Stack
- **FastAPI**: For high performance and easy API creation.
- **Boto3**: To handle form-data used for the image upload.

## MS Frontend 🪟
### Overview
The `ms-frontend` microservice manages providing the frontend in the form of an interactive web application to the user.

### Mockups

TODO: TEXT

[Figma Mockups (ReadOnly)](https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FBJTv9iU2xZaV52sXoUd0nH%2FMain%3Ftype%3Ddesign%26mode%3Ddesign%26t%3DGjks0FtqggmtR5mw-1)

#### Icons
We used HeroIcons as a primary icon source. If a specific icon was not available from HeroIcons we used Material Design Icons. For the flags used in the language selection we used lipis svg country flag collection.

- [HeroIcons](https://heroicons.com/)
- [Material Design Icons](https://fonts.google.com/icons)
- [Flag Icons](https://github.com/lipis/flag-icons)

### Views

TODO:

### Components

TODO:

### Primevue

#### Adding new presets

### Technology Stack

- Vue (Vite)
- Vue Router
- Pinia
- Vue i18n
- GoogleMaps Javascript API
- Primevue
- Tailwind
- EsLint
- Prettier
- Axios
- JwtDecode

### Linting & Formatting

TODO:


