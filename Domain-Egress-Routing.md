_Domain Egress Routing(DER)_ is the way that **Sip I/O** deals with a call request to a _callee_ that exist in the Public Switched Telephone Network(PSTN) and not in the _callers_ domain. The Egress Policy consists in a `rule` and a `didRef`, and it is defined in the `spec.context` section of `Domains` resources.

The `rule` and `didRef` are defined as follows: 

* `rule` is a regex to match callee in the call request. The location service will resort to this only after a search in the caller's Domain first.

* `didRef` is the identifier of the DID that will to route the call. This DID must already exist and have a parent Gateway.

### Routing Rules 

Agents can only perform outbound calls using the `Egress Policy` of their own Domains.