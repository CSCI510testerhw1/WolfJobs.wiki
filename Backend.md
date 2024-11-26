# Backend Code: Files and Function Descriptions

## [views](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/views)
This folder contains 7 embedded JavaScript files (ejs) which serve to generate the HTML markup of the app home, log-in, and sign-up pages on the server side.

## [skills](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/skills)
### [required_skills.js](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/skills)
Stores the list of job skills that a user can attach to their profile in the application in JavaScript.

## [routes](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/routes)
This folder stores the routes the application will take in response to client requests.
### [index.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/index.js)
Loads the home controller (see controller section) and makes it so a client request to home loads the home page.
### [users.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/users.js)
Loads the users controllers and handles the client requests in regards to users such as: creating new users, upload resumes to the user profiles, and sign out once the user is done.
### [/api/index.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/api/index.js)
Creates a new request router object that requires the version 1 (v1) information.
### [/api/v1/index.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/api/v1/index.js)
Creates a new request router that requires user information.
### [/api/v1/users.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/api/v1/users.js)
Loads the user controller and handles client requests, specifically for the v1 path.

### [/api/v1/profiles.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/routes/api/v1/profiles.js)
Defines the router which utilizes the new profile and recommendation implemenetations.

## [models](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/models)
This folder contains JavaScript files defining the Mongoose schema for various components of WolfJobs (such as email, job, or application). You can find more information on Mongoose schema [here](https://mongoosejs.com/docs/guide.html)

### [application.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/application.js)
Defines a Mongoose schema for a job application field.

### [authOtp.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/authOtp.js)
Defines a Mongoose schema for a user session.

### [education.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/education.js)
Stores information about the applicant's educational history

### [experience.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/experience.js)
Stores information about the applicant's work history

### [email.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/email.js)
Creates a transport to send email notification to the user

### [food.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/food.js)
Creates a mongoose schema for a food object.

### [history.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/history.js)
Defines a mongoose schema for food history.

### [job.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/job.js)
Defines a mongoose schema for the fields of a job description.

### [resume.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/resume.js)
Defines a mongoose schema for a resume object.

### [user.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/models/user.js)
Defines a mongoose schema for a WolfJobs user.

## [controllers](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/controllers)
This folder stores the controllers used to get and display the data for the users.

### [home_controller.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/controllers/home_controller.js)
Retrieves and renders the home page.

### [resume_controller.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/controllers/resume_controller.js)
Stores the functions needed to upload and retrieve a pdf resume from the database.

### [user_controller.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/controllers/users_controller.js)
Stores the functions to retrieve and render various user-pages such as the user profile, the user sign in or sign up page, and the function to create a new user and new user session.

### [/api/v1/users_api.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/controllers/api/v1/users_api.js)
Here is the main source of the functions utilized by the WolfJobs application. The key to making it all happen. Here is where the functions to sign-in, sign-up, create or edit profiles, create or edit job applications or postings, and the verification for OTP take place. 
For a more in-depth look at how these functions operate, check out our more detailed documentation of the API calls [here](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/frontend/docs/APIs.md).

### [/api/v1/profile_apis.js](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/controllers/api/v1)
Here is the source of functions for the education, experience, and recommendation services. For each model of education and experience, both defined in the model folder, there are 4 methods to create, getAll, delete, and modify either the education or experience of a specific user. There is also a recommendCareer() function which feeds OpenAI with the input experience and education and gives career advice specifically tailored to the user.

## [config](https://github.com/CSCI510testerhw1/WolfJobs/tree/master/backend/config)

### [mongoose.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/config/mongoose.js)
Connects mongoose to the MongoDB database for WolfJobs.

### [passport-jwt-strategy.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/config/passport-jwt-strategy.js) 
Extracts the JSON Web Token (JWT) for the current user, or returns null if no user can be found.

### [/passport-local-strategy.js](https://github.com/CSCI510testerhw1/WolfJobs/blob/master/backend/config/passport-local-strategy.js)
Finds and authenticates users using the passwords and, via serialization, keeps them in the cookies if they are authenticated.

