## Requirements

- Java 1.9 +
- Gradle
- Git (Optional)

> See the [README](https://github.com/psanders/sip.io/blob/master/README.md) for an explanation on why we are using JDK9.

## Installation

Assuming that you have git installed on your computer, you can run the following commands to download the repository and get the dependencies:

```bash
git clone https://github.com/psanders/sip.io.git
cd sip.io
gradle getDeps
```
You may also choose to download the code as [zip](https://github.com/psanders/sip.io/archive/master.zip) or [tar.gz](https://github.com/psanders/sip.io/archive/master.tar.gz) but you still need to run `gradle getDeps`.

## Configuring your JAVA_HOME

Chances are that you don’t want to have the JDK9 as default Java Development Kit. In such case, just find and uncomment the JAVA_HOME variable in `./sipio` and `./sipioctl` at the root of this project, and change the variable to reflect your configuration. It will look similar to this:

```bash
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-9.jdk/Contents/Home
```

## Running the Server

To start the server just run the `./sipio` script at the root of this 
project. Your output will look similar to this:

```bash
$ ./sipio
[INFO ] Starting Sip I/O
[INFO ] Listening on IP **192.168.1.2**        # Take note of this IP since you will need as our OUTBOUND_PROXY
[WARN ] using default tls security policy
[INFO ] Starting Restful service on port 4567
```

