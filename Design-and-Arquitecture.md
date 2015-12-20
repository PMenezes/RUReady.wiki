<image>

This is the general architecture of the RUReady project, it's composed by 3 layers (Presentation, Logic and Data Access):
* Presentation: Mobile and Web Application
* Logic and Data Acess: API

This system will have a common API to access data and logic, as we want a real time system we will use Node.js for the api.

The presentation will be done in 3 separate projets: 
Web Application: done with AngularJS
Mobile: IOS and Android native applications, why?, because using an hybrid technology we will have performance issues and programming in the platforms native language will sure be an advantage when we want to maintain the applications and if we want to change different functionalities, and design.  


### The MEAN Stack

So, what is a MEAN stack? The idea is quite simple actually - you have 4 main parts:
* MongoDB as the database
* Express as the web framework
* AngularJS as the frontend framework
* Node.js as the server platform

These are some of the advantages of a MEAN stack:
* Single language is used in the whole application
* Support for the MVC pattern
* JSON is used for transfering data
* Node.js's huge module library
* Open source so you can tweak it to your preferences if you're an experienced user