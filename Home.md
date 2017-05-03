[![Join the chat at https://gitter.im/sip-io/Lobby](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/sip-io/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

<a href="https://github.com/psanders/sip.io"><img src="https://raw.githubusercontent.com/psanders/sip.io/master/logo.png" align="left" hspace="10" vspace="5" width="80" style="margin-right: 20px;"></a>

**Sip I/O** is a lightweight sip proxy, location server, and registrar that aims to be container friendly and easy to use by developers and VoIP implementors. You can use Sip I/O to enable signaling between SIP entities. It is possible to place SIP entities in the same context by using domains. You can route calls to the Public Switched Telephone Network (PSTN) by using a Gateway.

> This software is in its very early stage and is not recommended for production

## Features

**Sip server features**

- Proxy
- Registrar service
- Location service (In-memory)
- Rest service
- Command line tool for admin operations
- Access to the PSTN using SIP Gateways

**Transport**

- UDP
- Websocket

**Security**

- Digest SIP User authentication
- Domain Access Control List (DACL)

## Typical Deployment
**The following image depicts a typical SIP deployment**

<a href="https://github.com/psanders/sip.io"><img src="https://raw.githubusercontent.com/psanders/sip.io/master/signal.png" align="left" hspace="10" vspace="5" width="550" style="margin-bottom: 50px"></a>

## Key Concepts

| Concept | Description |
| -- | -- |
| Agents | Agents represent SIP endpoints such as softphones and IP phones |
| Domains | Use Domains to place Agents withing the same context |
| Peers | Peers are similar than Agents, but they are not bound to a domain (ie.: a media server) |
| Gateway | A Gateway is a SIP entity that allows Sip I/O to connect to the PSTN |
| DID | Routes and translate calls between the PSTN and Sip I/O. |

