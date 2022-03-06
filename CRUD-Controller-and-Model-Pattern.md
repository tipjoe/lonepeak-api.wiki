# What is CRUD?
**CRUD (create-read-update-delete)** refers to how we handle data. This article is about "back end" data handling specific to our Laravel app (lonepeak-api), but the concepts apply broadly. 

See this same wiki in `lonepeak-front` [link here] for a related overview of handling data in the browser. 

Data can be in many places. A few common ones are: 

* Database (like MySql)
* Cache (like Redis)
* In running code (like a Laravel application)
* Files (text, csv, xml, json, etc.)

# Data Models and Relationships
In an application, we model data to represent real things like a _user_, _post_, _comment_, or _group_. In Laravel, we call these "things" **models**. In a database like MySql, we call them **entities**. 

Models can be _related_ to each other. For example, one **user** can write many **comments**. We say they have a one-to-many relationship. If we were modeling a family, we could say that a person has only one birth mother. This is a one-to-one relationship. 

The creators of software decide the _business rules_ that dictate the data model and the relationship. For example, another application may decide that a person can have two or more moms to account for birth mothers, adoption, step-relationships, polygamy, or whatever. 

[insert visual here depicting these relationships in a database and in code]

# CRUD Lifecycle
Let's do an example with user registration on a website. A user visits a site, clicks the "register" button and fills out a form with things like name, email, and password. What happens when they click the submit button?

[replace or supplement this text description with visual diagrams]

## Create (C)
1. The form data is sent from the client (browser, app) to a server (e.g. Laravel app). 
2. The server decides what to do with it based on a few things: type of request (usually HTTP), the request _method_ (GET, POST, PUT, DELETE),  and the route (https://www.website.com/user).
3. It this case, we're trying to **create** or register a new user in the system so this will be an HTTP POST request to /user
4. In the route definition file (e.g. web.php or api.php), /user is mapped (points to) a **controller** and an **action**. In this case, it might be UserController::create(). 
5. Inside the UserController class, we find a method (name for a function when it's part of a class) called create.
6. The create method validates the data sent in the request. For example, if registering a user requires a valid email address, if the user mistyped the email as joe.gmail.com instead of joe@gmail.com, validation would fail and the request would "throw an exception" instead of succeeding. 
7. If the data is valid, the Controller (PHP class) can use the Model (PHP class) to create the new User record in the database (MySql users table). 

## Read (R)
OK, the user is registered and in your web application. They click their "profile" from the menu because they want to change their password. 

1. Clicking "profile" sends an HTTP GET request to /user/1 (1 is the user's ID) from the client to the server. 
2. The route configuration file (e.g. web.php) maps /user/{id} ({id} is a placeholder for whatever ID they send, in this case, 1) to the UserController::show() method (also called an action).
3. The show() method receives the ID and checks to ensure the the currently logged in user has permission to access the record for the ID they sent.
4. The show() method then uses the User model to retrieve user the user's record from the database (by looking up the ID). 
5. If successfully, it returns the user's name, email, and password (if you choose to return all of this) to the client.
6. If not successful, the show method throws an exception and an error response is returned to the client. 

Now the page has the user's data to show in the profile page. 

## Update (U)
The user enters a new password in the password field in the web form and hit's Save.

1. An HTTP PUT request to /user/1 is sent from the client to the server with the new password. 
2. The route file maps PUT /user/{id} to UserController::update()
3. UserController::update() confirms this user has permission to update this user record. 
4. The controller method/action (update()) uses the User model to save the change to the database.

## Delete (D)
The user decides she hates this web app and wants to delete her account so she goes to her profile page and clicks the big red "Delete" button. 

1. An HTTP DELETE request to /user/1 is sent from the client to the server.
2. The route file maps DELETE /user/{id} to UserController::destroy().
3. The destroy() method verifies that this user has permission to delete the account.
4. The destroy() method uses the User model to delete the record from the database.
5. destroy() sends a response back to the browser saying the deletion was successful.

# Now Go Follow Real Code
It's that simple (kind of). Now go to the `lonepeak-api` repository code and follow the code to see these steps happening. 

1. Find the routes/web.php file and pick a line. 
2. See how the route/path is mapped to a Controller:action
3. In the Controller::action, see how it's checking for permissions, validating data, and using a model to save the data to the database.

If you think the code is missing something it should have, you could be right. Programmers miss little things all the time. This is why writing tests and having other people review code is so important. 

# Extra Laravel Features
We use this CRUD pattern so often that Laravel has some cool features to create this code much faster. Get familiar with the following Laravel docs. 

* [Controllers](https://laravel.com/docs/8.x/controllers)
* [Models (Eloquent)](https://laravel.com/docs/8.x/eloquent)
* [Routing](https://laravel.com/docs/8.x/routing)

Other good topics are [Validation](https://laravel.com/docs/8.x/validation#main-content), [Form Requests](https://laravel.com/docs/8.x/validation#form-request-validation), and [Error Handling](https://laravel.com/docs/8.x/errors). But don't get buried in documentation. It's better to review that quickly, then go to real code and try to follow how it's working. 
