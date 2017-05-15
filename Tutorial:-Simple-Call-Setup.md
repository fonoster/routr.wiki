<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/simple-call-setup.png">
<br/>
In this tutorial, we will go over the typical SIP scenario of setting up a call between two sip devices. For simplicity, we will locally run **Sip I/O** as well as the two softphones.

Before you start this tutorial, make sure to see the [[Installing and Running the Server]] section if you haven't already done so.

## Register and Verify

By default **Sip I/O** comes with enough configuration to get you started. Please take a moment to review the files `config/domains.yml` and `config/agents.yml` in the root of server's folder. The `config/agents.yml` has configuration for agents 'john' and 'janie'. Here is how my softphone(Telephone) looks like:

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_1.png" width="400"></a>
<br/>
and
<br/>
<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_2.png" width="400"></a>

> Use your the host's IP as the proxy of your sip devices

Once you register both devices go back to the console and run command `./sipioctl loc`. You should see both devices, wich confirms that they registered and can reach each other:

```
$ ./sipioctl loc

ADDRESS OF RECORD        CONTACT INFO        
----                                                 
sip:john@sip.ocean.com   sip:john@192.168.1.2:64980;ob  
sip:janie@sip.ocean.com  sip:janie@192.168.1.2:64980;ob
```

## Invite Agent

This is a pretty easy step. Just type the device you want to call using the device's uri (ie.: sip:john@sip.oceanc.om), and voilà! 

<img src="https://raw.githubusercontent.com/wiki/psanders/sip.io/images/telephone_config_3.png" width="400"></a>

## What’s Next?

You can check out the [wiki](https://github.com/psanders/sip.io/wiki/Home) to see more examples. If you have any questions start an issue or contact me via:

- Twitter: [@sandedro](https://twitter.com/sandedro)
- Email: psanders@fonoster.com

