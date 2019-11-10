#Pair Programming
### 6 Reasons for Pair Programming
Why?
Developers explain out loud what the code should do, listen to others’ guidance, read code that others have written, and write code themselves.
1. Code more efficiently with two pairs of eyes instead of one.
2. Collaborate and stay on track to get work completed.
3. There ability to learn from others and pick up different techniques.
4. Improve much needed social skills.
5. Help prepare for job interviews where pair programming is often apart of the process.
6. It prepares us for what a typical work environment will be like.



# jQuery
jQuery doesn't do anything you cannot achieve with pure JavaScript.
It is just a JavaScript file but estimates show it has been used on over a
quarter of the sites on the web, because it makes coding simpler.

In order to use jQuery, the first thing you need to do is include the jQuery script in your page. **It is included before the closing </body> tag before any scripts that may depend on it.**

Rather than learn a new way to select elements, jQuery uses a language that is already familiar to front-end web developers: CSS selectors. They:
• Are much faster at selecting elements
• Can be a lot more accurate about which elements to select
• Often require a lot less code than older DOM methods
• Are already used by most front-end developers jQuery even adds some extra CSS-style selectors which offer additional functionality

> jQuery's motto is "Write less, do more," because it allows you to achieve the same goals but in fewer lines of code than you would need to write with plain JavaScript.

### Event Methods

PROPERTY
type
which
data
target
pageX
pageY
timeStamp
DESCRIPTION
Type of event, (e.g., click, mouseover)
Button or key that was pressed
An object literal containing extra information
passed to the function when the event fi res
(See right-hand page for an example)
DOM element that initiated the event
Mouse position from left edge of viewport
Mouse position from top of viewport
Number of milliseconds from Jan 1st, 1970,
to when the event was triggered (this is known
as Unix Time). Does not work in Firefox.
METHOD DESCRIPTION
• preventDefault() Prevents the default (e.g., submitting a form)
• stopPropagation() Stops the event bubbling up to ancestors