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
The `ms-frontend` microservice is responsible for delivering the interactive web application to users. It serves as the primary interface for user interaction

### Mockups

Below are the mockups that illustrate the user interface design and layout for the web application. These mockups provide just a visual guideline and may not reflect any updates or design changes during implementation.

[Figma Mockups (ReadOnly)](https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FBJTv9iU2xZaV52sXoUd0nH%2FMain%3Ftype%3Ddesign%26mode%3Ddesign%26t%3DGjks0FtqggmtR5mw-1)

#### Icons
For a consistent and visually appealing interface, we utilize a combination of icon libraries:

- [**HeroIcons**](https://heroicons.com/): Primary source for most UI icons.
- [**Material Design Icons**](https://fonts.google.com/icons): Secondary source used when specific icons are unavailable in HeroIcons. 
- [**Flag Icons**](https://github.com/lipis/flag-icons): For displaying country flags in language selections, we use SVG icons from the Lipis flag collection.

### Views
The application is structured into several key views, each designed to cater to different user interactions and functionalities. 

- **LandingView:**
This view serves as the initial point of contact for users, presenting key information and allowing to change the language between German and English

- **SignUpView:**
The SignUpView allows new users to create an account, entering essential information like username, email and password to get started on the platform.

- **SignInView:**
This view facilitates returning users to log into their accounts and access the features of the app.

- **OnboardingView:**
This view allows the user to select their dietary preferences for easier customisation.

- **HomeView:**
HomeView acts as the central hub for the application, displaying the feed of recently added reviews of the following users.

- **ProfileView:**
This view shows user's profile picture, review, followers and follows count as well as follow and share buttons. Moreover, one can see the reviews added by that user. If the profile view is of the user itself, there is an edit button to edit profile information.

- **SearchUserView:**
This view enables users to search for and connect with other users within the platform.

- **MapView:**
MapView integrates the Google Maps API to provide users with interactive map functionality, such as exploring the map and clicking on places to see details.

- **SettingsView:**
SettingsView serves as the gateway to all user-specific settings. It has three sections: "Profile", "Account" and "Preferences":

- **ProfileSettingsView:**
In this view the user can change their profile picture, username and language.

- **AccountSettingsView:**
In this view the user can change email and password.

- **PreferenceSettingsView:**
In this view the user can change their dietary restrictions and culinary preferences.
    

### Components
The web application is built using modular components that can be reused across different parts of the application. The most important ones are:

- **CreateReviewModal:**
It is a pop-up window that allows the user to create their own review. One can rate the place in a five star scale, write review text and add a picture.

- **PlaceReview:**
This is a component that displays the review, including the rating, text and the picture. Based on where this component is used, one can select to display the username or the name of the place. Moreover, it has the like button to allow users to express their appreciation quickly.

- **PlaceView:**
This component presents comprehensive information about a location, featuring the place's name, type, price level, average ratings from both the user's followers and general Google Maps users, as well as its address, website, and phone number. Additionally, it offers the functionality to post a review and displays reviews posted by the user's followers.

- **SignedInTopNav:**
This component is designed specifically for authenticated users. It displays a top bar with the name of the app, which redirects you to the home page, the place search bar and the profile icon, which allows one to go to the profile and settings view or to sign out.


### Primevue

To enhance our application's UI, we use [primevue](https://primevue.org/) components together with a custom created tailwind preset. This means, that there exists only a preset for components used in our design. If you require any additional presets consult the primevue tailwind preset [documentation](https://tailwind.primevue.org/guides/building-ui-library/) and take a look at already existing presets in our project which can be found under `ms-frontent\src\presets`.

### Technology Stack

Our application leverages a modern technology stack to ensure high performance, scalability, and ease of development:

- **Vite**: Next Generation Frontend Tooling
- **Vue**: JavaScript Framework
- **Vue Router**: Expressive, configurable and convenient routing for Vue.js
- **Pinia**: Persistent store for Vue.js
- **Vue i18n**: Internationalization plugin for Vue.js
- **Google Maps JavaScript API**: API for building dynamic, interactive, deeply customized maps, location, and geospatial experiences
- **Primevue**: UI Suite for Vue.js
- **Tailwind**: Utility-first CSS framework
- **Axios**: Promise-based HTTP Client
- **JwtDecode**: Browser library for decoding JWTs tokens
- **EsLint**: Static code analysis tool
- **Prettier**: An opinionated code formatter


### Linting & Formatting

To maintain high standards of code quality, ms-frontend employs both ESLint and Prettier. ESLint helps identify and fix problems in JavaScript code, while Prettier ensures consistent formatting.

#### Running ESLint
To check code quality with ESLint, run the following command:
```bash
npm run lint
```

#### Running Prettier
To format the code using Prettier, ensuring consistency across developers' environments, run:
```bash
npm run format
```

This configuration minimizes conflicts and discrepancies in pull requests, making the review process more efficient.
