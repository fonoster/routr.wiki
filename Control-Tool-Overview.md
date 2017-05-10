`sipioctl` is a command line interface for running commands against a **Sip I/O** server. This overview covers `sipioctl` syntax, describes the command operations, and provides common examples. For details about each command, including all the supported flags and subcommands, see the `sipioctl` reference documentation. This tool is part of Sip I/O installation.

## Syntax

Use the following syntax to run `sipioctl` commands from your terminal window:

```
sipioctl COMMAND [REF] [flags]
```

where `COMMAND`, `subcommand` `REF`, and `flags` are:

- `COMMAND`: Specifies the operation that you want to perform on one or more resources, for example create, get, delete, locate(loc).

- `subcommand`: Specifies the resource type. Resource types are case-sensitive and you can specify the singular, plural, or abbreviated forms. For example, the following commands produce the same output:

```
  $ sipioctl get gateway GW001
  $ sipioctl get gateways GW001
  $ sipioctl get gw GW001
```

- `REF`: Specifies the reference to the resource. References are case-sensitive. If the reference is omitted, details for all resources are displayed, for example `$ sipioctl get agents`.

- `flags`: Specifies optional flags. For example, you can use the --filter to further reduce the output of `get` command.

The --filter flag uses [JsonPath](https://github.com/json-path/JsonPath) to perform the filtering. The root is always '$'
so all you need to add is the path to the property and the filter operators. For example: 

```
./sipioctl get dids --filter "metadata.gwRef=='GW0001'"     # This will return all of the dids withing the Gateway GW0001
```

If you need help, just run `sipioctl --help` from the terminal window.

```
$ ./sipioctl -h
usage: sipioctl [-h] COMMAND ...
sipioctl controls the Sip I/O server
optional arguments:
  -h, --help             show this help message and exit
Basic Commands:
  COMMAND
    create (crea)        Creates a new resource/s using a yaml or yml file
    get                  List one or many resources
    update               Updates a resource(ie.: domains, agents, etc...)
    delete (del)         Removes a resource
    location (loc)       Locate sip devices
    stop                 Stops server
Find more information at https://github.com/psanders/sip.io
```

> **Important**: Some commands (ie.: create, delete) are not available in the default implementation of the `resources` modules. Only persistent implementations will allow such command.

## Examples: Common operations

Use the following set of examples to help you familiarize yourself with running the commonly used `sipioctl` operations:

`sipioctl locate` or `sipioctl loc` - Locate a sip device registered on the Sip I/O server 

```
// Locate all Sip Devices registered against a Sip I/O server
$ sipioctl loc
```

`sipioctl get` - List one or more resources.

```
// List all dids 
$ sipioctl get dids

// List all dids that belong to gateway reference GW0001
$ sipioctl get dids --filter "metadata.ref=='GW0001'"

// List gateway with reference GW1213
$ sipioctl get dids GW1213

// List all agents 
$ sipioctl get agents
```

`sipioctl create` - create a new resource.

```
// Create a new gateway using file .yaml or yml.
$ sipioctl create gateway -f new-gateway.yaml
```

`sipioctl delete` - delete a resource.

```
// Delete all did for gateway rerence GW0001
$ sipioctl delete dids --filter 'metadata.gwRef=='GW0001''
```