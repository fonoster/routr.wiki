_Intra-Domain Routing(IDR)_ offers a mechanism for user segmentation. For a small or medium size company a single domain may be sufficient, but for a multinational or an IP telephony service provider, it may not.

For a small company with less than 50 users, you may define a domain `sip.domain.com`. Regardless of how many offices they have, chances are that they still need to communicate with each other, and therefore we keep them in the same domain. Needless to say, that in a company this size you are not going to run out usernames.

A multinational company like _Walmart_ have thousands of stores that operate independently. In such case, you will need a multi-domain setting. For example, you may define the domains `sip.0001.walmart.com` and `sip.0002.walmart.com`, and... you get the idea.

## Double Agents

<img src="https://raw.githubusercontent.com/wiki/fonoster/sipio/images/double_agent.png" width=400 style="margin-bottom: 50px">
<br>

Yes, you can have double Agents, or Agents that exist in a multi-domain setup. All you need to do is include the domain in the Agent's `spec.domain[*]` list. In the example before, john can send or receive calls from both domains, while the rest of the Agents are only allowed to call within the domain.

Perhaps, could this "double agent" be the operator at a remote office?

## Single Domain Example

The following yaml configuration shows a simple setup, involving one Domain and two Agents:

*Domain configuration*

```yaml
- apiVersion: v1draft1
  kind: Domain
  metadata:
    name: Ocean Central Office
  spec:
    context:
      domainUri: sip.ocean.com
```

*Agents configuration*

```yaml
- apiVersion: v1draft1
  kind: Agent
  metadata:
    name: John Doe
  spec:
    credentials:
      username: john
      secret: '1234'
    domains: [sip.ocean.com]
- kind: Agent
  apiVersion: v1draft1
  metadata:
    name: Janie Doe
  spec:
    credentials:
      username: janie
      secret: '1234'
    domains: [sip.ocean.com]
```

And voila! That's all the configuration you need for intra-domain communication. For calls outside the domain, see [[Domain Egress Routing]] and to receive calls from the PSTN check [[Domain Ingress Routing]]

> To setup your sip devices use information found in `config/agents.yml`. Also, you must use the Host/IP of Sip I/O server as 
> the OUTBOUND PROXY of your sip device.

### Routing Rules

The following rules apply to Intra-Domain Routing:

- Agents can only call other Agents in the same Domain
- Agents must belong to a Domain
- Agents Are not allowed to send a Digest username different than the username in the `From-Header`
