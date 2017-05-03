Gateway configuration properties

| Property | Description | Required |
| --- | --- | --- |
| apiVersion | Indicates the version of the resource (Not yet implemented)| Yes |
| kind | Defines the type of resource | Yes | 
| metadata.name | Friendly name for the SIP device | No |
| metadata.ref | Ref to this resource | Yes |
| spec.regService.username | Username to register to the Gateway | Yes |
| spec.regService.secret | Secret to register to the Gateway  | Yes |
| spec.regService.host | Host to register to | Yes |
| spec.regService.transport | Transport for signaling | No |
| spec.regService.registries.[*] | Additional registries for ingress calls | No |

Configuration example

```yaml
# Use gateway to register with a Sip Gateways or SBCs and send
# or receive calls from the PSTN
- apiVersion: v1draft1
  kind: Gateway
  metadata:
    name: DID Logic, Inc
    ref:  GW0001
  spec:
    regService:
      username: '96170'
      secret: TH9BTbsQcsEpdgpa
      host: sip.didlogic.net
      transport: udp
      registries: [sip.nyc.didlogic.net]
```