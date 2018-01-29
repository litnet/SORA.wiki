### Firewall
Below is a list of used ports that may need to be allowed through the firewall:

<br/>

**179**   BGP (between host PC and BGP route generator VM using [bgpsimple](https://github.com/litnet/SORA/wiki/BGP-route-generation-for-testing)

**6633**   OpenFlow (between host PC and switch)

**6343**   SFlow (between host PC and switch)

**8008**   Sflow-RT software (monitoring webpage on localhost:8008 on host machine)
<br/>

Passwordless SSH from the host to the [software router VM](https://github.com/litnet/SORA/wiki/Software-router-VM-configuration) must be configured. Please use `ssh-keygen` to generate an RSA key and then `ssh-copy-id` to copy credentials over to the virtual machine. Port 22 must be open on the virtual machine to allow SSH.

