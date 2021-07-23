*This page assumes you installed the Queue Server via the provided .deb files. If that is not the case, please go to [Creating Certificate Authentication from Scratch with OpenSSL](Creating-Certificate-Authentication-From-Scratch-OpenSSL) for how to generate the CA and Queue Server key and certificates.* 

## Creating the OpenSSL file to configure the Resource Request
The first step is to create an OpenSSL configuration file that includes the hostnames and IP addresses of this resoruce. We have to define our DNS Subject Alternative Names for OpenSSL, so it knows what hostnames or IPs we're going to connect to the resource server with.  Create a configuration file (for example, resourced.ssl.conf) that looks similar to the following: 

```
[ req ]
default_bits = 4096
distinguished_name = req_distinguished_name
req_extensions = req_ext

[ req_distinguished_name ]
countryName                = Country Name (2 letter code)
stateOrProvinceName        = State or Province Name (full name)
localityName               = Locality Name (eg, city)
organizationName           = Organization Name (eg, company)
commonName                 = Common Name (e.g. server FQDN or YOUR name)

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.0 = <HOSTNAME OR IP ADDRESS OF RESOURCE SERVER>
DNS.1 = <ADDITIONAL HOSTNAME OR IP ADDRESS>
DNS.2 = <And so on, you only need DNS.0, but you can have as many as you need>
```

## Generating a Certificate Request
Step two is to generate a certificate request to be signed by the CA created by the Queue Server installation process as well as the associated private key. The following command will generate a certificate request. It will prompt you for several pieces of information. None of these are fully important; however, you can use them to help identify the key in the future. 

    openssl req -out resourced.csr -newkey rsa:4096 -nodes -keyout resourced.key -config resourced.ssl.conf

Now copy both resourced.ssl.conf and resourced.csr to the system you installed the Queue Server on if it is not the same system.

## Sign the Certificate Request
The final step is to sign the certificate request with the CA certificate and private key. This can be accomplished with OpenSSL as well with the following command.

    openssl x509 -req -in resourced.csr -CA /etc/cracklord/ssl/cracklord-ca.pem -CAkey /etc/cracklord/ssl/cracklord-ca.key -CAcreateserial -out resourced.crt -days 3650 -extfile resourced.ssl.conf -extensions req_ext

You can now delete the request files (*resourced.csr* and *resourced.ssl.conf*) and move the certificate file (*resourced.crt*) back to the Resource system if they are not the same.