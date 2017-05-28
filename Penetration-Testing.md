# Penetration Testing

To make sure we secured our application properly, we performed penetration testing after each development iteration as well as on-the-go penetration tests while coding. During this process we reviewed the Risk Analysis to get a good overview of what needed to be tested. 

Further, once we started pushing the application onto the server, we wished to boost our testing efforts. Therefore, we proceeded to perform advanced penetration tests after every sprint and after every implementation of a major feature, both locally and in production.

In this chapter we will talk about different attacks we performed including manual and automated penetration testing.

## SQL injection 

SQL Injection (SQLi) refers to an injection attack where an attacker can execute malicious SQL statements that control a web application’s database server. To perform penetration tests with SQLi, we tried to inject SQL statement to input parameters, this can include url and text boxes.

An example of testing the penetration of our login is shown in *Figure 1A* where if this successfully executed would result in a SQL statement of:

    SELECT * FROM users WHERE name='' or '1'='1' and password='' or '1'='1

And would result in returning a list of all users and password. 
Protecting against SQLi is done by using prepared statements of which more information can be found under [Implementation -> Prepared statements](https://github.com/Friendster/Website/wiki/Implementation).

<img src="https://raw.githubusercontent.com/Friendster/Website/master/public/assets/img/wiki/image_15.png" width="400">

_Figure 1A: SQLi Attack On Login Form_

## XSS 

Cross-site scripting (XSS) enables attackers to inject client-side scripts into web pages viewed by other users. The possibility of the attack can be verified inserting a simple script into a input parameter, like a url or a text box. *7.2 Figure A *shows a post with a script in it, but it remains unactivated due to using the method "htmlentities()", before echoing the contents of the post.

<img src="https://raw.githubusercontent.com/Friendster/Website/master/public/assets/img/wiki/image_16.png" width="700">

_Figure 2A: XSS Attempt On Post Page_

## CSRF

Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they're currently authenticated. In order attempt a CSRF attack, we have to redirect an post requests to our website with desired content. This can easily be achieved by using an alternate site or Postman. A successful attack would then post the content of the request to our site as the logged in user. 

Below can be seen the body of a CSRF attack used with Postman:

<img src="https://raw.githubusercontent.com/Friendster/Website/master/public/assets/img/wiki/image_17.png" width="700">

_Figure 3A: CSRF Attempt_

Not only have we ourselves tried to penetrate our defense ourselves, we’ve also had another group try to unsuccessfully perform this attack as well. CSRF can be protected against by using unique IDs in forms. More information about unique IDs can be found under: [Implementation -> CSRF Tokens](https://github.com/Friendster/Website/wiki/)

## Testing tools

To conduct more advanced site-wide testing, we used two tools: Nikto and Detectify. We decided to use multiple tools, instead of one to try to gain more perspective of potential issues with our application.

Nikto was simple to use and setup, but didn’t find anything other than a few minor issues thanks to our stellar setup, it did highlight a few things we had forgotten:

    + Server: Apache/2.4.18 (Ubuntu)
    + OSVDB-3233: /icons/README: Apache default file found.
    + Server leaks inodes via ETags, header found with file /icons/README, fields: 0x13f4 0x438c034968a80
    + Apache/2.4.18 appears to be outdated (current is at least Apache/2.4.25). Apache 2.2.31 is also current for the 2.x branch.



Thanks to Nikto we configured Apache to hide the OS information, file directories and icon directory.  For how that was done, please see [Server Setup](https://github.com/Friendster/Website/wiki/Server-Setup).
For the full before and after of Nikto scans, please refer to below under: [Nikto scans](#NiktoScans).

While Detectify gave more details with each scan, it was also prone to false positives, such as SQL injection warning when prepared statements are used or CSFR warnings while using recaptcha. 

Thanks to Detectify we implemented an attentional layer of protection to our login form using CSRF token, in order to be extra sure that our security cannot be penetrated. 

### Nikto scans<a name="NiktoScans"></a>

**First time running Nikto:**

dev@Group02:/var/www/nikto$ perl program/nikto.pl -host {url}

- Nikto v2.1.6

---------------------------------------------------------------------------

+ Target IP:          {url}

+ Target Hostname:    {url}

+ Target Port:        80

+ Start Time:         2017-05-14 11:49:39 (GMT0)

---------------------------------------------------------------------------

+ Server: Apache/2.4.18 (Ubuntu)

+ The anti-clickjacking X-Frame-Options header is not present.

+ The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS

+ The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type

+ Root page / redirects to: https://{url}/

+ No CGI Directories found (use '-C all' to force check all possible dirs)

+ Apache/2.4.18 appears to be outdated (current is at least Apache/2.4.25). Apache 2.2.31 is also current for the 2.x branch.

+ Server leaks inodes via ETags, header found with file /icons/README, fields: 0x13f4 0x438c034968a80

+ OSVDB-3233: /icons/README: Apache default file found.

+ 7796 requests: 0 error(s) and 6 item(s) reported on remote host

+ End Time:           2017-05-14 11:49:57 (GMT0) (18 seconds)

---------------------------------------------------------------------------

+ 1 host(s) tested

**Nikto scan after full implementation:**

root@Group02:/var/www/nikto# perl program/nikto.pl -h {url}

- Nikto v2.1.6

---------------------------------------------------------------------------

+ Target IP:          {url}

+ Target Hostname:    {url}

+ Target Port:        80

+ Start Time:         2017-05-18 13:04:51 (GMT0)

---------------------------------------------------------------------------

+ Server: Apache

+ The anti-clickjacking X-Frame-Options header is not present.

+ The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS

+ The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type

+ Root page / redirects to: https://{url}/

+ No CGI Directories found (use '-C all' to force check all possible dirs)

+ 7796 requests: 0 error(s) and 3 item(s) reported on remote host

+ End Time:           2017-05-18 13:05:04 (GMT0) (13 seconds)

---------------------------------------------------------------------------

+ 1 host(s) tested
