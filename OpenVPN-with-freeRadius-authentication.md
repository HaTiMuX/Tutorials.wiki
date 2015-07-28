##Installing and setting the server
###1- Install OpenVPN
####Title
Installing openvpn is very easy, just type the following command:

`apt-get install openvpn`

After install, copy example configuration files to the openvpn directory:

`cp -r /usr/share/doc/openvpn/examples/sample-config-files/* /etc/openvpn`

We will use these sample configuration files to set up our server and client configuration later.

Go to /etc/openvpn:

`cd /etc/openvpn`

Uncompress "server.conf.gz" that contains the server configuration file:

`gzip -d server.conf.gz`

Display the content of "server.conf" to view the sample configuration file of the server:

`cat server.conf`

The client configuration file is "client.conf" file:

`cat client.conf`
