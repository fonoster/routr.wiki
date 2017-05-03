An endpoint is represented by an [[Agent Resource]]. For two Agents to be able to call each other they must be in the same Domain. An Agent may belong to more than one Domain.

Domains can be found at `config/domains.yml` at the root of this project. The example below enables communication between agents at `Ocean Central Office.`

```yaml
- apiVersion: v1draft1
  kind: Domain
  metadata:
    name: Ocean Central Office
  spec:
    context:
      domainUri: sip.ocean.com
```

Agents can be configured at `config/agents.yml`. In the following example, SIP signaling is enabled between Agents "John Doe" and "Janie Doe".

```yaml
- apiVersion: v1draft1
  kind: Agent
  metadata:
    name: John Doe
  spec:
    access:
      username: john
      secret: '1234'
    domains: [sip.ocean.com]
- kind: Agent
  apiVersion: v1draft1
  metadata:
    name: Janie Doe
  spec:
    access:
      username: janie
      secret: '1234'
    domains: [sip.ocean.com]
```
> To setup your sip device use information found in `config/agents.yml`. Also, you must use the Host/IP of Sip I/O server as 
> the OUTBOUND PROXY of your sip device.
