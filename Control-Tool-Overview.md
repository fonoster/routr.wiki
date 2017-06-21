`sipioctl` is a command line interface for running commands against a **Sip I/O** server. This overview covers `sipioctl` syntax, describes the command operations, and provides common examples. For details about each command, including all the supported flags and subcommands, see the `sipioctl` reference documentation. This tool is part of Sip I/O installation.

## Syntax

Use the following syntax to run `sipioctl` commands from your terminal window:

```
sipioctl -- COMMAND [REF] [flags]
```

where `COMMAND`, `subcommand` `REF`, and `flags` are:

- `COMMAND`: Specifies the operation that you want to perform on one or more resources, for example create, get, delete, locate(loc).

- `subcommand`: Specifies the resource type. Resource types are case-sensitive and you can specify the singular, plural, or abbreviated forms. For example, the following commands produce the same output:

```
  $ sipioctl -- get gateway GW001
  $ sipioctl -- get gateways GW001
  $ sipioctl -- get gw GW001
```

- `REF`: Specifies the reference to the resource. References are case-sensitive. If the reference is omitted, details for all resources are displayed, for example `$ sipioctl -- get agents`.

- `flags`: Specifies optional flags. For example, you can use the --filter to further reduce the output of `get` command.

The --filter flag uses [JsonPath](https://github.com/json-path/JsonPath) to perform the filtering. The root is always '$'
so all you need to add is the path to the property and the filter operators. For example: 

```
# This will return all the DIDs in Gateway 'GW0001'
./sipioctl -- get dids --filter "@.metadata.gwRef=='GW0001'"    
```

If you need help, just run `sipioctl -- --help` from the terminal window.

```
$ ./sipioctl -- -h
usage: sipioctl -- [-h] COMMAND ...

sipioctl controls the Sip I/O server

optional arguments:
  -h, --help             show this help message and exit

Basic Commands:
  COMMAND
    get                  display a list of resources
    create (crea)        creates new resource(s)
    apply                apply changes over existing resource(s)
    delete (del)         delete an existing resource
    location (loc)       locate sip device(s)
    registry (reg)       shows providers registrations
    stop                 stops server

Find more information at https://github.com/fonoster/sipio/wiki
```

> **Important**: Some commands (ie.: create, delete) are not available in the default implementation of the `resources` modules. Only persistent implementations will allow such command.

## Examples: Common operations

Use the following set of examples to help you familiarize yourself with running the commonly used `sipioctl` operations:

`sipioctl -- locate` or `sipioctl -- loc` - Locate a sip device registered on the Sip I/O server 

```
// Locate all Sip Devices registered against a Sip I/O server
$ sipioctl -- loc
```

`sipioctl -- registry` or `sipioctl -- reg` - Shows Gateways current registration

```
// Shows the registry
$ sipioctl -- reg
```

`sipioctl -- get` - List one or more resources.

```
// List all dids 
$ sipioctl -- get dids

// List all dids that belong to gateway reference GW0001
$ sipioctl -- get dids --filter "@.metadata.ref=='GW0001'"

// List gateway with reference GW1213
$ sipioctl -- get dids GW1213

// List all agents 
$ sipioctl -- get agents
```

`sipioctl -- create` - create a new resource.

```
// Create a new gateway(s) using a .yaml or .yml file
$ sipioctl -- create -f new-gateway.yaml
```

`sipioctl -- apply` - update an existing resource(s)

```
// Update an existing resource(s) .yaml or .yml.
$ sipioctl -- apply -f new-gateway.yaml
```

`sipioctl -- delete` - delete a resource.

```
// Delete all did for gateway reference GW0001
$ sipioctl -- delete dids --filter "@.metadata.gwRef=='GW0001'"

// Delete a single agent (using delete alias)
$ sipioctl -- del agent john-4354
```