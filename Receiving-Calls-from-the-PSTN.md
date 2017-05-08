To send and receive calls from the PSTN you must use a gateway. Gateways are defined at `config/gateways.yml`. The next 
example shows a typical gateway configuration. 

> Sip I/O will register with this Gateway using the parameter 'host' and the parameter 'registries'

```yaml
- apiVersion: v1draft1
  kind: Gateway
  metadata:
    name: DID Logic, Inc
    ref:  GW0001
  spec:
    regService:
      username: '12345'
      secret: yoursecret
      host: sip.didlogic.net
      transport: udp
      registries: [sip.nyc.didlogic.net]
```

You also need to define the DID. Incoming calls from a DID will be routed to an existing Agent using the address of record, `spec.location.aorLink`, parameter. This address of record must be present in the location service or the call will be rejected. 
 
Please examine the following example:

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
      aorLink: 'sip:john@sip.ny.ocean.com'
```

Any incoming call from this DID will be routed to the "Jhon Doe" @ Ocean New York.