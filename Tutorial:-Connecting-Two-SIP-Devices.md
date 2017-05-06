## Scenario 

In this tutorial, we will go over a typical SIP scenario: setting up a call between two sip devices. For simplicity, we will run **Sip I/O** in the local network as well as the two softphones.

Before we start, make sure to see the [[Installing and Running the Server]] section if you haven't already done so.

## Register and Verify

By default **Sip I/O** comes with enough configuration to get you started. Please take a moment to review the following files `config/domains.yml` and `config/agents.yml` in the root of server's folder. The `config/agents.yml` has configuration for agents 'john' and 'janie'. Here is what you need for now:

[[images/telephone_config_1.png]]

```
**Device #1:**
username: john
password: 1234
domain: sip.ocean.com
--
**Device #2:** 
username: janie
password: 1234
domain: sip.ocean.com
```

> Use your the host's IP as the proxy of your sip devices

Once you register both devices go back to the console and run command `./sipioctl loc`. You should both devices, wich confirms that they registered:

```
$ ./sipioctl loc

ADDRESS OF RECORD        CONTACT INFO        
----                                                 
sip:john@sip.ocean.com   sip:john@192.168.1.2:64980;ob  
sip:janie@sip.ocean.com  sip:janie@192.168.1.2:64980;ob
```

## Invite Agent

## What’s Next?

You can check out the callflow-examples at Github to see more examples. If you have any questions leave a message or contact me via:

Twitter: @sandedro
GitHub: psanders
Email: psanders@fonoster.com

