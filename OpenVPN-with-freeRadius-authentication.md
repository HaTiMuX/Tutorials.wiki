##Installing and setting the server
###1- Install OpenVPN
We will install OpenVPN from the existing repositories:

`#apt-get install openvpn`

Example configuration files are available here:

`/usr/share/doc/openvpn/examples/sample-config-files/`

The default configuration files are well commented and contain too much detail. I’m going to provide the configuration files of the server and client but you can use the default files if you want to add other options.

###2- Generate SSL certificates
Now, we need to generate the necessary certificates for our VPN communication:

CA Certificate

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
