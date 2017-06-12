The risk analysis gave us a good understanding and overview of the security risks associated to our application requirements. Afterwards, we identified security requirements to which we had to conform in order to deliver a protected solution. The table below shows each security requirement that must be met along with its unique identifier, the associated risk and the features under threat.

<table>
  <tr>
    <td>ID</td>
    <td>Security Requirements</td>
    <td>Risk</td>
    <td>Under Threat</td>
  </tr>
  <tr>
    <td>S1</td>
    <td>Modify default ports, services, pages, accounts, privilege, passwords, users</td>
    <td rowspan="5">Security Misconfiguration</td>
    <td rowspan="5">All</td>
  </tr>
  <tr>
    <td>S2</td>
    <td>Disable displaying errors</td>  </tr>
  <tr>
    <td>S3</td>
    <td>SSH Configuration</td>  </tr>
  <tr>
    <td>S4</td>
    <td>Apache Configuration</td>  </tr>
  <tr>
    <td>S5</td>
    <td>Hide sensitive, unnecessary information</td>  </tr>
  <tr>
    <td>S6</td>
    <td>Prepare SQL Statements</td>
    <td>SQL Injection</td>
    <td>R1, R2, R4, R5, R7</td>
  </tr>
  <tr>
    <td>S7</td>
    <td>Input Sanitization</td>
    <td rowspan="3">Broken authentication and session management</td>
    <td rowspan="3">R1, R2</td>
  </tr>
  <tr>
    <td>S8</td>
    <td>Input Validation</td>  </tr>
  <tr>
    <td>S9</td>
    <td>Implement sessions</td>  </tr>
  <tr>
    <td>S10</td>
    <td>CSRF Tokens</td>
    <td >Cross site request forgery (CSRF)</td>
    <td>R1, R2, R5, R7</td>
  </tr>
  <tr>
    <td>S11</td>
    <td>Sanitize all input from users before displaying.</td>
    <td>Cross site scripting (XSS)</td>
    <td>R1, R2, R4, R5, R7</td>
  </tr>
  <tr>
    <td>S12</td>
    <td>Restricting file types</td>
    <td rowspan="5">Uploading malicious files</td>
    <td rowspan="5">R4</td>
  </tr>
  <tr>
    <td>S13</td>
    <td>Restrict file size</td>  </tr>
  <tr>
    <td>S14</td>
    <td>Restrict access to uploads folder via HTTP</td>  </tr>
  <tr>
    <td>S15</td>
    <td>Upload folder location separate from source code</td>  </tr>
  <tr>
    <td>S16</td>
    <td>Prevent code execution in uploads folder</td>  </tr>
  <tr>
    <td>S17</td>
    <td>PHP Configuration</td>
    <td rowspan="2">PHP related risks</td>
    <td rowspan="2">All</td>
  </tr>
  <tr>
    <td>S18</td>
    <td>Research each PHP feature for security risks before using</td>  </tr>
  <tr>
    <td>S19</td>
    <td>Implementation of reCaptcha</td>
    <td>Bruteforcing</td>
    <td>R2</td>
  </tr>
  <tr>
    <td>S20</td>
    <td>Test each feature after implementing</td>
    <td>Bugs</td>
    <td>All</td>
  </tr>
  <tr>
    <td>S21</td>
    <td>Restrict users to only required functionality</td>
    <td>User related risks</td>
    <td>All</td>
  </tr>
  <tr>
    <td>S22</td>
    <td>Verify permissions server side before acting</td>
    <td>Missing function level access control</td>
    <td>R7, R8</td>
  </tr>
  <tr>
    <td>S23</td>
    <td>Require HTTPS for entire website</td>
    <td>Sensitive data exposure</td>
    <td>R1, R2, R3</td>
  </tr>
  <tr>
    <td>S24</td>
    <td>Encrypt URL parameters</td>
    <td rowspan="3">Unvalidated redirects and forwards</td>
    <td rowspan="3">R1, R2, R4, R5, R7</td>
  </tr>
  <tr>
    <td>S25</td>
    <td>Encode URL parameters</td>  </tr>
  <tr>
    <td>S26</td>
    <td>Redirect and control all requests (No direct redirects)</td>  </tr>
  <tr>
    <td>S27</td>
    <td>Use safe encryption methods</td>
    <td>Use unsafe security protocols (encryption)</td>
    <td>R1, R2</td>
  </tr>
</table>


