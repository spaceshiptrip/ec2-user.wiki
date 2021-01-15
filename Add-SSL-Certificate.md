1. Obtain the certificate from GoDaddy
1. Get the actual certificate and bring to your server
1. If you try to add to your expressjs server with:
   ```
   var fs = require('fs');
   var http = require('http');
   var https = require('https');
   var privateKey  = fs.readFileSync('server.key', 'utf8');
   var certificate = fs.readFileSync('e31fb0b92b662de0.crt', 'utf8');

   var credentials = {
 	key: privateKey, 
 	cert: certificate,
 	ca: caCerts
   };

   // upload webapp
   const initRoutes = require("./upload_service/src/routes/web");
   const express = require('express')
   const app = express()

   // enable 'public' directory access and start upload webapp
   app.use(express.urlencoded({ extended: true }));
   app.use(express.static('public'))
   initRoutes(app);

   // listen to http and https://
   var httpServer = http.createServer(app);
   var httpsServer = https.createServer(credentials, app);

   httpServer.listen(8080);
   httpsServer.listen(8443);
   ```
1. The code may not work for HTTPS
1. Make sure you open the port in AWS - Using Lightsail, you need to add the rule in Network where HTTPS is for 443
1. If it still doesn't work, you need to redo the certificate with `openssl`
1. Create a new CSR and Key with the following command on your server:
   ```
                openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr
   ```
   Then log into Godaddy, go to SSL Certificates, select your cert and choose to 'rekey & manage'. There will be a few options, expand 'rekey certificate' and paste the contents of 'server.csr' into the field requesting for a CSR. Click 'Save' then scroll to the bottom of page and click submit all changes.

 

   It will take a few minutes, but you'll receive an email with the option to download your new keyed cert. Download the cert for your platform (for nodejs, choose 'other'), along with the gd_bundle cert.

 

   There are 3 things to configure for HTTPS nodejs server:

      * cert : the new cert you downloaded from GoDaddy
      * key: the server.key file you generated earlier
      * ca: the certificate authority chain. This is the gd_bundle cert that you got with your cert. Some places say you have to break this file up into separate files, but as of Node v10.16, I was able to use the file as is.

