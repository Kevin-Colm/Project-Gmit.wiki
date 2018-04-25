
# PHP
For this application we decided to use php.
PHP is a server side scripting language that can be interpreted by the server.
The PHP files are stored on a server, when a request is made client side for a particular file the file is parsed by the server and returned to the user as html for the browser to display.

If any database queries in the php file requested by the client, the server connects to the database retrieves the requested information then binds the query to parameters that have been set.
These parameters are then echoed as literal text usually held within html markup and sent back out to the browser as a response.

# Apache Server
Apache was used as the server for this project.
The project files are held within the (www folder) this is then accessed through the browser by http://localhost/Project-GMIT/.
This will launch the home page.
WAMP server has mySql and a php 7 interpreter on install so we could start developing straight away with little configuration needed.

# MySql
The database chosen to hold all of the user data.
We had already had some experience with mySql and decided that this would be the best and quickest way to get the database setup.
