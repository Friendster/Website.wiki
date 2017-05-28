# Server Setup

## Operating System  

We have agreed to use a virtual device running Ubuntu 16.04 where we have set up an Apache2 server and configured it to run MySQL and PHPMyAdmin.

To limit the possible attack venues from unused ports, we used Uncomplicated Firewall(UFW) to limit our open ports to only three. One of them is port {NewSSHPortNr} for SSH and SFTP requests, which we need for connecting to the server with both Putty and FileZilla.  Port 443 is used for accessing our system through HTTPS. Finally, port 80 reroutes traffic to port 443, thus forcing the client useragent to use HTTPS instead of HTTP.

### UFW Configurations tutorial

1. Install UFW:

`sudo apt-get install ufw`

2. Disable it immediately (I had to rescue-boot because I was locked out of my own SSH login):

`sudo ufw disable`

3. Set "deny" as default rule (this blocks all ports):

`sudo ufw default deny`

4. Allow the ports you need:

`sudo ufw allow {port}`

5. If you're certain the rules above do not break your SSH connection, enable UFW:

`sudo ufw enable`

## PHP Configuration 

 The advantages of PHP can lead to major security vulnerabilities, therefore, we considered and mitigated the language specific security risks by researching and applying some of the best PHP configuration practices that fit our application. An initial protection measure was upgrading to the latest PHP version (7.0.15) using the commands:

`sudo apt-get update | apt-get upgrade`

The next step was setting PHP specific configurations. The php.ini file that we configured can be found in the hand in supplement of this project. 

By default PHP has access to remote files. We wanted to restrict access to a single folder dedicated to storing user uploaded content. Therefore we defined two directories where PHP has access to read and write files:

> open_basedir = "var/www/html:var/www/uploads"

Another configuration was disabling errors being displayed. This was essential for preventing the leaking of valuable information about the system to a potential attacker in case errors occurred.
> display_errors = off

Another important step of php configuration was securing sessions. PHP is by default configured to store session data on the server and a tracking cookie on client side (PHPSESSID) with unique ID for the session. The following line enables cookies for storing sessions:

> session.use_cookies = 1

 We disabled changing the session id through the PHPSESSID query parameter inside a url:
 
> session.use_only_cookies = 1. 

Then, following the official recommendation from the php manual, we initialized strict mode to protect from a session fixation attack with an uninitialized session ID

> session.use_strict_mode = 1

Another protection measure was setting the cookie to be accessible only through the HTTP protocol. This setting can effectively help to reduce identity theft through XSS attacks.

> session.httponly = 1;

An added security procedure was enabling cookies only over secure HTTPS connections:

> session.cookie_secure = 1;

## SSH Configuration 

Since the server was not locally hosted, we used Putty to gain SSH access to the server on port 22 with root user. However, using these SSH defaults makes our server vulnerable to brute force bot attacks. Therefore, we decided to disable root access with SSH. 

We first had to create a new sudo user instead of root:

`adduser <username>`

`usermod -aG sudo <username>`

Then we modified the sshd configuration file by setting SSH to be on port {NewSSHPortNr} and disabling root access with SSH:

`nano /etc/ssh/sshd_config`

> Port 22 => {NewSSHPortNr}

> PermitRootLogin no => PermitRootLogin yes

Once all modifications were done we restarted the SSH Daemon

`service sshd restart`

## HTTPS 

To further secure the application from threats such as the man-in-the-middle attack, we have enforced HTTPS. Therefore, we utilized the .htaccess file to redirect all requests to a secure SSL connection. The main benefit of this approach is traffic encryption between the client and our server. Thus, unlike normal HTTP requests, such a connection makes sure that user information is kept confidential.

Another benefit of HTTPS is a digital certificate issued by a trusted authority. This allows the user to verify the identity of the application server. Unfortunately, this effect was negated due to the lack of verification of our SSL Certificate.

*Figure A* illustrates how redirecting to HTTPS is implemented in .htaccess.


    RewriteEngine On
    RewriteCond %{HTTP_HOST} ^188.226.140.147 [NC]
    RewriteCond %{SERVER_PORT} 80
    RewriteRule ^(.*)$ https://188.226.140.147/$1 [R,L]

_Figure A: .htaccess - HTTPS Redirect_

## .htaccess 

In addition to using .htaccess to redirect to HTTPS, we also use it to redirect from urls we don’t want the user to see or go to:

    RewriteCond %{REQUEST_URI} !=/index.php
    RewriteCond %{REQUEST_URI} !.*\.png$ [NC]
    RewriteCond %{REQUEST_URI} !.*\.jpg$ [NC]
    RewriteCond %{REQUEST_URI} !.*\.css$ [NC]
    RewriteCond %{REQUEST_URI} !.*\.gif$ [NC]
    RewriteCond %{REQUEST_URI} !.*\.js$ [NC]
    RewriteRule .* public/index.php

_Figure A: .htaccess - Redirection to public/index.php_

*Figure B*: shows a snippet from .htaccess that prohibits PHP execution.

    SetHandler none
    SetHandler default-handler
    Options -ExecCGI
    php_flag engine off

_Figure B: .htaccess - Deny PHP execution_

## Apache configuration 

By doing penetration testing, we discovered a few minor issues relating to information we were sharing publicly. We fixed it using Apache. 

`nano etc/apache2/apache.conf`

One issue was the enabled directory indexing which made our folders visible to anyone accessing our server. We solved this problem by deleting the Indexes option from apache.conf in the <Directory /var/www/> section.

We also reduced the server information displayed in request headers by editing the following lines:

> ServerTokens Prod

> ServerSignature Off

Finally, we removed icons/README from website by running the command:

`a2dismod alias`

Once all changes were made we restarted apache:

`service apache2 restart`