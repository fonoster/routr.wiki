Agent configuration properties

| Property | Description | Deprecated |
| --- | --- | --- |
| apiVersion | Indicates the version of the resource (Not yet implemented)| No |
| kind | Defines the type of resource | No | 
| metadata.name | Friendly name for the SIP device | No |
| spec.access.username | Registration username | No |
| spec.access.secret | Registration secret | No |
| spec.domains.[*] | Domains or context for this Agent. FQDN is prefereable | No |

Configuration example

```yaml
# Peers and Agents can register in Sip I/O location service
- apiVersion: v1draft1
  kind: Agent
  metadata:
    name: John Doe
  spec:
    access:
      username: john
      secret: '1234'
    domains: [sip.ocean.com]
```