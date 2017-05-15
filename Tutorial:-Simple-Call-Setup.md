<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/simple_call_setup_banner.png">

***

In this tutorial, we will go over the typical SIP scenario of setting up a call between two sip devices. For simplicity, we will locally run **Sip I/O** as well as the two softphones.

Before you start this tutorial, make sure to see the [[Installing and Running the Server]] section if you haven't already done so.

## Configuration Overview

**Sip I/O** comes with few configuration examples, that will help get started quickly for your basic needs. In this step, all we need to do is collect the information we need to setup our sip devices. The files we need for this tutorial are `domains.yml` and `agents.yml` which can be found inside the `config` folder in the root if this project.

The first file we are going to review is `domains.yml`. The file will look very similar to block bellow. Make a mental note of the **_domainUri_** as you will need this to configure your softphone.

```
- apiVersion: v1draft1
  kind: Domain
  metadata:
    name: Ocean Central Office
  spec:
    context:
      domainUri: sip.ocean.com
```

The next file is `agents.yml`. In this example, you will find two sets of configurations, one for `Janie` and one for `John`. Again have this information in **_credentials_** section in-hand ready for next step.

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

Another way to see this information is calling the command `./sipioctl get agents` on the console.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/get_agents_cmd_output.png" width=500>

The final piece of information that you are going to need, is the _**IP**_ of the interface that the server is listening on. 
You may find this information on the first few lines of the **Sip I/O** output. Here is an example of the server's output:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/server_intial_output.png" width=500>

## Configuring the Sofphones

Using the information you gather in the last step start your softphone, and replace accordingly. Start by completing only the required information(_username_, _domain_, _password_):

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_general.png" width=500>

In the advanced section, use the server's IP as your _Registrar Server_ and _Proxy_. Here is an example:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_advanced.png" width=500>

> For beginners I recommend using the softphone "Telephone" because this to be the easiest to start with. 

If everything when well we just need to confirm that both softphones have registered correctly. Conveniently you can use the `.sipioctl location` to obtain a list of "online" devices. For the moment don't worry about all the information in the output. What's important is that both `john` and `janie` are present in the location service and therefore can reach each other.

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/location_service_output.png" width=600>

## Calling John!

This is a pretty easy step. Just type the device you want to call using the device's uri (ie.: sip:john@sip.oceanc.om), and voilà! 

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com