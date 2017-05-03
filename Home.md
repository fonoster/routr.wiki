# Sip I/O: Modern SIP Server

<a href="https://github.com/psanders/sip.io"><img src="https://github.com/psanders/sip.io/blob/master/logo.png" align="left" hspace="10" vspace="2" width="120"></a>

**Sip I/O** is a modern sip proxy, location server, and registrar that aims to be container friendly and easy to use by developers and VoIP implementors. You can use Sip I/O to enable SIP signaling between SIP entities. 

## Features

It is possible to place SIP entities in the same context by using domains. It also possible to send/receive calls to Public Switched Telephone Network (PSTN) by connecting with a Gateway.

> This software is in its very early stage and is not recommended for production

Here is some key concept you will need to know:

| Concept | Description |
| -- | -- |
| Agents | Agents represent SIP entities that are willing to contact other SIP entities such as softphones and IP phones |
| Domains | Use Domains to place Agents withing the same context. You can use routing rules to setup an outbound call |
| Peers | Peers are similar than Agents, but they are not bound to a domain. An example of this could be a media server |
| Gateway | A Gateway is a SIP entity to allows Sip I/O to connect to the PSTN |
| DID | Routes and translate calls between the PSTN and Sip I/O. |

