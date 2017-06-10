<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/peering_banner.png">

***

In this tutorial, we will configure Asterisk to register with **Sip I/O** as a Peer. We will show how to use Sip I/O to perform all signaling and resource management (Agents, Peers, Gateways, etc) while Asterisk acts as a Media Server. With such configuration, you will greatly simplify the deployment of next telephony service. The following illustration depicts our scenario.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/peering_ilustration.png" width=600 vspace=50>

This tutorial assumes a basic knowledge of Asterisk and recommends a fresh installation of the server. You will also need a running **Sip I/O** server. Please check out the [[Installing and Running the Server]] guide if you need to install **Sip I/O**.

> For simplicity, we will run all the components in a local network.

## Configuration Overview

The configuration files found in a fresh installation of **Sip I/O** will get you started quickly. We, however, need to make some minor changes to run our scenario.

The first file we will examine is `config/peers.yml`. Make note of the username and secret for the Peer "ast" since we will be using this to configure our Asterisk. Also, search for the field `spec.device` and change it to match the Agents domain name. The file now will look similar to this:

```
- apiVersion: v1draft1
  kind: Peer
  metadata:
    name: Asterisk PBX
  spec:
    device: 'sip.ocean.com'
    credentials:
      username: ast
      secret: '1234'
```

Head to the console and run the command `./sipioctl -- get peers` to confirm the Peer exist. The result should be as follows:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_peers_cmd_output.png" width=600 >

Next, we focus our attention to files `domains.yml` and `agents.yml`. With a fresh installation, we don't need to make any changes to this files. However, you could run `get domains` and `get agents` commands to ensure that both, the Agent and Domain, exist on the server. Your output should look like so:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_domains_and_agents.png" width=600 >

Use the information in `agents.yml` to configure your softphone. The relevant information is found in `spec.credentials`. Mine looks loke this:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/john_telephone_setup_general.png" width=500 >
<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/john_telephone_setup_advanced.png" width=500 >

Make the adjustments based on your prefer Softphone. You can verify that your device registered correctly with **Sip I/O** by running the `locate` command:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/locate_john.png" width=600 >

## Configuring Asterisk

The first thing we need to configure is the `sip.conf`. After making a backup of your current configuration, change your file to look like this:

```
[general]
tcpenable=yes
udpbindaddr=0.0.0.0:6060
tcpbindaddr=0.0.0.0:6060
srvlookup=yes
context=default
dtmfmode=inband

register => ast:1234@192.168.1.2:5060/1001    ; This information should match whats in `config/peers.yml`
```

As per the `extensions.conf` we will configure our extension to play the classic `tt-monkeys` audio. Again, make a backup of this file and replace its content with this:

```
[default]
exten => 1001,1,Answer
exten => 1001,n,Playbackground(tt-monkeys)
exten => 1001,n,Hangup
```

Reload your Asterisk and check the location service. A new device will appear.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/locate_john_and_ast.png" width=600 >

## Calling Asterisk from John's device

If everything when well, we can call `ast@sip.ocean.com` and listen to a nice band of really annoying monkeys :)

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com

