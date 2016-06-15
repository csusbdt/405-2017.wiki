## Instructions

If you don't already have one, create a free account with [Codecademy](http://www.codecademy.com/).

Complete the [Codecademy PHP course](http://www.codecademy.com/tracks/php).

## Submission

After you complete the PHP course, email the teaching assistant a link to your Codecademy profile. For full credit on this assignment, your profile should show PHP as a completed skill.

The Codecademy lessons are known to have occasional mistakes.  If you suspect a mistake in a particular lesson, you can check the forum comments for discussion and resolution.

## Variable scope in PHP

When coming from a C++ background, I feel it is important to understand the scoping rules of PHP.  In particular, if you want a function to have access to a global variable, you need to declare that variable inside the function with the keyword _global_.  See [Variable scope](http://php.net/manual/en/language.variables.scope.php) for more information.  

Some predefined global variables are considered _superglobals_, which means they can be accessed inside functions without declaring them as global.  Examples of important superglobals include __$_SESSION__, __$_POST__ and __$_GET__.
