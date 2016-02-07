##Installing and setting the server
OpenVPN with freeRadius authentication

Openvpn is a network tool that allows users to connect remotly to a private network. Freeradius is an implementation of the RADIUS protocol which is  
used for centralized authentication, authorisation and accounting.

In this tutorial we will cover how to setup an openvpn server and use freeradius to authenticate openvpn users. 

###1- Install OpenVPN
We will install OpenVPN from the existing repositories:

`#apt-get install openvpn`

Example configuration files are available here:

`/usr/share/doc/openvpn/examples/sample-config-files/`

The default configuration files are well commented and contain too much detail. I’m going to provide the configuration files of the server and client but you can use the default files if you want to add other options.

###2- Generate SSL certificates
Now, we need to generate the necessary certificates for our VPN communication:

**CA Certificate**
```
#openssl genrsa -out ca.key 1024
#openssl req -new -x509 -key ca.key -out ca.crt (You must precise a common name)
```


**Server certificate**
```
#openssl genrsa -out server.key 1024
#openssl req -new -key server.key -out serv_cert_req.csr (You must precise a common name)
#openssl x509 -req -in serv_cert_req.csr -out server.crt -CA ca.crt -CAkey ca.key -CAcreateserial -CAserial ca.srl
```

**DH Parameters**

`#openssl dhparam -out dh1024.pem 1024`


**User certificate**

```
#openssl genrsa -out client1.key 1024
#openssl req -new -key client1.key -out c1_cert_req.csr (You must precise a common name)
#openssl x509 -req -in c1_cert_req.csr -out client1.crt -CA ca.crt -CAkey ca.key -CAcreateserial -CAserial ca.srl
```


The ca certificate, the certificate of the client and its key should be copied in the client side.



###3. Server configuration
Here is the server configuration file. I have deleted the unnecessary parts and included just the necessary parameters to set up our VPN server:

```
port 1194
proto udp 
dev tun
keepalive 10 120

#Here we specify the subnet used for VPN connections
server 10.88.0.0 255.255.255.0

#We need to specify the location of the root ca, the server ca and its key and the dh parameter file.
#I created the files in the same location of the config file. So, I don’t need to specify the full path.
ca ca.crt
cert server.crt
key server.key  
dh dh1024.pem

#Cryptographic parameters
#These parameters must be the same in both server and client
cipher AES-256-CBC
auth SHA1

persist-key
persist-tun

verb 3
;mute 20
```

Create this file in the openvn directory:
```
#cd /etc/openvpn
#vim server.conf
```

Now, let’s start the server and see if it is working correctly.

Start the server with:

`#openvpn server.conf`

You will see something similar to this:
![Starting OpenVPN server](http://img15.hostingpics.net/pics/963317OpenVPN1.png)


###4- Client Configuration
First, install openvpn on the client side.
`#apt-get install openvpn`

At this step, I assume that you have copied the root and client certificate + the key of the client to the client machine.

Now go openvn directory and create a configuration file for the client:
```
#cd /etc/openvpn
#vim client.conf
```

Here is the content of the "client.conf" file:
```
client
dev tun
proto udp

#Address of the OpenVPN server
remote 192.168.93.130 1194
resolv-retry infinite
nobind

# Try to preserve some state across restarts.
persist-key
persist-tun

# Certificates
# Similar to the server’s configuration, specify the right location of the files
ca ca.crt
cert client1.crt
key client1.key

#ns-cert-type server

#Cryptographic parameters (the must be the same on both sides)
cipher AES-256-CBC
auth SHA1

explicit-exit-notify 3

verb 3
;mute 20
```


##FreeRadius Authentication
###1- How it works
Before starting the configuration, this is how authentication to OpenVPN works with freeradius:

![FreeRadius](http://img15.hostingpics.net/pics/913112RadiusAuth.png)

1- First, the user use his login and password to authenticate.

2- The VPN server will receive the authentication request, and will send an access request to the freeradius server. This is possible after adding the freeradius plugin.

3- The freeradius server will verify the credentials provided by the user, to decide whether to provide access or not. 

Credentials OK = the radius server sends an access accept to the VPN server.

Credentials KO = the radius server sends an access reject to the VPN server.

4- Depending on the radius answer, the VPN server will allow access or not to the user. 


###2- Install and configure freeRadius
Install freeradius

`#apt-get install freeradius`

Add a new user

To declare a new user, go to the users conf file "/etc/freeradius/users" and add this line:

`username Cleartext-Password := "password"`

Add the OpenVPN server as radius client

Go to /etc/freeradius/clients.conf and add these lines:

```
client openvpn1 {
        ipaddr  = localhost #IP of the radius client (The OpenVPN server)
        netmask = 32
        secret  = 'secret' #shared secret, the client has to provide
}
```

Since I’m installing freeradius in the same machine as OpenVPN, I’m using localhost as the client address. 
Otherwise, you need to specify the correct address of the OpenVPN server.
The secret parameter is used to authenticate the radius client.


Now to apply changes we will stop and start our freeradius server:

`#/etc/init.d/freeradius stop`

Start the radius server with '-X' option. This way we will be able to view logs: 

`#freeradius -X`

![FreeRadius Started](http://img15.hostingpics.net/pics/157575OpenVPN6.png)

Now, our radius server is ready. 

To make a first verification, we will use the radest tool:

`#radtest hatim password localhost 0 secret`

![Radest](http://img15.hostingpics.net/pics/780035OpenVPN5.png)



###3- Prepare the client and the server
In the client side you should add this line to the configuration file "/etc/openvpn/client.conf":
```
#Require Credentials for authentication
auth-user-pass
```
This will prompt the user for credentials to connect to the server.

In the server side, we need to install the freeradius plugin:

`#apt-get install openvpn-auth-radius`

The plugin is installed at this location "/usr/lib/openvpn/radiusplugin.so"

Add a new file for the plugin configuration named "radiusplugin.cnf":
```
# The NAS identifier which is sent to the RADIUS server
NAS-Identifier= openvpn1
	
# The service type which is sent to the RADIUS server
Service-Type=5

# The framed protocol which is sent to the RADIUS server
Framed-Protocol=1

# The NAS port type which is sent to the RADIUS server
NAS-Port-Type=5

# The NAS IP address which is sent to the RADIUS server
NAS-IP-Address=localhost

OpenVPNConfig=/etc/openvpn/server.conf

# Allows the plugin to overwrite the client config in client config file directory,
# default is true
overwriteccfiles=true

# A radius server definition, there could be more than one.
# The priority of the server depends on the order in this file. The first one has the highest priority.
server
{
	# The UDP port for radius accounting.
	acctport=1813
	# The UDP port for radius authentication.
	authport=1812
	# The name or ip address of the radius server.
	name=localhost
	# How many times should the plugin send the if there is no response?
	retry=1
	# How long should the plugin wait for a response?
	wait=1
	# The shared secret.
	sharedsecret=secret
}
```

**Note**: You can find a default radiusplugin.cnf file here (if you are looking for more options):
http://www.nongnu.org/radiusplugin/radiusplugin_v2.0c.tar.gz

Now, modify "/etc/openvpn/server.confserver.conf" to specify to openvpn the location of the freeradius plugin: 
```
#This is necessary to tell the openvpn server to use radius for authenticating users
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/radiusplugin.cnf
```

Finally, we are ready to authenticate using our radius server.


###4- Testing