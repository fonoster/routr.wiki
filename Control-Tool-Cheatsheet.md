> Create, delete, and update are only available in some implementations of the `resources` module.

## Request and store token

```
# Request authentication for subsecuent commands
$ sipioctl login https://127.0.0.1/api/{apiVersion} -u admin -p changeit
```

## Showing the Registry

```
# Shows all the Gateways that are currently available
$ sipioctl registry                                       # Shows only current registrations. You may use `reg` for short
```

## Locating Sip Devices

```
# Find all sip devices available at the location service
$ sipioctl locate                                         # This list will not include did-ingress-routes or domain-egress-routes
```

## Creating Resources

```
# Create new peers and agents
$ sipioctl create -f asterisk.yaml                        # Create Peer in file asterisk.yaml
$ sipioctl create -f agents-list.yaml                     # Create Agents in file agents-list.yaml
```

## Finding Resources

```
# Get DIDs
$ sipioctl get dids                                          # List all available DIDs
$ sipioctl get did                                           # List all available DIDs
$ sipioctl get did --filter "@.metadata.ref=='dd50baa4'"     # Shows DID with reference 'DID0001'
$ sipioctl get did --filter "@.metadata.gwRef=='gweef506'"   # Shows DIDs with Gateway reference 'GW1232'

# Get agents
$ sipioctl get agents                                        # List all Agents
```

## Deleting Resources

```
# Delete command by refernce or filter
$ sipioctl delete agent ag3f77f6                             # Delete Agent by reference
$ sipioctl del dids --filter '@.metadata.gwRef=gweef506'     # Delete DIDs using a filter
```

## Updating Resources

```
$ sipioctl -- apply -f asterisk.yaml                         # Create Peer in file asterisk.yaml
$ sipioctl -- apply -f agents-list.yaml                      # Create Agents in file agents-list.yaml
```