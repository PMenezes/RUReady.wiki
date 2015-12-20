# Models
This is the model that is the core of _RUReady_ application, keep in mind that we are working with a NoSQL database, a document database (MongoDB):

* Dare
    * Category
    * Dificulty
    * From
    * To
    * Question
        * Type
        * Content
    * Response
        * Type
        * Content

# Project Structure
As we are building the server we will have this structure for the server and client side, our client side in angular will not be so much in focus as the mobile clients, but i will prepare the project for that eventuality.
 

├── client

│   ├── app                 - All of our app specific components go in here

│   ├── assets              - Custom assets: fonts, images, etc… 

│   ├── components          - Our reusable components, non-specific to to our app

├── e2e                     - Our protractor end to end tests

└── server

│   ├── api                 - Our apps server api

│   ├── auth                - For handling authentication with different auth strategies

│   ├── components          - Our reusable or app-wide components

│   ├── config              - Where we do the bulk of our apps configuration

│   │   └── local.env.js    - Keep our environment variables out of source control.

│   │   └── environment     - Configuration specific to the environment the server is being run in

│   └── views               - Server rendered views

This project structure follows the google guidelines for a fullstack application in AngularJs + NodeJs. With the help of Angular-Fullstack boilerplate we can simplify this work as it helps you to construct your project.