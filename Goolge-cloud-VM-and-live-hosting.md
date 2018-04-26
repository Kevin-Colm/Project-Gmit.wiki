# Google Cloud Vm
We had first thought about using PagodaBox or Heroku to deploy our app to live test environment but after many hours there was a major problem with both platforms in exporting the database to their servers.
A static web page was displaying perfectly but when the database came into the picture it failed to load.
We tried many different suggested ways of getting the database to migrate to Pagodabox but the problem was php v 7 has not been fully implemented to their servers yet.

After this we decided to go with having a the project repository and wamp server installed on a virtual machine on Goolge Clouds platform.

We set up the ini config file to allow all incoming connections to the server so the application can be used as a deployed test environment.
The server is only turned on when we are testing any new functionality that has been added.
 
* [Click here for a demo of our live site](http://35.227.110.232/project-gmit/)