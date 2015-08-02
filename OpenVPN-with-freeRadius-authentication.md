##Installing and setting the server
###1- Install OpenVPN
We will install OpenVPN from the existing repositories:

`#apt-get install openvpn`

Example configuration files are available here:

`/usr/share/doc/openvpn/examples/sample-config-files/`

The default configuration files are well commented and contain too much detail. I’m going to provide the configuration files of the server and client but you can use the default files if you want to add other options.

###2- Generate SSL certificates
Now, we need to generate the necessary certificates for our VPN communication:

**CA Certificate**

`#openssl genrsa -out ca.key 1024`

`#openssl req -new -x509 -key ca.key -out ca.crt (must precise a common name)`


Server certificate

`#openssl genrsa -out server.key 1024`

`#openssl req -new -key server.key -out serv_cert_req.csr (must precise a common name)`

`#openssl x509 -req -in serv_cert_req.csr -out server.crt -CA ca.crt -CAkey ca.key -CAcreateserial -CAserial ca.srl`


DH Parameters

`#openssl dhparam -out dh1024.pem 1024`


User certificate

`#openssl genrsa -out client1.key 1024`

`#openssl req -new -key client1.key -out c1_cert_req.csr (must precise a common name)`

`#openssl x509 -req -in c1_cert_req.csr -out client1.crt -CA ca.crt -CAkey ca.key -CAcreateserial -CAserial ca.srl`


The ca certificate, the certificate of the client and its key should be copied in the client side.



3. Server configuration
Here is the server configuration file. I have deleted the unnecessary parts and included just the necessary parameters to set up our VPN server:
`port 1194`
`proto udp `
`dev tun`
`keepalive 10 120`

`#Here we specify the subnet used for VPN connections`
`server 10.88.0.0 255.255.255.0`

`#We need to specify the location of the root ca, the server ca and its key and the dh parameter file.`
`#I created the files in the same location of the config file. So, I don’t need to specify the full path.`
`ca ca.crt`
`cert server.crt`
`key server.key  `
`dh dh1024.pem`

`#Cryptographic parameters`
`#These parameters must be the same in both server and client`
`cipher AES-256-CBC`
`auth SHA1`

`persist-key`
`persist-tun`

`verb 3`
`;mute 20`
