# Purpose
This procedure describes how to update the certificate files used by Apache to server secure content over SSL. This procedure assumes the Apache server has been installed, has already had SSL configured and has been working prior to updating the ceritificates.

# Procedure

After receiving the "about to expire" email from SSL for free:
1. Open link in email to update page.
2. Follow prompts to verify identity and ability to access the web server.
  * **Tip** Of the options presented, copying the test file to the magic directory (typically: `/var/www/html/.well-known/acme-challenge`) seems to be the easiest way to do this and avoids waiting for the DNS servers to update.
3. Create the certificate and key files:
  * ca_bundle.crt
  * certificate.crt
  * private.key
4. Download the files from SSL for free
5. Upload the files to the user's folder on the server
6. In an SSH session, copy the files to their ultimate destination folders
  * ca_bundle.crt ==> `/etc/ssl/certs/ca_bundle.crt`
  * certificate.crt ==> `/etc/ssl/certs/certificate.crt`
  * private.key ==> `/etc/ssl/private/private.key`
7. Restart the apache service on the server
  * `systemctl restart apache2`
8. Log in to the *SSL for free* site to be reminded before the new ones expire in 3 months.

# Verification

Log into the site:
* https://test.piclinic.org/clinicLogin.php
* https://dev.piclinic.org/clinicLogin.php

If the page opens, you've successfully updated the certificates. You can also wait until after the old certs expire and try again to be 100% sure.