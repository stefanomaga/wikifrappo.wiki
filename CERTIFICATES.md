# Read: PKCS#12

**View PKCS#12 Information on Screen**
To dump all of the information in a PKCS#12 file to the screen in **PEM format**, use this command:

    openssl pkcs12 -info -in INFILE.p12 -nodes

You will then be prompted for the PKCS#12 file’s password:

    Enter Import Password:

Type the password entered when creating the PKCS#12 file and press enter. 
OpenSSL will output any certificates and private keys in the file to the screen:

    Bag Attributes
        localKeyID: AC 3E 77 9A 99 62 84 3D 77 CB 44 0D F9 78 57 7C 08 28 05 97 
    subject=/CN=Aaron  Russell/emailAddress=*********@gmail.com
    issuer=/C=US/ST=Texas/L=Houston/O=SSL Corp/CN=SSL.com Client Certificate Intermediate CA RSA R1
    -----BEGIN CERTIFICATE-----
    MIIF1DCCA7ygAwIBAgIQcOrAJCMayJsZBKJsyz/aQDANBgkqhkiG9w0BAQsFADB+
    MQswCQYDVQQGEwJVUzEOMAwGA1UECAwFVGV4YXMxEDAOBgNVBAcMB0hvdXN0b24x
    ETAPBgNVBAoMCFNTTCBDb3JwMTowOAYDVQQDDDFTU0wuY29tIENsaWVudCBDZXJ0
    ...
    bwK6ABAZUq6QcvhD0LYsXya+ncDCR6wxb9E0DWd4ATQMzxGTu/yE3kT+9Ef6IY+n
    armh3HZUfan2Hb64YD0tjLMca/PC+sKAZu28gB/3HQRHIFugvh6RO3bIoorl0jUg
    1Ml2r83++biS0HL6JdcwuuUF
    -----END PRIVATE KEY-----

# Create: Key & Crt

edit: added fixed commands:

    openssl pkcs12 -in filename.pfx -nocerts -out filename.key

    openssl pkcs12 -in filename.pfx -clcerts -nokeys -out filename.crt 

[Generate .key and .crt from PKCS12 file?](https://serverfault.com/questions/413832/generate-key-and-crt-from-pkcs12-file)

# Fix: PEM

> I had the same problem last week. Google's instructions are lacking...

Your PEM file has this line:

    -----BEGIN RSA PRIVATE KEY-----

> Delete everything above this line and it will work.

[App Engine: The private key you've selected does not appear to be valid](https://stackoverflow.com/questions/32891819/app-engine-the-private-key-youve-selected-does-not-appear-to-be-valid)