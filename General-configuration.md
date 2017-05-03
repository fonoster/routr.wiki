Configuration properties

| Property | Description | Deprecated |
| --- | --- | --- |
| general.traceLevel | Sets the stacks verbosity level | No |
| general.tcpPort | TCP Port | No | 
| general.udpPort | UDP Port | No |
| general.tlsPort | TLS | No |
| general.wsPort | TLS | No |
| general.recordRoute | Stay within the signaling path | No |
| general.addressInfo.[*] | Custom that with the did info | No | 
| general.defaultDomainAcl.deny.[*] | Custom that with the did info | No | 
| general.defaultDomainAcl.allow.[*] | Custom that with the did info | No | 
| rest.port | Restful service port | No |
| rest.username | Restful service username | No |
| rest.password | Restful service password | No |
| rest.disable | Disable service (Not yet implemented) | No |

Configuration example

```yaml
# This is Sip I/O's general configuration file
general:
  traceLevel: 10
  tcpPort: 5060
  udpPort: 5060
rest:
  port: 4567
  username: admin
  password: 1234
  disable: false
```