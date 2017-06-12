There are two aspects to securing your Sip phone, signaling, and RTP. 

## Creating Self-signed Certificates (development and test)

For development and test purposes a selfsigned certificate is enough. **Sip I/O** comes with a test certificate. If you need to regenerate the `keystore` file, use the following script:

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

## Configuring Sip I/O

To enable secure signaling in **Sip I/O**, backup `config/config.yml` and edit the file to look like this:

```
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

With the field `spec.securityContext.debugging` in the file `config/config.yml` set to `true` you can get some valuable information about the status of the configuration. You can also test your configuration using the following command:

```
openssl s_client -host 192.168.1.2 -port 5061    # Remember to use Sip I/O's IP
```

## Setting up the Sip phones

> For the purpose of this guide, we are using `Blink Pro`. Please verify the configuration of Sip-phone of choice.

Go to the account that you want to secure, select `Advanced -> Sip Signaling` and change the parameter `Primary Proxy` to `${proxyHost}:${proxyPort};transport=tls`. See the example in the following image:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/blinkpro_tls_config.png" width=600>

If everything went well you should see a green padlock like the one in the image bellow:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/blinkpro_tls_secured.png" width=400>

## Dealing with CA Certificates (production)

## Securing RTP