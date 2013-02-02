Bro (Swedish for bridge, pronounced broo) is a RoboVM specific API that enables Java code to call directly into native code without using JNI. It has been inspired by [JNA](https://github.com/twall/jna), [BridJ](http://code.google.com/p/bridj/) and [.NET's P/Invoke](http://en.wikipedia.org/wiki/Platform_Invocation_Services). 

Let's introduce bro with the most simple example possible:
```java
import org.robovm.rt.bro.*;

@Library("c")
public class Abs {
    static {
        Bro.bind();
    }
    @Bridge private static native int abs(int i);
    public static void main(String[] args) {
        System.out.println(abs(-100));
    }
}
```

This example binds the `Abs.abs()` method to the [`abs()`](http://pubs.opengroup.org/onlinepubs/009695399/functions/abs.html) function in the `libc` system library. The `@Library` class annotation specifies which dynamic library bro should use to bind the `@Bridge` annotated methods in the class to (bro will prepend `lib` and append `.so` to the specified library name when searching for a matching library). The call to `Bro.bind()` in the static initializer binds the `@Bridge` methods when the `Abs` class is loaded. During binding bro will use [`dlopen`](http://pubs.opengroup.org/onlinepubs/009695399/functions/dlopen.html) and [`dlsym`](http://pubs.opengroup.org/onlinepubs/009695399/functions/dlsym.html) to resolve the `@Bridge` annotated methods. If the `@Bridge` annotation doesn't specify the symbol to bind to the method name will be used.

## Mapping of primitive types

Native integer types (`char`, `int32_t`, `float`) are mapped to Java integer types of the same size:

| Java | Bits | Example C type (depends on compiler and platform) |
|:-------|---:|:----|
| byte   |  8 | char, uint8_t
| short  | 16 | short
| char   | 16 | uint16_t
| int    | 32 | int, int32_t
| long   | 64 | long long, int64_t

Note that unsigned types (e.g. `uint32_t`) are mapped to the signed Java type of the same size.

Native `float` maps to Java's `float` and `double` maps to Java's `double`.

