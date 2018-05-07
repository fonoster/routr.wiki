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
| spec.useToAsAOR | Use the TO header instead of Request URI | No |
| spec.registrarIntf | Force to use received & rport for registration| No |
| spec.addressInfo.[*] | Custom tag with the did information | No | 
| spec.accessControlList.deny.[*] | Deny incoming traffic from network list | No | 
| spec.accessControlList.allow.[*] | Allow incoming traffic from network list | No | 
| spec.restService.bindAddr | Restful service listening address | No |
| spec.restService.port | Restful service port. Defaults to 4567 | No |
| spec.restService.unsecured | Disabled https for restful calls. Default is `false` | No |
| spec.restService.keyStore | Path to keyStore | No |
| spec.restService.trueStore | Path to trueStore | No |
| spec.restService.keyStorePassword | Password for keyStore | No |
| spec.restService.trueStorePassword | Password for trueStore | No |
| spec.transport.bindAddr | Overwrites `spec.bindAddr` for transport entry | No |
| spec.transport.port | Transport port | Yes |
| spec.transport.protocol | Valid values are: `tcp`, `udp`, `tls`, `sctp`, `ws`, `wss` | Yes |
| spec.securityContext.keyStore | Path to keyStore  | Yes |
| spec.securityContext.trustStore | Path to trueStore  | Yes |
| spec.securityContext.keyStorePassword | Password for keyStore  | Yes |
| spec.securityContext.keyStoreType | KeyStore type  | Yes |
| spec.securityContext.client.authType | Type of client authentication. Default is `Disabled`. See https://goo.gl/1vKbXW for more options | No |
| spec.securityContext.client.protocols.[*] | Accepted tls protocols. Default is [`TLSv1.2`, `TLSv1.1`, `TLSv1`] | No |
| spec.securityContext.debugging | Turns ON or OFF ssl debuging. Default is `false` | No |
| spec.dataSource.provider | Defines data provider. Defaults to `files_data_provider` | No |
| spec.dataSource.parameters | Parameters expecifics to data provider implementation | No |
| spec.logging.traceLevel | Verbosity of the sip-stack logging. Default is `0` | No |

**Configuration Example**

```yaml
apiVersion: v1draft1
metadata:
  userAgent: Sip I/O v1.0
spec:
  transport:
    - protocol: udp
      port: 5060
  dataSource:
    provider: redis_data_provider
  logging:
    traceLevel: 10
```

**Data Providers**

Sip I/O currently implements three data providers: `redis_data_provider`, `files_data_provider` and `redis_data_provider`. The default data provider is the `files_data_provider`. 

> The docker version of the server uses `redis_data_provider` as its default

The parameters for `redis_data_provider` are:

| Parameter | Description | Required |
| --- | --- | --- |
| host | Redis host. Defaults to 'localhost' | No |
| port | Redis port. The default port is 6379 | No |
| secret | Password to access database | No |

The parameters for `files_data_provider` are:

| Parameter | Description | Required |
| --- | --- | --- |
| path | Path to configuration files. Defaults to 'config' folder | No |

This implementation has the limitation that writes operations have to be performed manually on the files.

The parameters for `restful_data_provider` are:

| Parameter | Description | Required |
| --- | --- | --- |
| baseUrl | Endpoint base url | yes |
| username | Basic authentication username | yes |
| secret | Basic authentication password | yes |

