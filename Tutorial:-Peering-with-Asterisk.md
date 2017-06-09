<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/sipio_and_asterisk_peering.png">

***

In this tutorial, we will place Sip I/O as the core of a sip network while letting Asterisk serve as Media Server. In this scenario, we will call a peer(Asterisk) from an Agent. Sip I/O will be used to handle the signaling and resource management (Agents, Peers, Gateways etc.) and Asterisk will be left to deal with IVR, conferencing, etc; therefore, Asterisk will appear just as another endpoint. The following illustration depicts the scenario:

=> Show illustration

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

<IMAGE GOES HERE>

Next, we change our focus on the files `domains.yml` and `agents.yml`. If you have a fresh installation we need to make no changes to this files. However, by running `./sipioctl -- get domains` and `./sipioctl -- get agents` you can ensure that a Domain with `spec.context.domainUri` with a value of 'sip.ocean.com' exist and that there is a 'John' Agent in the same Domain.

=> IMAGE GOES HERE

Using the information in `agents.yml` configure your softphone. The relevant information is in `spec.credentials`. Mine looks loke this:

=> IMAGE GOES HERE

Make the adjustments based on your prefer Softphone but verify that your device has registered with **Sip I/O** by running the locate command:

=> IMAGE GOES HERE

## Configuring Asterisk

The first thing we need to configure is the `sip.conf`. After making a backup of your current configuration, change your file to have something like this:

```
...
```

As per the `extensions.conf` we will configure our extension to play the classic `tt-monkeys` audio. Again, make a backup of this file and replace is content with this:

```
...
```

Reload your Asterisk

## Calling Asterisk from John's device

If everything when well, we can call `ast@sip.ocean.com` and listen to nice band of really annoying monkeys :)

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com

