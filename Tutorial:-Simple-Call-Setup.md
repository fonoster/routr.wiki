<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/simple_call_setup_banner.png">

***

In this tutorial, we will go over the typical SIP scenario of setting up a call between two sip devices. For simplicity, we will run all the components in a local network.

Before you start this tutorial, I recommend you take a look at [[Installing and Running the Server]] if you haven't already done so.

## Configuration Overview

**Sip I/O** comes with few configuration examples that will help you start quickly. These configuration examples, will help us gather the information we need to setup the sip devices. The files we need for this tutorial are `domains.yml` and `agents.yml` which can be found inside the `config` folder in the root of this project.

The first file we are going to review is `domains.yml`. The configuration will look very similar to the block bellow. Make a mental note of the **_domainUri_** as you will need this to configure your softphone.

```
- apiVersion: v1draft1
  kind: Domain
  metadata:
    name: Ocean Central Office
  spec:
    context:
      domainUri: sip.ocean.com
```

The next file is `agents.yml`. In this example, you will find two sets of configurations. One for `Janie` and one for `John`. Pay close attention to the **credentials** block since it contains the username and secret for both Agents.

```
- apiVersion: v1draft1
  kind: Agent
  metadata:
    name: John Doe
  spec:
    credentials:
      username: john
      secret: '1234'
    domains: [sip.ocean.com]
- kind: Agent
  apiVersion: v1draft1
  metadata:
    name: Janie Doe
  spec:
    credentials:
      username: janie
      secret: '1234'
    domains: [sip.ocean.com]
```

The command `./sipioctl -- get agents` can be useful if you need to list the Agents you have in the system. Feel free to read the [[Control Tool Overview]] and [[Control Tool Cheatsheet]] for more useful commands.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_agents_cmd_output.png" width=500>

The final piece of information that we need is the _**IP**_ of the interface that the server is listening on. 
You may find this information on the server's initial output.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/server_intial_output.png" width=500>

## Configuring the Softphones

> I'm using "Telephone" for this example. You might use any softphone you wish, but keep in mind that the configuration will look slightly different.

Configure your softphone using the information you gather in the last step. Start by completing only the required information: _username_, _domain_, _password_. Also, In the advanced section use the server's IP as your _Registrar Server_ and _Proxy_. Here is how mine looks like:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_general.png" width=500>
<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_advanced.png" width=500>

> Make sure to check the box "Use this account" to register your device

If everything went well we just need to confirm that both softphones have registered correctly. Conveniently you can use the `.sipioctl -- locate` to obtain a list of "online" devices. This may seem like a lot of information. But what's relevant here is that both `john` and `janie` are present in the location service and therefore can reach each other.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/location_service_output.png" width=600>

## Calling John!

This is a pretty easy step. Just type the device you want to call using the device's URI (ie.: `sip:john@sip.ocean.com`), and voilà! The softphone should start ringing. 

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com
