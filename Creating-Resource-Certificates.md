*This page assumes you installed the Queue Server via the provided .deb files. If that is not the case, please go to [Creating Certificate Authentication from Scratch with OpenSSL](Creating-Certificate-Authentication-From-Scratch-(OpenSSL\)) for how to generate the CA and Queue Server key and certificates.* 

##Generating a Resource Key
The first step is to generate a private key for use by the resource. This can be accomplished with OpenSSL via the following command.

    openssl genrsa -out resourced.key 4096

##Generating a Certificate Request
Step two is to generate a certificate request to be signed by the CA created by the Queue Server installation process. The following command will generate a certificate request. It will prompt you for several pieces of information. The important one is the Common Name. This needs to be the DNS name you will use to connect the Resource to the Queue Server. 

For instance if the hostname of the system is gpu-box.example.lcl, then that should also be your Common Name.

    openssl req -new -key resourced.key -out resourced.csr

Now copy this to the system you installed the Queue Server on if it is not the same system.

##Sign the Certificate Request
The final step is to sign the certificate request with the CA certificate and private key. This can be accomplished with OpenSSL as well with the following command.

    openssl x509 -req -in resourced.csr -CA /etc/cracklord/ssl/cracklord-ca.pem -CAkey /etc/cracklord/ssl/cracklord-ca.key -CAcreateserial -out resourced.crt -days 3650

You can now delete the request file (*resourced.csr*) and move the certificate file (*resourced.crt*) back to the Resource system if they are not the same.