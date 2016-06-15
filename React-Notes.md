## Overview

I have just started to learn [React](https://facebook.github.io/react/), which is an open source Javascript library maintained by Facebook.  I created this page to record the first steps I took to start learning React.  Many of the tools that I experimented with in these notes are not useful for doing the assignments in this course but they are useful for developing in a local environment (your laptop for instance) and for producing a release build of your Web application.

## Setup

I installed MAMP on my MacBook to do the exercises in this page.  For Windows, you can use WAMP and for Linux you can use LAMP.  These are all bundled distributions of Apache Web server, MySQL database and PHP.

## Experiment

I studied the README.md file from [the React project on Github](https://github.com/facebook/react) and other sources and created the following code.  I placed this in _index.html_ and reloaded my browser window to see the changes.

~~~~
<script src="https://fb.me/react-0.14.3.js"></script>
<script src="https://fb.me/react-dom-0.14.3.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
  
<div id="container" />

<script type="text/babel">
var HelloMessage = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

ReactDOM.render(
  <HelloMessage name="John" />,
  document.getElementById('container')
);
</script>
~~~~

## Devtools

I installed [React devtools](http://facebook.github.io/react/blog/2015/09/02/new-react-developer-tools.html) for Chrome.

While viewing index.html, I opened the Dev Tools window.  I noticed a _React_ tab, which I selected.  In the rightmost panel, I noticed the line that said _$r in the console window_, so I submitted the following in the console window to see what would happen.

    console.log($r);

This displayed the constructor used to create the React class _HelloMessage_, which my code defines. 

I added the name _window_ to the watch panel and expanded it to see the names in the global namespace.  I noticed two names that were in boldface font: __React__ and __ReactDOM__.  I assume that the React library added these.

## Reading

I started reading through the [Top-Level API](https://facebook.github.io/react/docs/top-level-api.html) in the Reference section of the React documentation.

## JSX to Javascript

To better understand the _hello_ example above, I replaced the JSX expressions with pure Javascript and I added a lot of comments.  To help with this, I read [JSX in Depth](https://facebook.github.io/react/docs/jsx-in-depth.html) in the Guides section of the React documentation.  The result was as follows.

~~~~
<script src="https://fb.me/react-0.14.3.js"></script>
<script src="https://fb.me/react-dom-0.14.3.js"></script>

<div id="container" />

<script type="text/javascript">
// Create a React class that encapsulates a 'name' property and
// renders to a div with a greeting to a person with the name.
// Creation of a React class requires an object that specifies how
// to render instances of the class.
var spec = {
        render: function() {
                var divAttributes = null;
                var divContents = 'Hello ' + this.props.name;
                return React.createElement(
                        'div',
                        divAttributes,
                        divContents
                );
        }
};
var HelloClass = React.createClass(spec);
   
// Create a React element from the hello class.
// Use a properties object to specify the name.
var props = { name: 'John' };
var helloElement = React.createElement(
        HelloClass, 
        props
);
 
// Render the hello element into the DOM.
// To do this, we need to specify an existing HTML element 
// in the DOM that will serve as a container for the element.
var container = document.getElementById('container');
ReactDOM.render(
        helloElement,
        container
);

</script>
~~~~

I changed the type attribute in the script tag from _text/babel_ to _text/javascript_ because there was no more JSX to process. I also omitted the script element that loads the babel library because it was no longer needed.

## Javascript to JSX

After converting the JSX hello code to a pure Javascript implementation, I then went backwards to JSX to see what I would come up with.  I was particularly interested in seeing how my comments would read.  The following was the result.

~~~~
<script src="https://fb.me/react-0.14.3.js"></script>
<script src="https://fb.me/react-dom-0.14.3.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>

<div id="container" />

<script type="text/babel">
// Create a React class that encapsulates a 'name' property and
// renders to a div with a greeting to a person with the name.
// Creation of a React class requires an object that specifies how
// to render instances of the class.
var spec = {
        render: function() {
                return <div>Hello, { this.props.name }</div>;
        }
};
var HelloClass = React.createClass(spec);

// Create a React element from the hello class.
// Use a properties object to specify the name.
var props = { name: 'John' };
var helloElement = <HelloClass name="John" />;

// Render the hello element into the DOM.
// Specify an existing HTML element in the DOM that will
// serve as a container for the element.
var container = document.getElementById('container');
ReactDOM.render(
        helloElement,
        container
);

</script>
~~~~

IMPORTANT: I read that _JSX expressions always evaluate to React elements_, which made sense to me after going through the above exercises.

## Case Sensitivity

I read that React classes need to start with an uppercase letter.  To see this, I changed _HelloClass_ to _helloClass_ in the 2 places where the name appears in the previous code and then observed the resulting problems.

## Spread Attributes Feature
 
To test the spread attributes feature discussed in the documentation, I replaced `name="John"` with `{...props}` to get the following.

~~~~
var props = { name: 'John' };
var helloElement = <HelloClass {...props} />;
~~~~

I think this is useful when you need to create a number of different React elements with similar properties.  You can use the spread operator to copy the properties to the element and then override any number of them.  The syntax for overriding is illustrated below.

~~~~
var props = { name: 'John' };
var helloJohn = <HelloClass {...props} />;
var helloMary = <HelloClass {...props} name={'Mary'} />;
~~~~

## Browserify

NOTE: I did not test building a React application.  I think it is straightforward; just look at the [Getting Started](https://facebook.github.io/react/docs/getting-started.html) for the npm commands needed.

Browserify and the other tools I describe in this section are useful for bundling dependencies into a single file, enabling code to load modules by calling _require_, and automating tasks needed during testing and development.

I went back to the [Getting Started](http://facebook.github.io/react/docs/getting-started.html) page in the React documentation.  I read through [Browserify](http://browserify.org/), the [Browserify Handbook](https://github.com/substack/browserify-handbook) and started reading about [Task automation using npm](http://substack.net/task_automation_with_npm_run). I decided to install and experiment with Browserify.

In my environment, I needed to use _sudo_ to install browserify as a global Nodejs module.

    sudo npm install -g browserify

I followed the example provided to _bundle up your first module_.

I created a directory to do the example.

    mkdir example
    cd example

Because the example requires the _uniq_ module, I used npm to retrieve it.

    npm install uniq

I installed [watchify](https://www.npmjs.com/package/watchify).

    sudo npm install -g watchify

NOTE: I don't think you can use watchify in Cloud9; I tested this in a local development environment.

I then generated a package.json file, choosing all the defaults.

    npm init

I modified the _scripts_ section of package.json as follows.

~~~~
  "scripts": {
    "build": "browserify main.js -o bundle.js",
    "watch": "watchify main.js -o bundle.js --debug --verbose"
  },
~~~~

I tested generation of bundle.js with the following.

    npm run build

I tested watchify with the following.

    npm run watch

I read about _exorcist_ and decided it was useful, so I installed it.

    sudo npm install -g exorcist

Then I modified _package.json_ to make use of it; I changed the _build_ script as follows.

    "build": "browserify main.js --debug | exorcist bundle.js.map > bundle.js"

Exorcist in the above command removes the file _bundle.js.map_ from the output of browserify.  The redirection operator '>' channels the output into the file _bundle.js_.  This is useful for doing a release build of the application; during development you should keep _bundle.js.map_ in _bundle.js_.

## Thinking In React

I read [Thinking in React](http://facebook.github.io/react/docs/thinking-in-react.html) from the React documentation.  This was an excellent read that really wrapped it up for me.  I would like to experiment with the example they provided (a searchable product list).  I may get to this in a video.  Also, I watched a video and read a little bit about the Flux architecture.  To better understand the Flux architecture, I think it might make a good exercise to reorganize the searchable product list app so that it follows the Flux architecture.