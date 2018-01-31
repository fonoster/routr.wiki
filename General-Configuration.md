**Configuration Properties**

> This file can be found at 'config/config.yaml' in the root of this project.

| Property | Description | Required |
| --- | --- | --- |
| apiVersion | Indicates the version of the resource (Not yet implemented) | yes |
| metadata.userAgent| Sets sip header `User-Agent` to the desired value | No |
| spec.bindAddr | Default stack IP address  | No | 
| spec.externAddr | IP address to advertise | No | 
| spec.localnets | Local networks. Use in combination with spec.externAddr | No |
| spec.recordRoute | Stay within the signaling path | No |
| spec.addressInfo.[*] | Custom tag with the did information | No | 
| spec.accessControlList.deny.[*] | Deny incoming traffic from network list | No | 
| spec.accessControlList.allow.[*] | Allow incoming traffic from network list | No | 
| spec.services.rest.port | Restful service port | No |
| spec.services.rest.credentials.username | Restful service username | No |
| spec.services.rest.credentials.username | Restful service secret | No |
| spec.transport.bindAddr | Overwrites `spec.bindAddr` for transport entry | No |
| spec.transport.port | Transport port | Yes |
| spec.transport.protocol | Valid values are: `tcp`, `udp`, `tls`, `sctp`, `ws`, `wss` | Yes |
| spec.logging.traceLevel | Verbosity of the sip-stack logging. Default is `0` | No |
| spec.securityContext.keyStore | Path to keyStore  | Yes |
| spec.securityContext.trustStore | Path to trueStore  | Yes |
| spec.securityContext.keyStorePassword | Password for keyStore  | Yes |
| spec.securityContext.keyStoreType | KeyStore type  | Yes |
| spec.securityContext.client.authType | Type of client authentication. Default is `Disabled`. See https://goo.gl/1vKbXW for more options | No |
| spec.securityContext.client.protocols.[*] | Accepted tls protocols. Default is [`TLSv1.2`, `TLSv1.1`, `TLSv1`] | No |
| spec.securityContext.debugging | Turns ON or OFF ssl debuging. Default is `false` | No |

**Configuration Example**

```yaml
apiVersion: v1draft1
metadata:
  userAgent: Sip I/O v1.0
spec:
  transport:
    - protocol: udp
      port: 5060
  services:
    rest:
      credentials:
        username: rest
        secret: 'KN4k^^f%M]e66f~^'
  logging:
    traceLevel: 10
```