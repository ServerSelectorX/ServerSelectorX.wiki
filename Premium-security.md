TL;DR: Just make sure that the ServerSelectorX port is only accessible locally, just like your spigot servers, so you won't have to worry about all this below. Don't touch the password option.

What is the password option?
* The password is required for all API requests (which is why it's set to a default value, instead of being blank)
* Setting a password is not necessary if your server is secured properly.
* If you own a small server and you can't be bothered to set up a proper firewall, setting a password is a good solution to at least make it a lot harder for others to send API requests to ServerSelectorX. In any case, it is not possible for someone to destroy your server by hacking ServerSelectorX.

How secure is the connector communication?
* Not secure. The traffic is unencrypted (plain HTTP).
* The password option is used for API authentication. It's not bulletproof, while unlikely, someone could still obtain the password because it's sent to SSX in clear.

Is this bad?
* No, it is not. You just need to **make sure that the ServerSelectorX port is only accessible locally**. This also applies to your spigot servers, if players have direct access to the spigot server ports they can join with your username and get owner privileges.
* If they do get access to the ServerSelectorX API, all they can do is download your configuration files and change the placeholders in the server selector, which, while annoying, won't have irreversible impact on your server.