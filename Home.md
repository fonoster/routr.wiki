[![Join the chat at https://gitter.im/sip-io/Lobby](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/sip-io/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

<a href="https://github.com/psanders/sip.io"><img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/logo.png" align="left" hspace="10" vspace="5" width="80" style="margin-right: 20px;"></a>

**Sip I/O** is a lightweight sip proxy, location server, and registrar that provides a reliable and scalable SIP infrastructure for telephony carriers, communication service providers, and integrators. Sip I/O also provides with VoIP capabilities that are suitable for the enterprise and personal needs. To learn the basics and get up and running please see the [wiki](https://github.com/psanders/sip.io/wiki/Home). You want to get involve in the development of this project, please contact me at [@twitter](https://twitter.com/sandedro)

> This software is in its very early stage and is not recommended for production

## Features

**Sip server features**

- Proxy
- Registrar Service
- Location Service (In-memory)
- Rest Service
- Command Line Tool for Admin Operations
- Access to the PSTN Using SIP Gateways

**Transport**

- TCP
- UDP
- Websocket
- TLS (Comming very soon)

**Security**

- Digest SIP User Authentication
- Domain Access Control List (DACL)

## Typical Deployment
**The following image depicts a typical SIP deployment**

<a href="https://github.com/psanders/sip.io"><img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/signal.png" hspace="10" vspace="5" style="margin-bottom: 50px"></a>

## Key Concepts

| Concept | Description |
| -- | -- |
| Agents | Agents represent SIP endpoints such as softphones and IP phones |
| Domains | Use Domains to place Agents withing the same context |
| Peers | Peers are similar than Agents, but they are not bound to a domain (ie.: a media server) |
| Gateway | A Gateway is a SIP entity that allows Sip I/O to connect to the PSTN |
| DID | Routes and translate calls between the PSTN and Sip I/O. |

