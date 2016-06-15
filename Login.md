## Overview

The purpose of this assignment is to learn how to implement user login and to manage data specific to a user.  

In this assignment, you will build a 2-page Web application.  The first page contains a login form and the second page, called the _clickme_ page, contains a button that says "Click me," another button that says "Logout" and a number that represents the total number of times the user has clicked the clickme button.  These number of clicks are associated with the user and persist between restarts of the Web server.

## Instructions

In your cse405 workspace, create a folder named _login_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _login_.  Use this database to store button clicks as described below.  All access with the database should be done using PHP PDO facilities.

Within the login database, create a table to store user data: a username, password and click count.

Create a login page.  When the user logs in, the user's browser is directed to load the clickme page.

Use a standard HTML form in the login page to get username and password from the user and submit to a PHP script on the server.  The following code shows what a login form would look like.

~~~
<form action="login.php" method="post">
    Username: <input type="text"     value = "alice" name="username" size="36" /> <br>
    Password: <input type="password" value = "1234"  name="password" size="36" /> <br>
              <input type="submit"   value = "Submit" />
</form>
~~~

The action attribute of the form element specifies the URL that the browser should submit the form data to.  In this case, we send the form data to _login.php_ and we use the HTTP POST method to send the data, which means the browser sends the form data in the body of the HTTP request message sent to the server.

The login.php script extracts the username and password from the HTTP message, then verifies that the given username is in the database.  If the username is valid, the script compares the submitted password with the password for the username stored in the database.  If the passwords don't match, the browser is redirected back to the page with the login form.  If the passwords match, the script stores the username in the PHP session object on the server side as a means to represent the state of being logged in for that user.  Then the script directs the browser to load the clickme page.

The following code shows how to extract form data from the HTTP request message.

~~~
$username          = $_POST['username'];
$submittedPassword = $_POST['password'];
~~~

We use the superglobal $_POST because the form data is sent using HTTP POST method.  If the form data were sent using HTTP GET, then we would use $_GET.  Notice that the keys _username_ and _password_ correspond to the values of the _name_ attribute in the text and password input elements in the form.

After getting (and possibly validating) the form data, you should retrieve the password from the database for the given username.  You'll need to create a prepared statement with an SQL select command for this as follows.  The following assumes that the table with user data is named _users_.

~~~
$stmt = $dbh->prepare("SELECT password FROM users WHERE username = :username");
$stmt->bindParam(':username', $username);
$stmt->execute();
~~~

Study the syntax of the above code.  Notice that _:username_ functions as a placeholder for the username string that will be inserted into the prepared statement using a call to bindParam.

After executing the prepared statement, you should check to see if you got zero rows for a result.  If you get zero rows it means the username does not exist in the database.  In this case, you should redirect the browser back to the login page and terminate the script at that point.  The following code shows how to do this.

~~~
// If there is no such user, then redirect to login page.
if ($stmt->rowCount() == 0) {
    header('Location: ./index.php'); 
    exit();
}
~~~

The above code assumes the page with the login form is in a file named _index.php_.  We call the _header_ function to add a _Location_ line to the HTTP response message header.  This tells the browser to load _index.php_.  After adding the Location line to the header, we call _exit_ to terminate the script because there is no other information that needs to be sent to the browser.

However, if the row count is not zero, then we assume the number of rows to be one (since the username field in the database should contain unique values).  The following code shows how to fetch the first row from the result set in the prepared statement and then access the string from the password column.

~~~
$row = $stmt->fetch();
$actualPassword = $row["password"];
~~~

You should then check if the actual password for the username equals the password that was sent by the browser. If the passwords don't match, you should redirect the browser to the page with the login form.  Use the _header_ function as previously shown to specify the Location for the browser to go to.

If the passwords do match, then you should log the user in.  This is done by storing something in the session object to represent the state of being logged in.  In our case, let's do this by storing the username in the user's session object under the key __username__.  The following code shows how to do this.

~~~
// Log the user in.
$_SESSION['username'] = $username;
~~~

After modifying the session object, you should redirect the browser to load the clickme page.  Do this with the header function as explained previously.

In the clickme page script, you should run the start_session command before you try to access the session object _$_SESSION_.  This is done with the following.  Do this at the beginning of all your scripts that read or write to the session object.

~~~
session_start();
~~~

The clickme page has a button that says "Click me."  Your application should track the number of times the logged in user clicks this button.  You should track the number of clicks separately for each user and maintain these numbers in the database.

You should require that the user be logged in to access the clickme page.  That means you need to check whether the username is stored in the session object.  If the user is not logged in, you should redirect the browser to the login page.  The following code shows how to do this.

~~~
if (!isset($_SESSION['username'])) {
    header('Location: index.php');
    exit();
}
~~~

Add a logout button to the clickme page.  When the user clicks on this button, they should be logged out and directed to the login page.

The most thorough way to log out is to destroy the session object and the session cookie.  The following code does this; it is taken from the PHP website.  Note that after destroying the session object, a new session object will be established when the user accesses the application's Web pages regardless of whether they are logged in our not.

~~~
<?php 
    // The following code can be used to log out a user by destroying the current session.
    // The code is taken from http://php.net/session_destroy

    // Initialize the session.
    // If you are using session_name("something"), don't forget it now!
    session_start();
	
    // Unset all of the session variables.
    $_SESSION = array();

    // If it's desired to kill the session, also delete the session cookie.
    // Note: This will destroy the session, and not just the session data!
    if (ini_get("session.use_cookies")) {
        $params = session_get_cookie_params();
        setcookie(session_name(), '', time() - 42000,
            $params["path"], $params["domain"],
            $params["secure"], $params["httponly"]
        );
    }

    // Finally, destroy the session.
    session_destroy();
?>
~~~

I left out a lot of detail on how to accomplish all the tasks so you'll need to try to figure out all the pieces of the puzzle by making use of the PHP documentation and performing a lot of small experiments to verify your understanding.

## Video

The following videos show how I completed this assignment.  I do not have much experience with PHP, which shows in the videos.  I needed to reference the manual and do a lot of experimentation and debugging to get my code working.  Watching these videos is optional -- only use them if they help your understanding.

* [Demonstration and discussion of the login assignment, part 1](https://youtu.be/F2aGHpfTTl4)
* [Demonstration and discussion of the login assignment, part 2](https://youtu.be/dZVlwo4Pwng)
* [Demonstration and discussion of the login assignment, part 3](https://youtu.be/ihll2SUWLoU)

## Submission

Send the teaching assistant an email with a link to your Cloud9 workspace. Include your name and subject line of _login_ in the email.