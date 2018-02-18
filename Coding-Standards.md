# Coding Standards
The following is an agreed set of coding style and formatting for the purpose of this project.
This document will give a clear set of guidelines for each developer to follow in order to keep the production of this application as efficient as possible.

## Coding style:

All variable names will be done with camelCase.

All opening and closing statements will be directly followed by {.



Each php file if needed will have html with embedded php.

            `<?php
             //adapted from https://stackoverflow.com/questions/20649921/php-redirect-on-login
                session_start();
                if (isset($_SESSION['username'])) {
                    $username = $_SESSION['username'];
            ?>
                   
                   <h1>Hello <?php $username ?></h1>
                    <h2>This is the Members Area</h2>
                    <?php include 'index.php';?>
                    <a href='logout.php'>Logout</a>
               <?php }?>`
Html markup can be echoed out as a string by php but it is more difficult for finding errors in the markup.

## Comments
All files will have a comment at the top of each file containing the filename,
the name of the developers on the team,
the date and the version of the application.

`/* App Name: Gig Guide.
  * @Author's:
  * Kevin Gleeson
  * Colm Woodlock
  * Version: 1.0
  * Date: 18/02/2017
  *
*/`

Every method and statement should have a small comment on what the block of code does.
With each statement end it will have a comment with end followed by the name of the function.

`//end for loop`

Any unfinished code will have @ToDo commented on the top of the block of code with a small description of what still needs to be done.

`//@ToDO test output of for loop`