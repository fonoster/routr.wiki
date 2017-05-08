`sipioctl` is a command line interface for running commands against a Sip I/O server. This overview covers `sipioctl` syntax, describes the command operations, and provides common examples. For details about each command, including all the supported flags and subcommands, see the `sipioctl` reference documentation. This tool is part of Sip I/O installation.

## Syntax

Use the following syntax to run `sipioctl` commands from your terminal window:

```bash
sipioctl COMMAND [REF] [flags]
```

where `COMMAND`, `subcommand` `REF`, and `flags` are:

- `COMMAND`: Specifies the operation that you want to perform on one or more resources, for example create, get, delete, locate(loc).

- `subcommand`: Specifies the resource type. Resource types are case-sensitive and you can specify the singular, plural, or abbreviated forms. For example, the following commands produce the same output:

```bash
  $ sipioctl get gateway GW001
  $ sipioctl get gateways GW001
  $ sipioctl get gw GW001
```

- `REF`: Specifies the reference to the resource. References are case-sensitive. If the reference is omitted, details for all resources are displayed, for example `$ sipioctl get agents`.

- `flags`: Specifies optional flags. For example, you can use the --filter to further reduce the output of `get` command.

If you need help, just run `sipioctl --help` from the terminal window.

```bash
$ ./sipioctl -h
usage: sipioctl [-h] COMMAND ...
sipioctl controls the Sip I/O server
optional arguments:
  -h, --help             show this help message and exit
Basic Commands:
  COMMAND
    get                  Display one or many resources
    location (loc)       Locate sip devices
    stop                 Stops server
    reload (rel)         Reload a resource(i.e domains, agents, etc...)
Find more information at https://github.com/psanders/sip.io
```

> **Important**: Some commands (ie.: create, delete) are not available in the default implementation of the `resources` modules. Only persistent implementations will allow such command.