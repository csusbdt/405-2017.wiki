## Overview

The purpose of this assignment is to learn how to use the Javascript library developed by Facebook called [React](https://facebook.github.io/react/index.html).  

Libraries such as React, Angular and Ember are helping to push user interface code away from the server and to the client.  They are being used more frequently in industry and may be an important skill for students to have when they strike out looking for their first job.  The article [JavaScript Frameworks: The Best 10 for Modern Web Apps](http://noeticforce.com/best-Javascript-frameworks-for-single-page-modern-web-applications) presents an interesting overview of the state of Javascript libraries at this point in time.  You might want to glance at that article.  In any case, you should dig into the [React Documentation](https://facebook.github.io/react/docs/) to get a better understanding of this assignment.

In this assignment, you will convert your solution to the [[Login]] assignment into one that uses React and follows the coding patterns described in the React documentation.  The architecture is the newer approach of loading a single HTML file and then retrieving data via ajax as needed, which is technique 2 described in the [[Track 2]] assignment.  This architecture is also referred to as a _single-page Web application_.

You may want to install the [React Plugin for Chrome](http://facebook.github.io/react/blog/2015/09/02/new-react-developer-tools.html) if you use Chrome for development.  I don't know what's available for other browsers.

## Instructions

Do your work for this assignment in a folder named _react_ in your Cloud9 workspace.

Create a database named _react_ for this assignment. All access with the database should be done using PHP PDO facilities.

Interaction between React components and PHP script should be done be sending and receiving data in the form of JSON strings. Either develop your own ajax function for this purpose that relies directly on the XMLHttpRequest constructor that is built into the browser or use the ajax code provided to you in the [[Track-2]] assignment.

Re-implement your solution to the [[Login]] assignment using React.  

Your result should be a single page Web application.  The user's browser should load a file named index.html that contains all of the code needed for the application (loaded through script elements).  You can use the following for this purpose.

~~~
<html>
  <head>
    <meta charset="utf-8" />
    <title>Clickme Application Using React</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.1.0/react.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.1.0/react-dom.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
    <script src="ajax.js"></script>
  </head>
  <body>
    <div id="content"></div>
    <script type="text/babel" src="index.jsx"></script>
  </body>
</html>
~~~

The above code loads the React libraries and our ajax.js file.  After the content div, the code then loads index.jsx, which is our application logic written using React's JSX language and loaded as script type "text/babel".

When the user first loads the application, only the login form should be visible.  After logging in, the click button and logout button should be visible.  When the user clicks the logout button, the page should revert back to displaying the login form only.  All of this activity should be done using React and your ajax code; the browser should not load any other HTML file.

You can use the following code to extract the json object from the incoming HTTP message.  The second argument set to true means the json will be extracted into a PHP associative array.  If you set it to false, then the data will be extracted into a PHP object. 

~~~
$request = json_decode(file_get_contents("php://input"), true);
~~~

## Free Tutorials

The following are free interactive tutorials that I am aware of but I did not try.  You might find them useful.

* [Codeschool tutorial on React](https://www.codeschool.com/courses/powering-up-with-react/) (I believe access to the initial part of the tutorial is free and other parts requires payment.)
* [Codecademy tutorial on React, part 1](https://www.codecademy.com/learn/react-101)
* [Codecademy tutorial on React, part 2](https://www.codecademy.com/learn/react-102)

## Video

Here are the videos I recorded while working on this assignment.  These videos are optional -- it might be better for your learning if you try to solve the problem using the React documentation.

* [video 1](https://youtu.be/ZCSFel-fD-Y)
* [video 2](https://youtu.be/dyvRpKzcmfQ)
* [video 3](https://youtu.be/1JxUavosA3A)
* [video 4](https://youtu.be/qM4Tq-GRgBk)
* [video 5](https://youtu.be/J7QaWt26YAU)
* [video 6](https://youtu.be/j8B29D0jaKo)

## Submission

To complete this assignment, email the teaching assistant a link to your Cloud9 workspace.  Your code should run correctly.  Include your name and subject line of _react_ in the email.

## Notes

* My [[React Notes]]
