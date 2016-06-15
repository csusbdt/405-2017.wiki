## Overview

There are two ways to build a Web page from database records: (1) incorporate information at server-side page generation time and (2) incorporate information on the client-side via Ajax retrieval.  This assignment focuses on the first way.

In this assignment, you will create a Web page that displays the number of times the page has been retrieved from the server (called page views).  You should do this using technique 1 above (incorporate data during html page generation on the server).  In the next assignment, you will accomplish the same result using technique 2 (incorporate data via Ajax retrieval after the html has been loaded by the browser).

## Instructions

In your cse405 workspace, create a folder named _track1_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _track1_.  Use this database to store a page view counter.

Create a script in _index.php_ that makes a database connection using the PHP PDO facility.  When the script runs, increment the value of a page counter in the database and then insert this number into the HTML that gets returned to the browser.

Think about the race condition that exists when 2 clients access the script at the same time.  Two instances of the script will read the counter, increment it, then write the counter back into the database. If clients 1 and 2 both read the counter before writing it, then one of the increments will be lost.  For this reason, the following algorithm will sometimes lose page views.

    Select the counter column from page_views table.
    Increment the retrieved counter value.
    Update the counter column with the new counter value.

The following alternative process will not lose any views.

    UPDATE page_views SET counter = counter + 1;
    SELECT counter FROM page_views;

Make sure you use this or other technique to avoid losing page views.

Do error checking for all interactions with the PDO classes.  Catch and handle exceptions thrown by PDO operations.  The following snippet of code shows how to do this.

~~~
<?php 
	try {
		$dbh = new PDO("mysql:host=localhost;dbname=track1", DB_USER, DB_PASSWORD);
		$dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
		$stmt = $dbh->prepare("UPDATE page_views SET counter = counter + 1");
		$stmt->execute();
		$stmt = $dbh->prepare('SELECT counter FROM page_views');
		$stmt->execute();
		$row = $stmt->fetch();
		$counter = $row["counter"];
	} catch (PDOException $e) {
		exit($e->getMessage());
	}
?>
~~~

Make sure that you have access to your browser's Javascript console while you are working on this and subsequent assignments because you will likely need to use it to debug errors.

## Video

These are old videos.  The snippet of code given above is better that what is presented in the videos.

* [Demonstration and discussion of this assignment, part 1](https://youtu.be/QIeplhjyAa4)
* [Demonstration and discussion of this assignment, part 2](https://youtu.be/AnW4B-YU3Ac)

## Submission

Send the teaching assistant an email with a link to your Cloud9 workspace. Include your name and subject line of track1 in the email.
