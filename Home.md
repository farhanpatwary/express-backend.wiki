# Welcome to the express-backend wiki!
You can use this repo to quickly get an Express.js application up and running.  
The app has a database connection, which uses a MongoDB connection string to connect to your MongoDB database, all you have to do is **enter your MongoDB connection string in the .env file** as shown below.  
This app uses JSON web tokens for authentication.  
## To use this repository:
1. Run `npm install` to install all dependencies 
2. Create the .env file in the project directory so that the file structure is something like this:
```
.
├── config
├── db
├── .git
├── middleware
├── models
├── node_modules
├── routes
├── tests
├── app.js
├── .env
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── README.md
```
3. You now are set up and can start adding features.

## Environment variables
By default you will need these variables in the .env file:
```
PORT=
DB_URL=
DB_URL_TEST=
SECRET=
```
Where:
* PORT is the HTTP port to be used by the server
* DB_URL is the MongoDB connection string
* DB_URL_TEST is the MongoDB connection string for your test database
* SECRET is the secret used when generating JSON Web tokens for authentication