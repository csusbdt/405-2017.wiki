## Overview

The purpose of this assignment is to strengthen your understanding of user authentication, authorization and database interaction.  

In this assignment, you will create a system that allows users to publish a very simple blog.  The architecture to use is based on the old fashioned approach of embedding data from the database in the Web pages at HTML generation time on the server, which is technique 1 described in the [[Track1]] assignment.

## Instructions

Create a simple blog system that provides one blog page for each user to edit.  The application allows authenticated users to edit the text in the page assigned to them but can only view the text in pages assigned to other users.  Unauthenticated users should be able to view all blog pages.

The application should have the following PHP scripts:

file | purpose
-----|--------
index.php | Renders the home page, which contains a list of links to all the user blog pages.  When the user is logged in, the page includes a logout button.  When the user is logged out, the page includes a login form.
viewblog.php | Displays the blog text for the user specified in a URL as follows: `viewblog.php?u=username`, where _username_ is the username of the owner of the blog text.  For example, for a user to view the blog of Alice, the url would be `viewblog.php?u=alice`.
editblog.php | Let's a logged in user edit the blog text assigned to them.
saveblog.php | Receives the blog text sent by HTML form submission.


* The home page, `index.php`, which contains a list of links to all the user blog pages.  When the user is logged in, the page includes a logout button.  When the user is not logged in, the page includes a login form.
* The view blog page, `viewblog.php`, which displays the blog text for the user specified in a URL as follows: `viewblog.php?u=username`, where _username_ is the username of the owner of the blog text.  For example, for a user to view the blog of Alice, the url would be `viewblog.php?u=alice`.
* The edit blog page, `editblog.php`, which lets a logged in user edit the blog text assigned to them.

Put all of your work for this assignment in a folder named _blog_ and a database also named _blog_.

Use the PDO classes to interact with the database.  Use __PDO::prepare()__ to escape special characters to be inserted into the database.  Check that users can submit text with apostrophes(') and less than symbols (<).

## Hint

The modify the blog text of a user, you will need to use an SQL UPDATE comment.  You will need to use the bindParam function of the PDO prepared statement class to get this to work.  The following shows how to do this.

~~~
$stmt = $dbh->prepare("UPDATE users SET blogtext = :blogtext WHERE username = :username");
$stmt->bindParam(':blogtext', $blogtext);
$stmt->bindParam(':username', $_SESSION['username']);
$stmt->execute();
~~~

## Video

These videos are optional -- only use as needed.  These are recordings of me solving this problem.  As you can see, I am not completely familiar with PHP or with MySQL so I need to access the documentation a lot, experiment a lot and debug a lot.  This is something you also need to do to develop mastery of software application development.  Perhaps you can develop an approach to learn more deeply and efficiently than me.  I hope you do.

* [Demonstration and discussion of this assignment, part 1](https://youtu.be/9Dm0ES94nc0)
* [Demonstration and discussion of this assignment, part 2](https://youtu.be/H5M-jEVuLuQ)

## Submission

Send the teaching assistant an email with a link to your Cloud9 workspace. Include your name and subject line of _blog_ in the email.
