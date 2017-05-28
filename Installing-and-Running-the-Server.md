## Requirements

- Java 1.8 +

> You will also need Gradle and Npm if you wish to build from source 

## Download Binaries

Get the binaries as [zip](https://github.com/psanders/sipio/releases/download/1.0.0-M1/sipio.1.0.0-M1.zip) or [tar.gz](https://github.com/psanders/sipio/releases/download/1.0.0-M1/sipio.1.0.0-M1.tar.gz).

or build from source

```bash
git clone https://github.com/psanders/sipio
cd sipio
npm i
npm run pack # this will generate a sipio.$VERSION.tar.gz and sipio.$VERSION.zip uncompress 
```

## Running the Server

To start the server just run the `./sipio.js` script at the root of this 
project. Your output will look similar to this:

```bash
$ ./sipio.js
[INFO ] Starting Sip I/O
[INFO ] Listening on IP **192.168.1.2**        # Take note of this IP since you will need as our OUTBOUND_PROXY
[INFO ] Starting Restful service on port 4567
```

