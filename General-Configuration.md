**Configuration Properties**

> This file can be found at 'config/config.yaml' in the root of this project.

| Property | Description | Required |
| --- | --- | --- |
| apiVersion | Indicates the version of the resource (Not yet implemented) | yes |
| spec.bindAddr | Default stack IP address  | No | 
| spec.externAddr | IP address to advertise | No | 
| spec.recordRoute | Stay within the signaling path | No |
| spec.addressInfo.[*] | Custom tag with the did information | No | 
| spec.accessControlList.deny.[*] | Deny incoming traffic from network list | No | 
| spec.accessControlList.allow.[*] | Allow incoming traffic from network list | No | 
| spec.services.rest.port | Restful service port | No |
| spec.services.rest.credentials.username | Restful service username | No |
| spec.services.rest.credentials.username | Restful service secret | No |
| spec.transport.bindAddr | Overwrites `spec.bindAddr` for transport entry | No |
| spec.transport.port | Transport port | Yes |
| spec.transport.protocol | Valid values are: tcp, udp, tls, sctp, ws, wss | Yes |
| spec.logging.traceLevel | Verbosity of the sip-stack logging. Default is 0 | No |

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