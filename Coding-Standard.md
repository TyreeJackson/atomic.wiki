# Coding Guidelines
This document contains the coding standards for the AtomicStack projects. It contains both style guidelines and best practices for various middle tier and client front end code and other assets.  This document was written using the [Coding Guidelines - Mono](http://www.mono-project.com/Coding_Guidelines) as an outline.

## Style Guidelines
Please adhere to the following guidelines so that we may maintain a seamless and consistent prose throughout the code base.  Please try to follow these guidelines to ensure prettiness.

### Indentation
Use 4 space tabs for writing your code.  Since we are using 4 space tabs nesting won't be as much of a problem as if we were using 8 space tabs.  However, it is still a good idea to use short circuitting techniques to reduce nesting. 

Switch statements have the case indented one level in from the switch.

`switch (x)
{
    case 'a':
        ...
    case 'b':
        ...
}`

All code within blocks are indented one level in from its enclosing braces.

`{
    ...
}`

## Best Practices