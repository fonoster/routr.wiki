Follow this guide to secure the signaling between your Sip-phone and **Sip I/O**. Keep in mind that **Sip I/O** will only secure the signaling and that the endpoints are ultimately responsible for securing the media.

<img src="https://raw.githubusercontent.com/wiki/fonoster/sipio/images/secure_signaling.png" width=600 vspace=30>

## Creating Self-signed Certificates (development and test)

For development and test purposes a selfsigned certificate is enough. **Sip I/O** comes with a test certificate. If you need to regenerate the `keystore` file, go into `etc/certs` remove the file `keystore.jks` and use the following script:

```
keytool -genkey -keyalg RSA \
 -noprompt \
 -alias ocean \
 -keystore keystore.jks \
 -storepass password \
 -keypass password \
 -validity 365 \
 -keysize 2048 \
 -dname "CN=sip.ocean.com, OU=OSS, O=Ocean Inc, L=Sanford, ST=NC, C=US"
```

> :mag_right: `WSS` will not work with a self-signed certificate or without a proper CA. However, you can add a security exception by using `https` instead of `wss` in your browser's search bar, and then accepting the security certificate.

## Configuring Sip I/O

To enable secure signaling in **Sip I/O**, backup `config/config.yml` and edit the file to look like this:

```yml
apiVersion: v1draft1
metadata:
  userAgent: Sip I/O v1.0
spec:
  securityContext:
    keyStore: etc/certs/keystore.jks
    trustStore: etc/certs/keystore.jks
    keyStorePassword: 'password'
    keyStoreType: 'jks'
    debugging: true                  # Enabled debug only for testing
  transport:
    - protocol: tls
      port: 5061
...
```

With the property `spec.securityContext.debugging` set to `true` you can get some valuable information about the status of the configuration. You can also test your configuration using the following command:

```
openssl s_client -host 192.168.1.2 -port 5061    # Remember to use Sip I/O's IP
```

## Setting up the Sip phones

> For the purpose of this guide, we are using `Blink Pro`.

Go to the account that you want to secure, select `Advanced -> Sip Signaling` and change the parameter `Primary Proxy` to `${proxyHost}:${proxyPort};transport=tls`. See the example in the following image:

<img src="https://raw.githubusercontent.com/wiki/fonoster/sipio/images/blinkpro_tls_config.png" width=600>

If everything went well you should see a green padlock like the one in the image bellow:

<img src="https://raw.githubusercontent.com/wiki/fonoster/sipio/images/blinkpro_tls_secured.png" width=400>

## Dealing with CA Certificates (production)

The following summarizes the steps to generate and chain your certificate:

> The files rootCA.pem and rootCA.key are provided to simulate a trusted **Certificate Authority**

Create a new directory and download the following files:

- [rootCA.pem](https://raw.githubusercontent.com/wiki/fonoster/sipio/certs/rootCA.pem)
- [rootCA.key](https://raw.githubusercontent.com/wiki/fonoster/sipio/certs/rootCA.key)

Then...

1. Create a new Keystore

```
keytool -genkey -keyalg RSA \
 -noprompt \
 -alias ocean \
 -keystore keystore.jks \
 -storepass password \
 -keypass password \
 -validity 365 \
 -keysize 2048 \
 -dname "CN=sip.ocean.com, OU=OSS, O=Ocean Inc, L=Sanford, ST=NC, C=US"
```

2. Generate Your CSR with Your New Keystore 

```
keytool -certreq -alias ocean -keyalg RSA -file ocean.csr -keystore keystore.jks
```

The `.csr` (Certificate Signing Request) is what you would send to your CA(Certificate Authority. But for practice purpose we will simulate the process by running the following commands:

```
openssl  x509  -req  -CA rootCA.pem -CAkey rootCA.key -in ocean.csr -out ocean-signed.cer  -days 365  -CAcreateserial
```

3.  Import the signed certificate into the Keystore.

The Certificate Authority (i.e: Verisign) will send you a signed certificate. To finish the process we just need to add this to our chain:

```
keytool -import -keystore keystore.jks -file ocean-signed.cer -alias theCARoot 
```

4. Verify the Chain

```
keytool -list -v -keystore keystore.jks
```

> You might want to remove all the files except for `keystore.jks` and re-test the secured communication with
> your Sip-phone.