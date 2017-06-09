<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/peering_banner.png">

***

In this tutorial, we will place **Sip I/O** as the core of a sip network while letting Asterisk serve as Media Server. In this scenario, we will call a peer(Asterisk) from an Agent. Sip I/O will be used to handle the signaling and resource management (Agents, Peers, Gateways etc.) and Asterisk will be left to deal with IVR, conferencing, etc; therefore, Asterisk will appear just as another endpoint. The following illustration depicts the scenario:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/peering_ilustration.png" width=600 vspace=50>

You are going to need a working Asterisk installation. Installing Asterisk escapes the purposes of this tutorial. But they are great tutorials on the Internet to get you up quickly. Make sure to check the [[Installing and Running the Server]] guide to install and run the **Sip I/O** server.

> For simplicity, we will run all the components in a local network.

## Configuration Overview

**Sip I/O** comes with several examples files, some of which are relevant to this tutorial. We will now discuss the relevant information as well as some minor changes to examples.

The first file we will examine is `config/peers.yml`. Write down the username and secret for the Peer "ast" since we will be using this to configure our Asterisk. In the same file, there is a parameter `spec.device` that needs to change to match the Agents domain name, in our example `sip.ocean.com`. The file will look like this:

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

Running `./sipioctl -- get peers` will yield a result that is similar to following output

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_peers_cmd_output.png" width=600 >

Next, we change our focus on the files `domains.yml` and `agents.yml`. If you have a fresh installation we need to make no changes to this files. However, by running `./sipioctl -- get domains` and `./sipioctl -- get agents` you can ensure that a Domain with `spec.context.domainUri` with a value of 'sip.ocean.com' exist and that there is a 'John' Agent in the same Domain.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_domains_and_agents.png" width=600 >

Using the information in `agents.yml` configure your softphone. The relevant information is in `spec.credentials`. Mine looks loke this:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/john_telephone_setup_general.png" width=500 >
<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/john_telephone_setup_advanced.png" width=500 >

Make the adjustments based on your prefer Softphone but verify that your device has registered with **Sip I/O** by running the locate command:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/locate_john.png" width=600 >

## Configuring Asterisk

The first thing we need to configure is the `sip.conf`. After making a backup of your current configuration, change your file to have something like this:

```
[general]
tcpenable=yes
udpbindaddr=0.0.0.0:6060
tcpbindaddr=0.0.0.0:6060
srvlookup=yes
context=default
dtmfmode=inband

register => ast:1234@192.168.1.2:5060/1001
```

As per the `extensions.conf` we will configure our extension to play the classic `tt-monkeys` audio. Again, make a backup of this file and replace is content with this:

```
[default]
exten => 1001,1,Answer
exten => 1001,n,Playbackground(tt-monkeys)
exten => 1001,n,Hangup
```

Reload your Asterisk and check the location service

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/locate_john_and_ast.png" width=600 >

## Calling Asterisk from John's device

If everything when well, we can call `ast@sip.ocean.com` and listen to nice band of really annoying monkeys :)

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com

