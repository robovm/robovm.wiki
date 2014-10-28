RoboVM can target Linux (x86 32-bit and 64-bit) and the tools can be run under Linux. But please note that **it is not yet possible to produce iOS apps under Linux**. You are restricted to building Linux console executables at this time. The instructions below are for Ubuntu 14.04 and may have to be changed if you use a more recent Ubuntu version or some other Linux distribution.

Install required packages:
```
sudo apt-get install build-essential gcc-multilib g++-multilib openjdk-7-jdk
```

Download and extract the latest RoboVM release (currently 1.0.0-alpha-04):
```
wget "http://download.robovm.org/robovm-1.0.0-alpha-04.tar.gz"
tar xvfz robovm-1.0.0-alpha-04.tar.gz
```

Create a simple Hello World sample and compile it using `javac`:

```
cat << EOF > HelloWorld.java
public class HelloWorld {
    public static void main(String[] args) {
         System.out.println("Hello world!");
     }
}
EOF
mkdir classes
javac -d classes/ HelloWorld.java
```

Finally, compile the Java bytecode into native code and run the program using:
```
robovm-1.0.0-alpha-04/bin/robovm -verbose -cp classes/ -run HelloWorld
```
