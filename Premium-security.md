How secure is the connector communication?
* Not secure. The traffic is unencrypted (plain HTTP).
* The keys should not be trusted for authentication. They can be easily obtained by getting the server.yml file (which can be done without a key). Because keys are basically pointless, the newer versions use server names because it's easier to configure.
* The new password option introduced in v2 works for authentication, but hackers could still pretty easily intercept it by doing a MITM attack on the unencrypted traffic between the connector and ServerSelectorX.

Is this bad?
* No, it is not. You just need to make sure that the ServerSelectorX port is only accessible locally. This also applies to your spigot servers, if players have direct access to the spigot server ports they can join with your username and get owner privileges.
* If they do get access to the ServerSelectorX API, all they can do is download your configuration files and change the placeholders in the server selector, which, while annoying, won't have irreversible impact on your server.