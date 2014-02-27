Instead of being a straight port we will try to Javafy the Cocoa and CocoaTouch APIs when creating these bindings. 

# Naming of properties
We follow the Java beans property naming conventions. The getter has the prefix "is" if it returns a boolean or "get" for other return types. The setter has the prefix "set".

# Global value naming

# Global value, constants and function placement*
In Objective-C these are all available in the "global" namespace. In Java we have to assign them to a class. If the value, constant or function is documented in along with a particular class we should opt for that class. If it is defined in e.g. `NSDate.h`, it should be added to the `NSDate` class. Otherwise we have to make a decision on the most appropriate class. As a last resort it can be placed in the framework class, e.g. `Foundation` for the Foundation framework.

# Methods

## Method naming
The names of Objective-C selectors can be very long and we need to shorten them. The general rule is to keep everything up to any "With", "For", "To" and similar. Method names should also start with a verb if possible. Examples:

```
writeToFile:atomically: => write(...)
```

## Init methods and factory methods
It seems to be common in Apple's APIs to have factory-like class methods corresponding to each `init...` method, e.g.:

```
+ (instancetype)arrayWithArray:(NSArray *)anArray
- (instancetype)initWithArray:(NSArray *)anArray
```

We should opt for the `init...` methods and convert into Java constructors.

In some cases we should however use the factory methods if the method can fail with a `null` result. E.g.:

```
+ (id)arrayWithContentsOfFile:(NSString *)aPath
```

# Types

## Generic collection classes

## Use String rather than NSString
We return `java.lang.String` instead of `NSString` in most places. The exception is `` Use String for global values except for values which are commonly used as keys or values in dictionaries.