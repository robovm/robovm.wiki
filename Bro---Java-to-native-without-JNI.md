Bro (Swedish for bridge, pronounced broo) is a RoboVM specific API that enables Java code to call directly into native code without using JNI. It has been inspired by [JNA](https://github.com/twall/jna), [BridJ](http://code.google.com/p/bridj/) and [.NET's P/Invoke](http://en.wikipedia.org/wiki/Platform_Invocation_Services). 

Let's introduce bro with the most simple example possible:
```java
import org.robovm.rt.bro.*;
import org.robovm.rt.bro.annotation.*;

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

This example binds the `Abs.abs()` method to the [`abs(int)`](http://pubs.opengroup.org/onlinepubs/009695399/functions/abs.html) function in the `libc` system library. The `@Library` class annotation specifies which dynamic library bro should use to bind the `@Bridge` annotated methods in the class to (bro will prepend `lib` and append `.so` to the specified library name when searching for a matching library). The call to `Bro.bind()` in the static initializer binds the `@Bridge` methods when the `Abs` class is loaded. During binding bro will use [`dlopen`](http://pubs.opengroup.org/onlinepubs/009695399/functions/dlopen.html) and [`dlsym`](http://pubs.opengroup.org/onlinepubs/009695399/functions/dlsym.html) to resolve the `@Bridge` annotated methods. If the `@Bridge` annotation doesn't specify the symbol to bind to the method name will be used.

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

Native `float` maps to Java's `float` and native `double` maps to Java's `double`.

## Pointers

The simplest way to map a pointer is either pass it in a Java `int` (assumes 32-bit pointers) or as a Java `long` annotated with `@Pointer`. The bro compiler will handle the 64-bit to 32-bit conversions if the target architecture uses 32-bit pointers. Here's an example that calls [`getenv(char*)`](http://pubs.opengroup.org/onlinepubs/009696799/functions/getenv.html) to get the value of the `HOME` environment variable:
```java
import org.robovm.rt.*;
import org.robovm.rt.bro.*;
import org.robovm.rt.bro.annotation.*;

@Library("c")
public class Getenv1 {
    static {
        Bro.bind();
    }
    @Bridge private static native @Pointer long getenv(@Pointer long name);
    public static void main(String[] args) {
        long name = VM.getStringUTFChars("HOME");
        long value = getenv(name);
        System.out.println(VM.newStringUTF(value));
    }
}
```
This example uses the `org.robovm.rt.VM` class to convert zero-terminated C strings into Java `String` objects. bro provides special pointer classes for each of the Java primitive types which we can use to make this example look nicer:
```java
import org.robovm.rt.bro.*;
import org.robovm.rt.bro.annotation.*;
import org.robovm.rt.bro.ptr.*;

@Library("c")
public class Getenv2 {
    static {
        Bro.bind();
    }
    @Bridge private static native BytePtr getenv(BytePtr name);
    public static void main(String[] args) {
        System.out.println(getenv(BytePtr.toBytePtrAsciiZ("HOME")).toStringAsciiZ());
    }
}
```

## Structs

```java
import org.robovm.rt.bro.*;
import org.robovm.rt.bro.annotation.*;
import org.robovm.rt.bro.ptr.*;

@Library("c")
public class Gettimeofday {

    public static final class Timeval extends Struct<Timeval> {
        @StructMember(0)
        public native int tv_sec();
        @StructMember(0)
        public native Timeval tv_sec(int i);
        @StructMember(1)
        public native int tv_usec();
        @StructMember(1)
        public native Timeval tv_usec(int i);
    }
    
    static {
        Bro.bind();
    }
    @Bridge private static native int gettimeofday(@ByRef Timeval tp, VoidPtr tzp);
    public static void main(String[] args) {
        Timeval t = new Timeval();
        gettimeofday(t, null);
        System.out.format("Seconds since epoch: %d\n", t.tv_sec());
    }
}
```

## Native heap

## Arrays

## Callbacks

## Enums

## Bit fields

## Mapping custom types
