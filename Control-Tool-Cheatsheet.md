> Create, delete, and update are only available in some implementations of the `resources` module.

## Showing the Registry

```
# Shows all the Gateways that are currently available
$ sipioctl -- registry                                       # Shows only current registrations. You may use `reg` for short
```

## Locating Sip Devices

```
# Find all sip devices available at the location service
$ sipioctl -- locate                                         # This list will not include did-ingress-routes or domain-egress-routes
```

## Creating Resources

```
# Create new peers and agents
$ sipioctl -- create -f asterisk.yaml                        # Create Peer in file asterisk.yaml
$ sipioctl -- create -f agents-list.yaml                     # Create Agents in file agents-list.yaml
```

## Finding Resources

```
# Get DIDs
$ sipioctl -- get dids                                       # List all available DIDs
$ sipioctl -- get did                                        # List all available DIDs
$ sipioctl -- get did --filter "@.metadata.ref=='DID0001'"   # Shows DID with reference 'DID0001'
$ sipioctl -- get did --filter "@.metadata.gwRef=='GW1232'"  # Shows DIDs with Gateway reference 'GW1232'

# Get agents
$ sipioctl get agents                                        # List all Agents
```

## Deleting Resources

```
# Delete command by refernce or filter
$ sipioctl -- delete agent john-3212                         # Delete Agent by reference
$ sipioctl -- del dids --filter '@.metadata.gwRef=GW0001'    # Delete DIDs using a filter
```

## Updating Resources

```
$ sipioctl -- apply -f asterisk.yaml                         # Create Peer in file asterisk.yaml
$ sipioctl -- apply -f agents-list.yaml                      # Create Agents in file agents-list.yaml
```