Static Pages
Using the request/response cycle as a guide, this has been our workflow when making a Rails app.

*     Generate a new Rails app.
*     Generate a controller and add an action.
*     Create a route that maps a URL to the controller action.
*     Create a view with HTML and CSS.
*     Run the local web server and preview the app in the browser.

Dynamic Pages
* The request hits the Rails router.
* The router maps the URL to a controller action to handle the request.
* The controller action recieves the request, and asks the model to fetch data from the database.
* The model returns data to the controller action.
* The controller action passes the data on to the view.
* The view renders the page as HTML.
* The controller sends the HTML back to the browser.

Reference : 
* https://www.codecademy.com/articles/request-response-cycle-static
* https://www.codecademy.com/articles/request-response-cycle-dynamic
* https://www.codecademy.com/courses/learn-rails/lessons/one-model/exercises/one-model-create-messages-ii