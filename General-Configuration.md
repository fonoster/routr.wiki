**Configuration Properties**

> This file can be found at 'config/config.yaml' in the root of this project.

| Property | Description | Required |
| --- | --- | --- |
| general.traceLevel | Sets the sip stack verbosity level | No |
| general.tcpPort | TCP Port | No | 
| general.udpPort | UDP Port | No |
| general.tlsPort | TLS Port | No |
| general.wsPort | Websocket Port | No |
| general.recordRoute | Stay within the signaling path | No |
| general.addressInfo[*] | Custom tag with the did information | No | 
| general.accessControlList.deny[*] | Deny incoming traffic from network list | No | 
| general.accessControlList.allow[*] | Allow incoming traffic from network list | No | 
| rest.port | Restful service port | No |
| rest.username | Restful service username | No |
| rest.secret | Restful service secret | No |
| rest.disable | Disable service (Not yet implemented) | No |

**Configuration Example**

```yaml
# This is Sip I/O's general configuration file
general:
  traceLevel: 10
  tcpPort: 5060
  udpPort: 5060
rest:
  port: 4567
  username: admin
  secret: 1234
  disable: false
```