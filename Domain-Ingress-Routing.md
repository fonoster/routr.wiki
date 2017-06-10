The process of receiving a call from PSTN to a domain is known in **Sip I/O** as _Domain Ingress Routing(DIR)_ and it is done using Gateway. Gateways are defined in the yaml file `config/gateways.yml`. The following example shows a typical Gateway configuration. 

```yaml
- apiVersion: v1draft1
  kind: Gateway
  metadata:
    name: Plain Old Phone Service Provider
    ref: GW0001
  spec:
    regService:
      host: sip.provider.net
      credentials:
        username: 'gwuser'
        secret: gwsecret
      transport: udp
      registries: [sip.nyc.provider.net]     # This are additional registrars within the providers network
```

You also need to define DIDs. Incoming calls from a DID will be routed to an existing Agent or Peer using the Address Of Record(AOR). The AOR must be available in the location service at the time of the call or the call will be rejected. 
 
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
      aorLink: 'sip:john@sip.ny.ocean.com'      # This is the sip uri of an agent that is spected to be logged in
```

Easy right? Any incoming call from this Gateway and DID will be routed to "Jhon Doe" @ Ocean New York.

### Routing Rules

As mention before, the path of an inbound PSTN call is determined by the `spec.location` block of a `DID` resource.
The `aorLink` refers to an Address of Record(Agent or Peer) that is available in the `location service`.
