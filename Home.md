## Requirements

Tripal Remote Job requires [Tripal v3](tripal.info) to be installed.
In order to fully take advantage of this module, you also need to have access to a remote server.

## Using the Tripal Remote Job module

Once the module is installed you must configure at least one remote resource to utilize.
You can do this on the module's admin page (`admin/tripal/extension/remote-resources`). 

By clicking on "Add a new computational resource" you will be presented with a form where you can enter your remote machine's details. 

_Currently only a "Remote stand-alone computational" server is supported with support for other types in development_. This type of server requires the use of an SSH key. For information on how to create this, visit [this site.](https://www.ssh.com/ssh/keygen/)

The public SSH key (typically id_rsa.pub) should be generated in ~/.ssh directory of the web user.
