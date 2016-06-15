## Introduction

In this course, you will create a single Cloud9 workspace named _cse405_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating a workspace and sharing it with the teaching assistant and me.

## Instructions

1. Unless you already have one, create a free [Cloud9](http://c9.io/) account.
2. Create a Cloud9 workspace named __cse405__ using the Custom project type.  You will do all your work in this workspace for the remainder of the course.
3. Create a file named _index.html_ to serve as the home page for your site.  Include the following list in this file.
<pre>
&lt;h2>CSE 405 Assignments&lt;/h2>
&lt;ul>
&nbsp;&nbsp;&lt;li>&lt;a href="track1/">track1&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="track2/">track2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="login/">login&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="blog2/">blog&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="react/">react&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="project/">project&lt;/a>
&lt;/ul>
</pre>
This Web page file should be located directly the root folder of your cse405 workspace. The links within the web page point to folders that contain work from subsequent assignments.  
4. Share your workspace with the teaching assistant and me, so that we can evaluate your work through out the course.  The teaching assistant's Cloud9 id is _TBA_ and my id is _csusbdt_. Make sure you give us read-write privileges to your workspace.


## Apache2

In this course, we will control the Cloud9 Apache Webserver in your workspace from the terminal window.  The following command starts the server.

    apache2 -k start

Run `apache2 -h` to see more options.

Issue the following command to discover the URL of your running site.

    echo $C9_HOSTNAME

I learned how to do this by studying the configuration files under the following folder.

    /etc/apache2/

You might want to become familiar with these files to learn more about how to control the Apache Web server.

## Video

[Discussion of this assignment](https://youtu.be/iudg_ji9iwk)

## Submission

Send the teaching assistant an email with your name and a link to your workspace.  The assistant's email address is TBA.  Write _cloud9_ in the subject line of the email.
