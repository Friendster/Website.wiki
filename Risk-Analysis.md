# Risk Analysis 

In order to identify the threats our application might be met with, we created a Risk Analysis which helped us categorise each risk we imagined could impact our system. 

Most of our major threats were identified through the latest OWASP Top 10 Web Security Risks list. The rest of our risks were identified before and during development. Furthermore, we made sure to keep our analysis updated based on any new risks we identified until the end of our development iteration. 

This was beneficial because it gave us an overview of the possible threats and how to mitigate them. Moreover, it formed the base for our security strategy.
For further reference about our identified risks, refer to the complete Risk Analysis below under: [Risk Analysis Table](#RiskAnalysisTable). 

The following table summarises the key risks determined based on their category, probability and impact. In our case, our top three most critical risks are SQL Injection, XSS, Broken Authentication and Session Management. The table also shows the requirements under threat for each identified risk.

<table>
  <tr >
    <td>Risk</td>
    <td>Probability</td>
    <td>Impact</td>
    <td>Under Threat</td>
    <td>Factor</td>
  </tr>
  <tr>
    <td>Security Misconfiguration</td>
    <td>8</td>
    <td>10</td>
    <td>All</td>
    <td>640</td>
  </tr>
  <tr>
    <td>SQL Injection</td>
    <td>10</td>
    <td>10</td>
    <td>R1, R2, R4, R5, R7</td>
    <td>500</td>
  </tr>
  <tr>
    <td>Broken authentication and session management</td>
    <td>10</td>
    <td>10</td>
    <td>R1, R2</td>
    <td>400</td>
  </tr>
  <tr>
    <td>Cross site request forgery (CSRF)</td>
    <td>9</td>
    <td>8</td>
    <td>R1, R2, R5, R7</td>
    <td>288</td>
  </tr>
  <tr>
    <td>Cross site scripting (XSS)</td>
    <td>10</td>
    <td>6</td>
    <td>R1, R2, R4, R5, R7</td>
    <td>240</td>
  </tr>
  <tr>
    <td>Uploading malicious files</td>
    <td>6</td>
    <td>10</td>
    <td>R4</td>
    <td>240</td>
  </tr>
  <tr>
    <td>PHP related risks</td>
    <td>6</td>
    <td>6</td>
    <td>All</td>
    <td>216</td>
  </tr>
  <tr>
    <td>Bruteforcing</td>
    <td>6</td>
    <td>5</td>
    <td>R2</td>
    <td>210</td>
  </tr>
  <tr>
    <td>Bugs</td>
    <td>3</td>
    <td>8</td>
    <td>All</td>
    <td>192</td>
  </tr>
</table>

_3. Figure A: Risk Summary Table_

## Risk Analysis Table<a name="RiskAnalysisTable"></a>

<table>
  <tr>
    <td>Risk (OWASP)</td>
    <td>Description of risk</td>
    <td>Components under risk</td>
    <td>The Risk within our system</td>
    <td>Probability [1-10]</td>
    <td>Probability desc</td>
    <td>Severity [1-10]</td>
    <td>Severity desc</td>
    <td>Mitigation</td>
    <td>Control [1-10]</td>
    <td>Risk factor</td>
  </tr>
  <tr>
    <td>Security Misconfiguration</td>
    <td>Attacker accesses default accounts, unused pages, unpatched flaws, unprotected files and directories, etc. to gain unauthorized access to or knowledge of the system.</td>
    <td>All</td>
    <td>Complete system compromise</td>
    <td>8</td>
    <td>Security misconfiguration can happen at any level of an application stack</td>
    <td>10</td>
    <td>Attackers might get full authorization to a system resulting in complete system compromise</td>
    <td>Modify default ports, services, pages, accounts, privilege, passwords, users; Disable displaying errors; Secure languages and servers configurations.</td>
    <td>3</td>
    <td>640</td>
  </tr>
  <tr>
    <td>SQL Injection</td>
    <td>SQL Injections occur when unauthorized, unintended data is sent to an interpreter and executed as part of a command or query.</td>
    <td>R1, R2, R4, R5, R7</td>
    <td>Compromised database, data loss, data modification.</td>
    <td>10</td>
    <td>Almost any source of data can be an injection vector, including internal sources.</td>
    <td>10</td>
    <td>Injection can result in data loss or corruption, lack of accountability, or denial of access. Injection can sometimes lead to complete host takeover.</td>
    <td>Prepared statements</td>
    <td>6</td>
    <td>500</td>
  </tr>
  <tr>
    <td>Broken authentication and session management</td>
    <td>Exploit implementation flaws to compromise passwords, keys, or session tokens and assume other users’ identities.</td>
    <td>R1, R2</td>
    <td>Users unable to access and use the system. As a result users leaving our product.</td>
    <td>10</td>
    <td>Very common feature, therefore it is likely that inexperienced developers will create a flawed implementation</td>
    <td>10</td>
    <td>Such flaws may allow some or even all accounts to be attacked. Once successful, the attacker can do anything the victim could do. Privileged accounts are frequently targeted.</td>
    <td>Implement tokens, text sanitization, sessions</td>
    <td>7</td>
    <td>400</td>
  </tr>
  <tr>
    <td>Cross site request forgery (CSRF)</td>
    <td>Malicious exploit of a website where unauthorized commands are transmitted from a user that the web application trusts.</td>
    <td>R1, R2, R5, R7</td>
    <td>Attackers can post and upload content using the victim's credentials.</td>
    <td>9</td>
    <td>Any function the victim is authorized to use can be used for this attack</td>
    <td>8</td>
    <td>Attackers can execute scripts in a victim’s browser to hijack user sessions, deface web sites, insert hostile content, redirect users, hijack the user’s browser using malware, etc.</td>
    <td>CSRF Tokens</td>
    <td>7</td>
    <td>288</td>
  </tr>
  <tr>
    <td>Cross site scripting (XSS)</td>
    <td>XSS flaws occur when untrusted, unescaped data is sent and executed on a web browser. This leads to hijacked sessions, defacing web sites or redirecting the user to malicious sites</td>
    <td>R1, R2, R4, R5, R7</td>
    <td>Hijacked user sessions, deface web site, redirect users</td>
    <td>10</td>
    <td>XSS is the most prevalent web application security flaw</td>
    <td>6</td>
    <td>Attackers can execute scripts in a victim’s browser to hijack user sessions, deface web sites, insert hostile content, redirect users, hijack the user’s browser using malware, etc.</td>
    <td>Text sanitization</td>
    <td>7</td>
    <td>240</td>
  </tr>
  <tr>
    <td>Uploading malicious files</td>
    <td>Applications without file validation, extension checks allow attackers to upload scripts or other malicious files onto the web server file system.</td>
    <td>R4</td>
    <td>Compromised file system, execution of malicious programs, unexpected behaviour</td>
    <td>6</td>
    <td>The prevalence is common.</td>
    <td>10</td>
    <td>Attackers can gain access to the sever.</td>
    <td>Restricting file types, size allowed to be uploaded, upload folder location separate from source code, prevent code execution in uploads folder</td>
    <td>7</td>
    <td>240</td>
  </tr>
  <tr>
    <td>PHP related risks</td>
    <td>PHP capabilities can be misused or misconfigured allowing for exploitation such as modifications on the file system, shell commands executions on the server, etc</td>
    <td>All</td>
    <td>Misconfiguring PHP access might lead to overwriting wrong files on the file system</td>
    <td>6</td>
    <td>There are many technicalities that can be easily overlooked or misconfigured</td>
    <td>6</td>
    <td>If the PHP version is exposed to attackers, and there is no properly implemented protection against external manipulation, then a system could be faced with medium-high issues</td>
    <td>Secure components with known vulnerabilities, don't use deprecated functions, disable dangerous functions in php.ini configuration file</td>
    <td>5</td>
    <td>216</td>
  </tr>
  <tr>
    <td>Bruteforcing</td>
    <td>An attack consisting of systematically checking all possible passwords and passphrases until the correct one is found.</td>
    <td>R2</td>
    <td>Compromisation of user accounts.</td>
    <td>6</td>
    <td>Systems are usually vulnerable to these sorts of attacks when no proper defences are implemented, usually because users usually utilize weak, rainbow table quality passwords.</td>
    <td>5</td>
    <td>Exposure of user information, which can be critical if the system if dealing with sensitive user data.</td>
    <td>Enforcing strong password policy; Establish maximum allowed password entry attempts; Implementation of brute-force protection.</td>
    <td>4</td>
    <td>210</td>
  </tr>
  <tr>
    <td>Bugs</td>
    <td>An programming error or flaw</td>
    <td>All</td>
    <td>Application behaving in an unintended, flawed way</td>
    <td>3</td>
    <td>Prevalence of bugs is highly correlated to how tested the code is</td>
    <td>8</td>
    <td>Severity of the risk highly depends on the type of error the code has.</td>
    <td>Automated testing; Testing.</td>
    <td>3</td>
    <td>192</td>
  </tr>
  <tr>
    <td>User related risks</td>
    <td>Users with erratic behaviour misuse intended functionality and break the application. This leads the system exposed to new risks/malfunctions/crashes.</td>
    <td>All</td>
    <td>Users might upload wrong format pictures which our application can not serve</td>
    <td>6</td>
    <td>There are many users that are not very familiar with using software</td>
    <td>3</td>
    <td>Severity is related to how much access has been given to a user.</td>
    <td>Restrict user exposed to only required functionality; Test and secure user responsibility.</td>
    <td>3</td>
    <td>144</td>
  </tr>
  <tr>
    <td>Missing function level access control</td>
    <td>Applications that control access to functionalities by only toggling the visibility in the UI must also check permissions on the server. Otherwise, attackers can forge requests to access functionality without proper authorization.</td>
    <td>R7, R8</td>
    <td>Users able to use functions such as delete comment, post, edit profile without corresponding permission</td>
    <td>5</td>
    <td>Anyone looking at exposed URL parameters can attack</td>
    <td>5</td>
    <td>Attacker, who is an authorized system user, simply changes the URL or a parameter to a privileged function.</td>
    <td>Always verify user has permission to do a function</td>
    <td>7</td>
    <td>100</td>
  </tr>
  <tr>
    <td>Sensitive data exposure</td>
    <td>Unprotected, unencrypted data (credit cards, tax IDs, authentication credentials) is stolen or modified. Attackers may commit credit card fraud, identity theft etc.</td>
    <td>R1, R2, R3</td>
    <td>Compromised user credentials</td>
    <td>3</td>
    <td>The most common flaw is simply not encrypting sensitive data.</td>
    <td>10</td>
    <td>Failure frequently compromises all data that should have been protected. Typically, this information includes sensitive data such as health records, credentials, personal data, credit cards, etc.</td>
    <td>Encrypting transferred data</td>
    <td>8</td>
    <td>90</td>
  </tr>
  <tr>
    <td>Unvalidated redirects and forwards</td>
    <td>Unvalidated redirects can be exploited by attackers to install malware or trick victims into disclosing sensitive information. Unsafe forwards may allow access control bypass.</td>
    <td>R1, R2, R4, R5, R7</td>
    <td>Redirects may trick users into disclosing their credentials. Unsafe forwards may allow users to modify other user's data.</td>
    <td>4</td>
    <td>Considering the number of pages we have it is low</td>
    <td>5</td>
    <td>If the web application hasn't taken the necessary measures to filter out untrusted input, it could cause the web application to redirect the request to a URL contained within untrusted input.</td>
    <td>Encrypt URL parameters</td>
    <td>7</td>
    <td>80</td>
  </tr>
  <tr>
    <td>Use unsafe security protocols (encryption)</td>
    <td>Outdated hashing and encryption protocols such as MD5, SH1, SH3 can be bypassed using Rainbow Tables and cracking tools. This leaves their application at severe risk of data leakage.</td>
    <td>R1, R2</td>
    <td>Compromisation of user accounts.</td>
    <td>2</td>
    <td>Utilization of old security protocols are rare, so this attacks can usually be prevented by choosing a modern protocol.</td>
    <td>7</td>
    <td>Impact to the system can be significant based on quality of the other security components. Data exposure is often the biggest issue in this sort of attack.</td>
    <td>Using safe encryption methods</td>
    <td>7</td>
    <td>56</td>
  </tr>
  <tr>
    <td>DDOS</td>
    <td>A distributed denial-of-service (DDoS) attack occurs when multiple systems flood the bandwidth or resources of a targeted system, usually one or more web servers.</td>
    <td>All</td>
    <td>Brings down the website services.</td>
    <td>1</td>
    <td>A coordinated attack of this scale doesn't happen often. Furthermore, the likeliness of success of this sort of attack is minimal when there is properly implemented protection against it.</td>
    <td>5</td>
    <td>Bring the web application down until the problem has been solved. The downtime impacts the service which can have varying levels of impact.</td>
    <td>Accept the risk of DDOS; Implement protection against it through applications such as CloudFlare.</td>
    <td>1</td>
    <td>50</td>
  </tr>
</table>