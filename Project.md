## Overview

In this assignment you will use React to rebuild the Web application of the [[Blog]] assignment.  The purpose is to develop your understanding of React and single-page Web application development in general.  There is no video that you can follow so this assignment will be more challenging than the others.

## Instructions

Create a blogging system that has the following characteristics.

* When first loaded, the application shows a list of blogs and a login form (or logout button is the user is already logged in).
* To view a blog, the user clicks on an item in the blog list.
* If the user owns the blog she is viewing, then she can edit the blog text.
* Each authenticated user can edit a single block of blog text associated with their account.
* In all application states the interface includes either a logout button or a login form according to whether the user is logged in or not.

Use a textarea element when allowing the user to edit their blog text.  This enables multiple lines to be entered.  When editing existing text, the editable textarea element should be initially filled in with the existing blog text to allow the user to make changes to the existing text.

To make this project simple, pre-populate the database with at least 3 users.  You don't need to create the functionality whereby user accounts are created.  However, you need to build your system to handle any number of user accounts, not just 3.

Make sure the design of your system is consistent with React patterns.  To do this, study [Thinking in React](http://facebook.github.io/react/docs/thinking-in-react.html) as well as other React documentation.  Do not mix React patterns with non-React patterns.  I designed the [[React]] assignment and videos to prepare you to complete this last assignment on your own.

After loading the index.html file, all interaction with the server should be done through Ajax.  All data should be transported in the form of JSON strings, from client to server and server to client.  You can use the ajax.js script for this purpose.

Use PHP PDOs in your solution for all interactions with the database.

Put all of your work in a folder named _project_.  Create a database named _project_ for this assignment.

This is a challenging assignment so give yourself a lot of time for research and development.

## Submission

For your learning, it is important that you do the work on this assignment by yourself.  To make sure that you do not copy the work of others, I will not accept email submissions of this assignment.  Instead, you need to see me in my office to submit this assignment.  I will ask you questions to verify that you understand what you are submitting and that you did the work on your own.

To submit this assignment, email me a link to your workspace and make an appointment to meet me on a specific time and day or stop by my office at anytime.  My email address is dturner@csusb.edu.

There is no partial credit available for this assignment.

## Notes

[This discussion on React's onClick attribute](http://stackoverflow.com/questions/28511207/react-js-onclick-event-handler) might be useful.

[Video demonstration on how to generate a list of items with click handlers with React](https://youtu.be/sIBq0wKyv1Y)
