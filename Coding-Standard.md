# Coding Guidelines
This document contains the coding standards for the AtomicStack projects. It contains both style guidelines and best practices for various middle tier and client front end code and other assets.  This document was written using the [Coding Guidelines - Mono](http://www.mono-project.com/Coding_Guidelines) as an outline.

## Style Guidelines (c#)
Please adhere to the following guidelines so that we may maintain a seamless and consistent prose throughout the code base.  Please try to follow these guidelines to ensure prettiness.

### Indentation
Use 4 space tabs for writing your code.  Since we are using 4 space tabs nesting won't be as much of a problem as if we were using 8 space tabs.  However, it is still a good idea to use short circuitting techniques to reduce nesting. 

Switch statements have the case indented one level in from the switch.

```csharp
switch (x)
{
    case 'a':
        // do something
    case 'b':
        // do some other thing
}
```

All code within blocks are indented one level in from its enclosing braces.

```csharp
{
    // do something
}
```

### Tab Stops

Declaration statements that are grouped together should have the variable names lined up to the same tab-stop.
Assignment statements grouped together should have the assignment operator (= sign) lined up to the same tab-stop.  These guidelines are compounded when assignments are performed in declaration statements.  For example:

```csharp
int                 someIntegerValue        = 0;
SomeDefinedType     someDefinedTypeInstance = new SomeDefinedType();
string              someStringValue         = String.Empty;
```

## Best Practices