## Requirements

- Java 1.8 +

> You will also need Gradle and NPM if you wish to build from source 

## Download Binaries

Get the binaries as [tar.gz](https://github.com/fonoster/sipio/releases/download/1.0.0-M5/sipio.1.0.0-M5.tar.gz) or [zip](https://github.com/fonoster/sipio/releases/download/1.0.0-M5/sipio.1.0.0-M5.zip).

## Or Build from Source

```bash
git clone https://github.com/fonoster/sipio
cd sipio
npm i
npm run pack
```

## Running the Server

To start the server just run the `./sipio` script at the root of this 
project. Your output will look similar to this:

```bash
$ ./sipio
[INFO ] Starting Sip I/O
[INFO ] Listening @ 172.18.0.4:5060 [udp]
[INFO ] Listening @ 172.18.0.4:5060 [tcp]
[INFO ] Listening @ 172.18.0.4:5061 [tls]
[INFO ] Starting Location service
[INFO ] Starting Registry service
[INFO ] Starting Restful service on port 4567
```

