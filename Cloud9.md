## Introduction

In this course, you will create a single Cloud9 workspace named _cse405_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating a workspace and sharing it with the teaching assistant and me.

## Instructions

Your instructor will use your email to send you an invitation to join the _csusb_ team on Cloud9.  When you receive this email, follow the link to create a free [Cloud9](http://c9.io/) account (if you don't already have one).  Then do the following.

* Create a new workspace within the _csusb_ team with these options:
   * Workspace name: cse405
   * Template: Blank
   * Access: Public
* Open the new workspace you created
* Click _Share_ in the top right corner.
* Under the _Invite People_ box, invite _thakshak_ and _csusbdt_ with _RW_ access.

You will do all your work in this workspace for the remainder of the course.

Create a file named _index.html_ in the workspace.  Add some HTML content to the file. Make sure you save the file when you are done.

In the bottom pane of the Cloud9 window, open a terminal window if one is not already open.  Issue the following command to start the Apache2 webserver.

~~~
apache2 -k start
~~~

In the terminal window, enter the following command to find out the URL of your website.

~~~
echo $C9_HOSTNAME
~~~

Copy the url and use in a new browser tab to visit your website.  Verify that you can view the Web page you created (index.html).

## Submission

Send the lab instructor an email with a link to your workspace.   Include your name in the email and the text _Cloud9 Assignment_ in the subject line your email.

## Video

[Discussion of this assignment](https://youtu.be/iudg_ji9iwk)  Note: I created this video before Cloud9 had teams.  For this reason, this video does not show the csusb Cloud9 team under which you should have your workspace.
