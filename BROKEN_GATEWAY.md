**HACKMINDS Challenge 005 --- Investigation Report**

**Operation: Broken Gateway**

**Participant:** Faoye Oluwaleye Omojola. Date submitted: 07/12/2026

An assessment of the HACKMINDS Demo Portal. Using Burp Suite to
understand the HTTP traffic and investigating two deliberately planted
weaknesses, a broken-access (IDOR) and cross-scripting (XSS)
vulnerabilities to find both flags and analyze the security impact.

**Scope 1: Application discovery**

- Started the local app and visited the homepage. Logged in with the
  supplied training account.

![](images5/media/image1.png)

- Identified the application routed and response status for the main
  page:

> Route: "/http". Status: 200 OK (successful).
>
> ![](images5/media/image2.png)
>
> Screenshot of the app running locally
>
> ![](images5/media/image3.png)
>
> **Scope 2: Burp and HTTP fundamentals**

- Configured Firefox browser to use Burp Proxy.

> ![C:\\Users\\user\\AppData\\Local\\Packages\\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\\LocalState\\sessions\\219B04B99F337D71998F0E4D8DAEBE53F6CCAEC2\\transfers\\2026-49\\WhatsApp
> Image 2026-12-07 at 1.17.55
> PM.jpeg](images5/media/image4.jpeg)

- I made a request to [\`/profile?id=1001\`]{.mark}

> HTTP Method: GET
>
> Host: 127.0.0.1:8000
>
> Path: /profile
>
> Session Cookies: Not Applicable

![](images5/media/image5.png)

**Scope 3: IDOR investigation.**

- I changed the profile identifier from **"1001"** to **"1002"** and it
  allows access to another user's profile with a server response "200
  OK" which means successful.

![](images5/media/image6.png)

![](images5/media/image7.png)

- **Flag recovered:** HACKMINDS{idor_profile_boundary_broken}

- **Why?:** The vulnerability is confirmed an access-control failure
  because as an unauthorized user, I was able to access other user's
  profile just by changing the parameter without authentication.

- **Security Impact:** An attacker can manipulate user-controlled object
  identifiers (such as user IDs, account numbers, or file references in
  URLs, parameters, or API payloads) to bypass authorization controls.
  Because the application fails to verify whether the authenticated user
  owns or has permission to access the requested resource, an attacker
  can read, modify, or delete sensitive data belonging to other
  users---leading to unauthorized data disclosure, privacy breaches, or
  account/data tampering.

- **Recommended Fix:**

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

**Scope 4: Stored XSS investigation.**

- I opened the community comments page.

> ![](images5/media/image8.png)

- Alert box displayed after payload was submitted as a comment.

![](images5/media/image9.png)
- Server-side response shows "comment stored".

![](images5/media/image10.png)

- Comments displayed after the page was refreshed.

![](images5/media/image11.png)

- Flag: HACKMINDS{xss_script_execution_confirmed}

![](images5/media/image12.png)

- **Why?:** The website doesn\'t clean or block the code (script) as
  malicious. Every time another visitor opens the page, their web
  browser accidentally runs the attacker\'s hidden code, since the
  browser thinks the code came from the trusted website.

- **Security impact:** An attacker can inject malicious JavaScript into
  the application, which then executes inside the browser session of any
  user who views the affected page (particularly severe in **Stored
  XSS**, where the payload persists in the database and affects every
  visitor automatically). Because the script runs within the
  application\'s trusted origin, an attacker can read sensitive DOM
  data, hijack active user sessions or tokens, perform unauthorized
  actions on the victim\'s behalf, or redirect users to malicious sites.

- **Recommendation fix:**

<!-- -->

- Encode all untrusted user input immediately before rendering it in the
  browser based on where it appears (HTML body, HTML attributes,
  JavaScript, or URLs) using a standard security encoding library.

- Configure the website to automatically neutralize special code
  characters (like \< and \>) before displaying anything a user typed,
  so the browser displays it as harmless words rather than running it as
  instructions.

- Put a protective lock (HttpOnly) on a user\'s login session so that
  even if malicious code does run on the page, it cannot grab their
  login credentials.

- Give the browser a strict \"guest list\" (Content Security Policy)
  telling it to ignore any unexpected scripts trying to run on the page.
