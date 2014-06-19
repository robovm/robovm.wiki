RoboVM can target Linux (x86 32-bit) and the tools can be run under Linux. But please note that **it is not yet possible to produce iOS apps under Linux**. You are restricted to building Linux console executables at this time. The instructions below are for Ubuntu 12.04 and may have to be changed if you use a more recent Ubuntu version or some other Linux distribution.

Install required packages:
```
sudo apt-get install build-essential g++-multilib openjdk-7-jdk
```

Download an ICU data file and place it in /usr/share/icu:
```
sudo mkdir -p /usr/share/icu
sudo sh -c 'curl "http://download.robovm.org/icudt48l.dat" > /usr/share/icu/icudt48l.dat'
```

Download and extract the latest RoboVM release (currently 0.0.13):
```
wget "http://download.robovm.org/robovm-0.0.13.tar.gz"
tar xvfz robovm-0.0.13.tar.gz
```

Compile a simple Hello World sample and compile it using `javac`:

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
robovm-0.0.13/bin/robovm -verbose -cp classes/ -run HelloWorld
```
