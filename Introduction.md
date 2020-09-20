## A note on time commitment

When `hid4java` was first created it was because I was working on a project that required a multi-platform USB HID library. That project
was mothballed in 2017 leaving `hid4java` on the back burner of my activities. This is a shame because it was originally intended to be
a general purpose library to help other developers access HID devices through an easy to use API in Java. 

Seeing that the project remains in use by developers all over the world I have decided to continue maintaining `hid4java` as a hobby and
will be dedicating roughly an evening a week (probably a Wednesday in the GMT timezone) to keeping on top of issues and releases.

I'd really appreciate it if other developers with more experience of USB than myself can help out with pull requests or perhaps testing
agains a range of devices on operating systems that I don't have easy access to. 

## Telegram group

If you want to discuss `hid4java` in general please use [the Telegram chat](https://t.me/joinchat/CtU4ZBltWCAFBAjwM5KLLw). I can't guarantee
an instant response but I'm usually active on Telegram during office hours in the GMT timezone.

# Summary 

The `hid4java` project supports USB HID devices through a common API which is provided here under the MIT license.
The API is very simple but provides great flexibility such as support for feature reports and blocking reads with
timeouts. Attach/detach events are provided to allow applications to respond instantly to device availability.

The wiki provides a [guide to building the project](https://github.com/gary-rowe/hid4java/wiki/How-to-build-the-project).

# Technologies

* [hidapi](https://github.com/libusb/hidapi) - Native USB HID library for multiple platforms
* [JNA](https://github.com/twall/jna) - to remove the need for Java Native Interface (JNI) and greatly simplify the project
* [dockcross](https://github.com/dockcross/dockcross) - Cross-compilation environments for multiple platforms to create hidapi libraries
* Java 7+ - to remove dependencies on JVMs that have reached end of life

# Maven dependency

```xml

<dependencies>

  <!-- hid4java for cross-platform HID USB -->
  <dependency>
    <groupId>org.hid4java</groupId>
    <artifactId>hid4java</artifactId>
    <version>0.6.0</version>
  </dependency>

</dependencies>

```

# Gradle dependency

```gradle

repositories {
    mavenCentral()
}

dependencies {
    implementation('org.hid4java:hid4java')
}

```

# Code example

Taken from [UsbHidDeviceExample](https://github.com/gary-rowe/hid4java/blob/develop/src/test/java/org/hid4java/UsbHidDeviceExample.java) which
provides more details. See later for how to run it from the command line.

```java
// Get HID services
hidServices = HidManager.getHidServices();
hidServices.addHidServicesListener(this);

// Provide a list of attached devices
for (HidDevice hidDevice : hidServices.getAttachedHidDevices()) {
  System.out.println(hidDevice);
}

// Open a Satoshi Labs Trezor device by Vendor ID and Product ID with wildcard serial number
HidDevice trezor = hidServices.getHidDevice(0x534c, 0x01, null);

// Send the Initialise message
byte[] message = new byte[64];
message[0] = 0x3f;
message[1] = 0x23;
message[2] = 0x23;

int val = trezor.write(message, 64, (byte) 0);
if (val != -1) {
  System.out.println("> [" + val + "]");
} else {
  System.err.println(trezor.getLastErrorMessage());
}

// Clean shutdown
hidServices.shutdown();
    
```
 
# Getting started

If you're unfamiliar with Maven and git the wiki provides [an easy guide to creating a development environment](https://github.com/gary-rowe/hid4java/wiki/How-to-build-the-project).

The project uses the standard Maven build process and can be used without having external hardware attached. Just do the usual

```
cd <workspace>
git clone https://github.com/gary-rowe/hid4java.git
cd hid4java
mvn clean install
```

and you're good to go. 

## Testing device enumeration

If you're in an IDE then you can use `src/test/java/org/hid4java/examples/UsbHidEnumerationExample`) to verify correct operation. From the command line:

```
mvn clean test exec:java -Dexec.classpathScope="test" -Dexec.mainClass="org.hid4java.examples.UsbHidEnumerationExample"
```

Use CTRL+C to quit the example or wait 30s.

## Testing data operation with a Trezor device

If you're in an IDE then you can use `src/test/java/org/hid4java/UsbHidDeviceExample`) to verify correct operation. From the command line:

```
mvn clean test exec:java -Dexec.classpathScope="test" -Dexec.mainClass="org.hid4java.examples.UsbHidDeviceExample"
```
If you have a Trezor device attached you'll see a "Features" message appear as a big block of hex otherwise it will be
just a simple enumeration of attached USB devices. You can plug various devices in and out to see messages.

Use CTRL+C to quit the example or wait 30s.

# Frequently asked questions (FAQ)

## What platforms do you support?

If you have a native version of `hidapi` for your platform then you'll be able to support it. 

Here is the current list of platform names with compiled binaries:

* darwin - OS X 64-bit
* linux-aarch64 - Linux ARMv8 64-bit
* linux-amd64 - Linux AMD 64-bit
* linux-arm - Linux ARMv7 hard float 32-bit
* linux-armel - Linux ARMv6 EABI 32-bit
* linux-x86 - Linux x86 32-bit
* linux-x86-64 - Linux x86 64-bit
* win32-x86 - Windows 32-bit
* win32-x86-64 - Windows 64-bit

## What about Android?

In the early days of the project there was some provision for Android but improvements to the accessibility
of USB to the devices by the operating system have meant there is no real need for this library there.

Here is [a USB HID driver](https://github.com/pazaan/600SeriesAndroidUploader/blob/master/app/src/main/java/info/nightscout/android/USB/UsbHidDriver.java) 
provided by @Chakib-Temal with some discussion in [issue #83](https://github.com/gary-rowe/hid4java/issues/83#)

## Why not just use usb4java?

The [usb4java](http://usb4java.org/) project, while superb, does not support HID devices on OS X 
and apparently there are no plans to introduce HID support anytime soon.
 
You will find that trying to claim the USB device on OS X will fail with permissions problems. If
you apply a workaround (such as adding a kernel extension) then it will still fall over just a
little later in the process. The bottom line is that you *must* use hidapi to communicate with HID
devices on OS X.

## Is the latest code in Maven Central?

Yes but not the older versions at present. If you need to use the older code for some
reason, you'll need to add this to your project's `pom.xml`.

```xml
<repositories>

  <repository>
    <id>mbhd-maven-release</id>
    <url>https://raw.github.com/bitcoin-solutions/mbhd-maven/master/releases</url>
    <releases/>
  </repository>

</repositories>

<dependencies>

  <!-- hid4java for cross-platform HID USB -->
  <dependency>
    <groupId>org.hid4java</groupId>
    <artifactId>hid4java</artifactId>
    <version>0.6.0</version>
  </dependency>

</dependencies>

```
## I want to try the latest snapshot release

Updates to the `develop-SNAPSHOT` code are pushed fairly regularly to the `develop` branch and act as a 
form of "pre-release" view of the upcoming code. In many cases the code contained is not production ready, 
nor has it been comprehensively reviewed. Use it at your own risk.

### Maven project

```xml
<repositories>

  <!-- Only include the snapshot repo if you're working with the latest hid4java on develop -->
  <repository>
    <id>hid4java-snapshot</id>
    <url>https://repo.maven.apache.org/maven2</url>
    <!-- These artifacts change frequently during development iterations -->
    <snapshots>
      <updatePolicy>always</updatePolicy>
    </snapshots>
  </repository>

</repositories>

<dependencies>

  <!-- hid4java for cross-platform HID USB -->
  <dependency>
    <groupId>org.hid4java</groupId>
    <artifactId>hid4java</artifactId>
    <version>develop-SNAPSHOT</version>
  </dependency>

</dependencies>

```

### Gradle project

```gradle

repositories {
    mavenCentral()
}

dependencies {
    implementation('org.hid4java:hid4java:develop-SNAPSHOT')
}

```
 
## Can I just copy this code into my project?

Yes. Perhaps you'd prefer to use 

```
git submodule add https://github.com/gary-rowe/hid4java hid4java 
```
so that you can keep up to date with changes whilst still fixing the version. The master branch always represents the latest released version.

## My platform isn't supported what can I do?

The `hidapi` libraries can be compiled using the popular [dockcross](https://github.com/dockcross/dockcross) project. Essentially you use Docker containers that represent
 the build environment you are targeting (e.g. Windows x86) and can then perform the build there. The resulting library can then be added under a suitably named sub-directory.
 
For example, here is a typical process for cross-compiling a shared Windows x86 target (DLL) on OS X. It assumes that you have Docker running but have not installed `hidapi` or
 `dockcross`.

```bash
# Start your Docker environment
docker-machine start default
eval "$(docker-machine env default)"

# Swap to your general working directory
cd workspaces/docker

# Clone the Dockcross project
git clone https://github.com/dockcross/dockcross.git 

# Configure Dockcross Docker script for Windows x86 so it is executable and on path
cd dockcross
docker run --rm dockcross/windows-shared-x86 > ./dockcross-windows-shared-x86
chmod +x ./dockcross-windows-shared-x86
mv ./dockcross-windows-shared-x86 /usr/local/bin

# Clone the native hidapi project (contains native code for a variety of OSes)
git clone https://github.com/libusb/hidapi.git

# Cross-copmile hidapi (the Docker container will work with the "external" hidapi directory and place build artifacts within it)
cd ../hidapi
dockcross-windows-shared-x86 bash -c 'sudo ./bootstrap && sudo ./configure --host=i686-w64-mingw32 && sudo make'

# Examine the output (hidtest is not required)
cd windows/.libs
file libhidapi-0.dll  
# Output:
# libhidapi-0.dll: PE32 executable (DLL) (console) Intel 80386, for MS Windows

# Move and rename the DLL into hid4java structure
mv libhidapi-0.dll ~/src/hid4java/src/main/resources/win32-x86/hidapi.dll
```

Some of the older versions of the `hidapi` native libraries have been removed in version 0.6.0, so if you have a particular requirement and can demonstrate a good case to
 include it in the standard build, please raise an issue to get it looked at.

## I want to build all the `hidapi` libraries myself. Is there a script?

Yes. The `build-hidapi.sh` script will enable you to cross-compile the various `hidapi` libraries locally. 

It's not intended for general use so comes with hard-coded directory paths and only works on an OS X native 
build machine. Dockcross does the heavy lifting to create compilation environments for other platforms.

It expects a workspace directory layout as follows:

```
+ ~/Workspaces
  + /Docker/dockcross
  + /Cpp/hidapi
  + /Java/Personal/hid4java
+ 
```
If there is sufficient interest to make the script a bit more generic then raise an issue and I'll look into it.

## How can I know the version of this library programmatically?

The `HidServices` entry class provides a method `getVersion` which reads the version from the JAR manifest file. You can test it as follows:

```bash
mvn clean package
java -cp target/hid4java-develop-SNAPSHOT.jar org.hid4java.HidServices
```
The version will reflect what is in the `pom.zml` so will only be a numeric triplet on the `master` branch.

# Closing notes

All trademarks and copyrights are acknowledged.

Many thanks to `victorix` who provided the basis for this library. Please [see the inspiration on the mbed.org site](http://developer.mbed.org/cookbook/USBHID-bindings-).

Thanks also go to everyone who has contributed their knowledge and advice during the creation and subsequent improvement of this library.
