Resources:
* https://css-tricks.com/all-about-floats/
* https://css-tricks.com/dont-overthink-it-grids/
* https://www.freecodecamp.org/news/css-floats-explained-by-riding-an-escalator-57fa55232333/
https://learn.shayhowe.com/advanced-html-css/responsive-web-design/


# Responsive Web Design
Responsive web design is the practice of building a website suitable to work on every device and every screen size, no matter how large or small, mobile or desktop. Responsive web design is focused around providing an intuitive and gratifying experience for everyone.

## Flexible Layouts
Responsive web design is broken down into three main components, including flexible layouts, media queries, and flexible media. The first part, flexible layouts, is the practice of building the layout of a website with a flexible grid, capable of dynamically resizing to any width. Flexible grids are built using relative length units, most commonly percentages or em units. These relative lengths are then used to declare common grid property values such as width, margin, or padding.

## Mobile First
**One popular technique with using media queries is called mobile-first. The mobile-first approach includes using styles targeted at smaller viewports as the default styles for a website, then use media queries to add styles as the viewport grows.**

> The operating belief behind the mobile-first design is that a user on a mobile device, commonly using a smaller viewport, shouldn’t have to load the styles for a desktop computer only to have them overwritten with mobile styles later. Doing so is a waste of bandwidth. Bandwidth that is precious to any users looking for a snappy website.

# CSS Floats
> Floats create alternate flows. 
### Floats: Left and Right
Using floats can introduce up to two new flows: left and right.  It allows the normal flow of elements, those without a float value, to fill in the spaces around the floated elements.
## The Clear Property
There is one more wrinkle that we have not discussed yet: the clear property. “Clear” allows elements to specify where they should align in comparison to the floated elements.

# SMACSS -Scalable and Modular Architecture for CSS
What is SMACSS?
SMACSS (pronounced “smacks”) is a style guide used to examine your design process and as a way to fit those rigid frameworks into a flexible thought process. It breaks CSS into modules by categorizing CSS rules. There are five types of categories:

1. Base
2. Layout
3. Module
4. State
5. Theme

**Base rules** are the defaults. They are almost exclusively single element selectors but it could include attribute selectors, pseudo-class selectors, child selectors or sibling selectors.

**Layout rules** divide the page into sections. Layouts hold one or more modules together.

**Modules** are the reusable, modular parts of our design. They are the callouts, the sidebar sections, the product lists and so on.

**State rules** are ways to describe how our modules or layouts will look when in a particular state or on screens that are smaller or bigger.

**Theme rules** are similar to state rules in that they describe how modules or layouts might look.