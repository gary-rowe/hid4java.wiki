# Frequently asked questions (FAQ)

## Which platforms do you support?

If you have a native version of `hidapi` for your platform then you'll be able to support it. 

Here is the current list of platform names with compiled binaries:

* `darwin` - OS X 64-bit
* `linux-aarch64` - Linux ARMv8 64-bit
* `linux-amd64` - Linux AMD 64-bit
* `linux-arm` - Linux ARMv7 hard float 32-bit
* `linux-armel` - Linux ARMv6 EABI 32-bit
* `linux-x86` - Linux x86 32-bit
* `linux-x86-64` - Linux x86 64-bit
* `win32-x86` - Windows 32-bit
* `win32-x86-64` - Windows 64-bit

## What about Android?

In the early days of the project there was some provision for Android but improvements to the accessibility
of USB to the devices by the operating system have meant there is no real need for this library there.

Here is [a USB HID driver](https://github.com/pazaan/600SeriesAndroidUploader/blob/master/app/src/main/java/info/nightscout/android/USB/UsbHidDriver.java) 
provided by @Chakib-Temal with some discussion in [issue #83](https://github.com/gary-rowe/hid4java/issues/83#)

## Why not just use usb4java?

The [usb4java](http://usb4java.org/) project, while superb, does not support HID devices on OS X and apparently there are no plans to introduce HID support anytime soon.
 
You will find that trying to claim the USB device on OS X will fail with permissions problems. If you apply a workaround (such as adding a kernel extension) then it will still fall over just a little later in the process. The bottom line is that you *must* use hidapi to communicate with HID devices on OS X.

## Do you deploy using Maven Central?

Yes. A typical entry in a downstream POM would be:

```xml
<dependencies>

  <!-- hid4java for cross-platform HID USB -->
  <dependency>
    <groupId>org.hid4java</groupId>
    <artifactId>hid4java</artifactId>
    <version>0.7.0</version>
  </dependency>

</dependencies>

```

The release deployment procedure follows the standard Maven release process and is based off the `master` branch. You can find the latest release on the project README.

## I want to try the latest snapshot release

Updates to the `develop-SNAPSHOT` code are pushed fairly regularly via `develop` branch and act as a form of "pre-release" view of the upcoming code. 

**In many cases the code contained is not production ready, nor has it been comprehensively reviewed. Use it at your own risk.**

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

## Can I verify the Maven signature myself?

Yes. All artifacts are signed using my [personal GPG key](http://pgp.mit.edu:11371/pks/lookup?op=get&search=0x2183BCD259A81D7B) with fingerprint `59A81D7B`. You will need to download the JAR and ASC files from Maven Central, then issue the following GPG command:
```
gpg --verify hid4java-0.7.0.jar.asc hid4java-0.7.0.jar
```
You may need to import my public key beforehand.

## How can I know the version of this library programmatically?

The `HidServices` entry class provides a method `getVersion` which reads the version from the JAR manifest file. You can test it as follows:

```bash
mvn clean package
java -cp target/hid4java-develop-SNAPSHOT.jar org.hid4java.HidServices
```
The version will reflect what is in the `pom.zml` so will only be a numeric triplet on the `master` branch.
