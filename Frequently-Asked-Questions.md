## Why are the bullets in "/party" different colors?
* The bullet color represents if you are able to execute that sub command at that time. It checks for party membership and if you're the leader or not. Red signifies that you will get an error message if you try to execute the sub command, while Green signifies that you should be able to execute it.
* This feature is designed for players to quickly glance at.

## Where/What are the permissions?
* Simple; there are none! Any player has access to create a party, and there are no features restricted by permissions. This may change in the future as the configuration file is expanded.

## Where is the log file?
* The path of the log file, from the plugins directory, should be `ProxyParty/log.json`.
* Multicraft will probably not show this file on their panel.

## Where is the configuration file?
* The path of the config file, from the plugins directory, should be `ProxyParty/config.yml`.
* If you need a fresh config file, delete the file and restart your server. Or you can copy and paste the default file found [HERE](https://github.com/heyimblake/ProxyParty/blob/master/src/main/resources/config.yml).