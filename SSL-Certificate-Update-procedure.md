# Purpose
This procedure describes how to update the certificate files used by Apache to server secure content over SSL. This procedure assumes the Apache server has been installed, has already had SSL configured and has been working prior to updating the ceritificates.

# Procedure

After receiving the "about to expire" email:
1.  Open the domain hosting dashboard.
1.  Select the SSL certificate for `dev.piclinic.org`
1.  On a PC/Mac, create the private key and CSR for the new certificate:
    ```
    openssl req -new -newkey rsa:2048 -nodes -keyout private.key -out dev_piclinic_org_csr.txt
    ```
    Respond to the prompts as:
    ```
    Country Name (2 letter code) [AU]:US
    State or Province Name (full name) [Some-State]:WA
    Locality Name (eg, city) []:Seattle
    Organization Name (eg, company) [Internet Widgits Pty Ltd]:piclinic.org
    Organizational Unit Name (eg, section) []:
    Common Name (e.g. server FQDN or YOUR name) []:dev.piclinic.org
    Email Address []:

    Please enter the following 'extra' attributes
    to be sent with your certificate request
    A challenge password []:
    An optional company name []:
    ```
1.  Upload the CSR.
1.  Select the email verification process and send email to `admin@piclinic.org`.
1.  Click the verification link and submit the code.
1.  After verification, return to the domain hosting site to download the certificate files.
1.  From the certificate file .zip file, save these files to upload to the server:
    * `dev_piclinic_org.ca-bundle`
    * `dev_piclinic_org.crt`
1.  Upload `private.key` that you created earlier to the server.
1.  In an SSH session on the server, copy the new files to their respective locations on the server.
    * `sudo cp dev_piclinic_org.ca-bundle /etc/ssl/certs/ca_bundle.crt`
    * `sudo cp dev_piclinic_org.crt       /etc/ssl/certs/certificate.crt`
    * `sudo cp private.key                /etc/ssl/private/private.key`
1.  Restart the apache service on the server
    * `sudo systemctl restart apache2`

# Verification

Log into the site:
* https://dev.piclinic.org/clinicLogin.php

If the page opens, you've successfully updated the certificates.

View the certificate details in the browser to confirm the new certificate is in use.