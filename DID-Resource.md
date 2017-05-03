**DID Resource**

> This file can be found at 'config/config.yaml' in the root of this project.

| Property | Description | Required |
| --- | --- | --- |
| apiVersion | Indicates the version of the resource (Not yet implemented) | Yes |
| kind | Defines the type of resource | Yes | 
| metadata.ref| Reference to this resource | Yes |
| metadata.gwRef| Reference to parent Gateway | Yes |
| metadata.geoInfo.city | City of the DID | No |
| metadata.geoInfo.country | Country of the DID | No |
| metadata.geoInfo.countryISOCode| Country ISO code for the DID (ie.: US) | No |
| spec.location.telUri | DID URI available in the location server | Yes |
| spec.location.aorLink | Address of record of SIP device for call routing | Yes |

**Configuration Example**

```yaml
- apiVersion: v1draft1
  kind: DID
  metadata:
    ref: DID0001
    gwRef: GW0001
    geoInfo:
      city: Columbus, GA
      country: USA
      countryISOCode: US
  spec:
    location:
      telUri: 'tel:17066041487'
      aorLink: 'sip:john@sip.ocean.com'
```