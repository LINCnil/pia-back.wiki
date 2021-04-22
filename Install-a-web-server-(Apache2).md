# Install an HTTP server: Apache2 or Nginx

## Configuring the server with Apache2 and Passenger

This part is based on the [phusion documentation]
(https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/apache/install/oss/focal.html)

### First of all, install apache2:

`sudo apt-get install -y apache2 apache2-dev`, 

then the following cryptographic software:
`sudo apt-get install -y dirmngr gnupg` 