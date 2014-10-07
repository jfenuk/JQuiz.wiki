First you need the **openvpn** package:

`sudo apt-get install openvpn`

Then you can connect like this:

`sudo openvpn --config /path/to/config.ovpn`

The sudo is important because **OpenVPN** won't be able to connect otherwise (I think because it has to change the routes).


[Askubuntu.com](http://askubuntu.com/questions/460871/how-to-setup-openvpn-client)