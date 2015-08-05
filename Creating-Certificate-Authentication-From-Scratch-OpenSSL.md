This tutorial is geared towards OpenSSL and generating a Certficiate Authority dedicated to the Cracklord environment. You are welcome to use an existing PKI infrastructure to generate the Queue Server and Resource certificates. There is one thing to note when creating the Queue Server certificate, however. The Queue Server certificate must have the ability to do both Server and Client Authentication. This tutorial does this through OpenSSL extensions, but an existing PKI environment should have the mechanisms to do this as well. Feel free to add specific instructions for Windows or any other PKI tools you might use.

##Creating the Certificate Authority Private Key and Certificate
We first need create a private key for the CA. 

    openssl genrsa -out cracklord-ca.key 4096

We next must create the CA certificate to be used to validate signed certificates.

    openssl req -x509 -new -nodes -key cracklord_ca.key -days 3650 -out cracklord_ca.pem

You will be prompted to answer some questions. Some example answers are provided below.

    countryName_default             = US
    stateOrProvinceName_default     = IL
    localityName_default            = Chicago
    0.organizationName_default      = Cracklord Fake Company
    organizationalUnitName_default  = Information Security
    commonName_default              = Cracklord CA Root

##Creating the Queue Server Private Key and Certificate
Before we create and sign the Queue Server key we need to configure the proper extensions to mark the certificate as User Authentication as well as Server Authentication. Create a file called openssl-ext.conf with the following content.

    [client_server_ssl]
    extendedKeyUsage = serverAuth,clientAuth

Now that this file exist we can need to generate a private key for the Queue Server.

    openssl genrsa -out queued.key 4096

We now need to create a certificate signing request to sign with the CA we previously created.

    openssl req -new -key queued.key -out queued.csr 

We now need to sign the request, while including the signing extensions we created earlier. The following command will do this.

    openssl x509 -req -extensions client_server_ssl -extfile cracklord_queued_ext.conf -in queued.csr -CA cracklord_ca.pem -CAkey cracklord_ca.key -CAcreateserial -out queued.crt -days 3650

We now have all the keys required to sign new Resource certificates as they are added and to provide mutual authentication from the Queue. 

Instructions for generating certificates and private keys for the Resource can be found [here](Creating-Resource-Certificates).