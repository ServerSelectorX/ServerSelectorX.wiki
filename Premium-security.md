TL;DR: Just make sure that the ServerSelectorX port is only accessible locally, just like your spigot servers, so you won't have to worry about all this below. Don't touch the password option.

What is the password option?
* The password is required for all API requests
* Changing the password is not necessary if your server is secured properly.
* If you own a small server (why have you paid money for a plugin?) and you can't be bothered to set up a proper firewall, setting a password significantly increases the difficulty for non authorized users to send API requests to ServerSelectorX.

Please note that traffic between SSX-Connector and SSX is unencrypted. If you own a very large network and need to scale to multiple machines in different physical locations (no isolated network), use VPN or reverse proxy like nginx.