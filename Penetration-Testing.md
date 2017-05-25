# Penetration Testing

To make sure we secured our application properly, we performed penetration testing after each development iteration as well as on-the-go penetration tests while coding. During this process we reviewed the Risk Analysis to get a good overview of what needed to be tested. 

Further, once we started pushing the application onto the server, we wished to boost our testing efforts. Therefore, we proceeded to perform advanced penetration tests after every sprint and after every implementation of a major feature, both locally and in production.

In this chapter we will talk about different attacks we performed including manual and automated penetration testing.

## SQL injection 

SQL Injection (SQLi) refers to an injection attack where an attacker can execute malicious SQL statements that control a web application’s database server. To perform penetration tests with SQLi, we tried to inject SQL statement to input parameters, this can include url and text boxes.

An example of testing the penetration of our login is shown in *7.1 Figure A *where if this successfully executed would result in a SQL statement of:

<table>
  <tr>
    <td>SELECT * FROM users WHERE name='' or '1'='1' and password='' or '1'='1</td>
  </tr>
</table>


And would result in returning a list of all users and password. 
Protecting against SQLi is done by using prepared statements of which more information can be found under [5.4.1 Prepared statements](#heading=h.jsx18a8vffyu).

![image alt text](image_15.png)

7.1 Figure A: SQLi Attack On Login Form

## XSS 

Cross-site scripting (XSS) enables attackers to inject client-side scripts into web pages viewed by other users. The possibility of the attack can be verified inserting a simple script into a input parameter, like a url or a text box. *7.2 Figure A *shows a post with a script in it, but it remains unactivated due to using the method "htmlentities()", before echoing the contents of the post.

![image alt text](image_16.png)7.2 Figure A: XSS Attempt On Post Page

## CSRF

Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they're currently authenticated. In order attempt a CSRF attack, we have to redirect an post requests to our website with desired content. This can easily be achieved by using an alternate site or Postman. A successful attack would then post the content of the request to our site as the logged in user. 

Below can be seen the body of a CSRF attack used with Postman:

![image alt text](image_17.png)

7.3 Figure A: CSRF Attempt

Not only have we ourselves tried to penetrate our defense ourselves, we’ve also had another group try to unsuccessfully perform this attack as well. CSRF can be protected against by using unique IDs in forms. More information about unique IDs can be found under: [5.1.3 CSRF Tokens](#heading=h.9b7bpfpv9cdo)

## Testing tools

To conduct more advanced site-wide testing, we used two tools: Nikto and Detectify. We decided to use multiple tools, instead of one to try to gain more perspective of potential issues with our application.

Nikto was simple to use and setup, but didn’t find anything other than a few minor issues thanks to our stellar setup, it did highlight a few things we had forgotten:

<table>
  <tr>
    <td>+ Server: Apache/2.4.18 (Ubuntu)
+ OSVDB-3233: /icons/README: Apache default file found.
+ Server leaks inodes via ETags, header found with file /icons/README, fields: 0x13f4 0x438c034968a80
+ Apache/2.4.18 appears to be outdated (current is at least Apache/2.4.25). Apache 2.2.31 is also current for the 2.x branch.</td>
  </tr>
</table>


Thanks to Nikto we configured Apache to hide the OS information, file directories and icon directory.  For how that was done, please see [6.6 Apache Configurations](#heading=h.eubbz3i0i8yb).
For the full before and after of Nikto scans, please refer to the Appendix under: [10.4 Nikto first and last scans](#heading=h.edtp68aa6t3).

While Detectify gave more details with each scan, it was also prone to false positives, such as SQL injection warning when prepared statements are used or CSFR warnings while using recaptcha. 

Thanks to Detectify we implemented an attentional layer of protection to our login form using CSRF token, in order to be extra sure that our security cannot be penetrated.  In the Appendix we’ve also included the first and last scans performed with Detectify under: [10.5 Detectify first and last scans](#heading=h.l78reutiaqes).