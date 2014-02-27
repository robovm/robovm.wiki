Instead of being a straight port we will try to Javafy the Cocoa and CocoaTouch APIs when creating these bindings. 

*Naming of properties*
We follow the Java beans property naming conventions. The getter has the prefix "is" if it returns a boolean or "get" for other return types. The setter has the prefix "set".

*Method naming*
The names of Objective-C selectors can be very long. W

It seems to be common in Apple's APIs to have class methods corresponding to each `init...` method, e.g.:

```
+ (instancetype)arrayWithArray:(NSArray *)anArray
- (instancetype)initWithArray:(NSArray *)anArray
+ (id)arrayWithContentsOfFile:(NSString *)aPath
- (id)initWithContentsOfFile:(NSString *)aPath
```

We should opt for the `init...` methods and convert into Java constructors when possible.

Factory-like methods such as 

Return String instead of NSString. Use String for global values except for values which are commonly used as keys or values in dictionaries.