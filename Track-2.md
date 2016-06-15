## Overview

There are two ways to build a Web page from database records: (1) incorporate information at server-side page generation time and (2) incorporate information on the client-side via Ajax retrieval when the Web page is loaded. This assignment focuses on the second way.

Like the previous assignment, you will create a Web page that displays the number of times the page has been retrieved from the server (called page views).  However, unlike the previous assignment, retrieve the page view counter using Ajax and incorporate it into the Web page when the page loads.

## Instructions

In your cse405 workspace, create a folder named _track2_. Place all the work you do for this assignment in this folder.

In your workspace, create a new MySQL database named _track2_.  Use this database to store a page view counter.

Create a file _index.html_ that contains the HTML the browser retrieves form the server.  Create a script in _page_views.php_ that makes a database connection using the PHP PDO facility.  When the script runs, increment the value of a page counter in the database and then return the number to the Javascript running in the browser.

Format the response from the server so that it is a JSON object.  One way to do this is as follows.  Assume that the variable __$counter__ contains the page view count of 39.

~~~
$responseObject = array(counter => $counter);
$jsonString = json_encode($responseObject);
print($jsonString);
~~~

The expression <code>array(counter => $counter)</code> constructs an associative array with a single key named "counter" associated with the value _39_.  Associative arrays in PHP are similar to objects in Javascript.

The expression <code>json_encode($responseObject)</code> generates the string _{ "counter": 39 }_, which looks like the declaration of a Javascript object.  This string is the JSON representation of the array referred to by <code>$responseObject</code>.

The expression <code>print($jsonString)</code> writes the JSON string into the body of the HTTP response message to be returned to the browser.  The browser will construct a Javascript object from the JSON string.

For the ajax request, use the browser's _XMLHttpRequest_ constructor to communicate with the PHP script running on the server side.  Do not use a library such as jQuery to do the ajax request; in this course we will focus on learning the browser's built-in mechanism to do ajax.

Use the browser's _JSON.parse_ function to parse the response into a Javascript object.  The following code accomplishes this and can be used through out the remainder of the course for all ajax requests.

~~~
// The following ajax function assumes that all data sent and received is in
// the form of a json encoded object sent using an http POST.
function ajax(url, requestObject, responseHandler) {
    var httpRequest = new XMLHttpRequest();
    if (!httpRequest) {
        alert('Browser not supported.');
        return;
    }
    httpRequest.onreadystatechange = function() {
        var responseObject;
        if (httpRequest.readyState === XMLHttpRequest.DONE) {
            if (httpRequest.status === 200) {
                if (httpRequest.responseText.trim().length === 0) {
                    responseHandler({});
                    return;
                }
                try {
                    responseObject = JSON.parse(httpRequest.responseText);
                } catch(e) {
                    responseHandler({ 
                        result: 'error', 
                        msg: 'JSON.parse exception.\n' + httpRequest.responseText
                    });
                }
                responseHandler(responseObject);
            } else {
                responseHandler({ result: 'error', msg: 'Ajax error, status: ' + this.status});
            }
        }
    };
    httpRequest.open('POST', url);
    httpRequest.setRequestHeader("Content-type", "application/json");
    httpRequest.send(JSON.stringify(requestObject));
}
~~~

Place this code in a file named _ajax.js_ and include it in your html file with the following.

~~~
<script src="ajax.js"></script>
~~~

With the ajax function defined above, you can do something like the following to retrieve the page counter and insert it into the Web page.

~~~
<p>
Page Views: <span id="page_views"></span>
</p>

<script>
ajax('page_views.php', null, function(responseObject) {
	document.getElementById('page_views').innerHTML = responseObject.counter;
});
</script>
~~~ 

## Video

The following video is old and does not correspond exactly to the code given above.  Use the code given above or develop your own code that relies directly on XMLHttpRequest.

[Demonstration and discussion of this assignment](https://youtu.be/3EfaUcfKLfY)

## Submission

Send the teaching assistant an email with a link to your Cloud9 workspace. Include your name and subject line of track2 in the email.
