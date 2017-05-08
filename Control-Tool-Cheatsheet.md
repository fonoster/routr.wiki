> Create, delete, and update are only available in some implementations of the `resources` module.

## Locate a Sip Device

```
# Find all sip devices available at the location service
$ sipioctl locate                                       # This list will not include did-ingress-routes or domain-egress-routes
```

## Creating Resources

```
# Create new peers and agents
$ sipioctl create peer -f asterisk.yaml                 # Create peer in file asterisk.yaml
$ sipioctl create agents -f agents-list.yaml            # Create peer in file agents-list.yaml
```

## Updating Resources

Comming soon...

## Finding Resources

```
# Get DIDs
$ sipioctl get dids                                     # List all available dids
$ sipioctl get did                                      # List all available dids
$ sipioctl get did --filter '{"ref":"DID0001"}'         # Shows did with reference 'DID0001'
$ sipioctl get did --filter '{"gwRef":"GW1232"}'        # Shows did with gateway reference 'GW1232'

# Get agents
$ sipioctl get agents                                   # List all the agents
$ sipioctl get agents --domain '{"domain": "default"}'  # List all the agents under 'default' domain
```

## Deleting Resources

```
# Get DIDs
$ sipioctl create peer -f asterisk.yaml                 # Create peer in file asterisk.yaml
```