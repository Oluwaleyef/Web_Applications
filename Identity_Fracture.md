**HACKMINDS Challenge 006 --- Investigation Report**

**Operation: IDENTITY FRACTURE**

**Participant:** Faoye Oluwaleye Omojola.

Date submitted: 15/12/2026

Lab URL: http://127.0.0.1:5006

An assessment of the HACKMINDS Demo Portal. Using Burp Suite to
understand the HTTP traffic and investigating two deliberately planted
weaknesses, a **broken-access (IDOR)** and **MFA workflow integrity**
vulnerabilities to find both flags and analyze the security impact.

**Scope: Python Virtual Environment Setup**

- Started the terminal on the provided test directory.

- Created a virtual environment with "python3 --m venv" adding
  path/to/venv and installed the pip file.

![](images/media/image1.png)

![](images/media/image2.png)

- Launched the "python app.py" to run the localhost.

![](images/media/image3.png)

**Objective 1: Object-level access control (IDOR)**

- Localhost homepage: http://127.0.0.1:5006

![](images/media/image4.png)

- Authenticated identity and authorized records.

> User: Sam
>
> ![](images/media/image5.png)
>
> ![](images/media/image6.png)
>
> ![](images/media/image7.png)

- Request modification to access another user login (id=R-1001) tested
  and successful with response 200 OK.

- Flag retrieved : **HACKMINDS{idor_object_boundary_broken}**

> ![](images/media/image8.png)

- **Impact:** An attacker can manipulate user-controlled object
  identifiers (such as user IDs, account numbers, or file references in
  URLs, parameters, or API payloads) to bypass authorization controls.
  Because the application fails to verify whether the authenticated user
  owns or has permission to access the requested resource, an attacker
  can read, modify, or delete sensitive data belonging to other
  users---leading to unauthorized data disclosure, privacy breaches, or
  account/data tampering.

- **Recommended Remediation:**

<!-- -->

- **Enforce Server-Side Authorization Checks:** On every request, verify
  that the currently authenticated user has explicit permission to
  access or modify the requested object before returning or altering
  data.

- **Scope Queries to the Authenticated Session:** Derive the user\'s
  identity from the server-side session or validated token rather than
  trusting client-supplied user IDs.

- **Use Indirect or Non-Sequential Identifiers:** Replace predictable
  sequential integers (e.g., 1001, 1002) with randomly generated UUIDs
  (v4) to prevent enumeration, while still keeping strict access control
  checks in place

> **Obejective 2: MFA workflow integrity**

- The initial login on user "Sam" and MFA requesting for OTP.

> ![](images/media/image9.png)

- The raw HTTP response : 200 OK

> ![](images/media/image10.png)
>
> ![](images/media/image11.png)

- Protected route tested: <http://127.0.0.1:5006/protected>

- Server response: 200 OK

> ![](images/media/image12.png)

- Flag: **HACKMINDS{mfa_second_factor_not_enforced}**

> ![](images/media/image13.png)

- **Impact:** Unauthorized Access to Sensitive Data & Actions. Attackers
  can gain unrestricted access to protected dashboards, personally
  identifiable information (PII), financial records, or administrative
  functions.

- **Recommended remediation:**

<!-- -->

- **Enforce server-side session state checks:** Update the session
  management logic to issue a restricted, pre-authenticated token after
  password verification that only grants access to the MFA verification
  endpoint.

- **Require full authentication claims on protected routes:** Configure
  backend middleware/authorization guards on all protected APIs and web
  pages to verify that the user's session token contains a verified MFA
  claim (amr: \[\"pwd\", \"mfa\"\] or equivalent flag) before serving
  content.

- **Invalidate Incomplete Sessions:** Ensure that navigating away from
  the MFA prompt or attempting to access restricted URLs prematurely
  either redirects back to the MFA challenge or invalidates the partial
  session.

- **Implement Automated Access Control Testing:** Add integration tests
  to the CI/CD pipeline that specifically attempt to access protected
  endpoints using a pre-MFA session token to prevent regression.

**Executive Summary:**

During recent security testing, a **High/Critical severity
vulnerability** involving **Broken Access Control and Multi-Factor
Authentication (MFA) Bypass** was identified in the web application.
While the login portal successfully prompts users for a secondary
authentication factor, the application fails to enforce MFA completion
at the session and endpoint level---allowing anyone with valid primary
credentials (username and password) to navigate directly to protected
areas and bypass the MFA requirement entirely.

**Final Recommendation:**

Immediate remediation is recommended. The development team should update
server-side session management to restrict pre-MFA session tokens
exclusively to the verification endpoint, and enforce strict backend
authorization checks across all protected routes to confirm full MFA
verification before granting access.
