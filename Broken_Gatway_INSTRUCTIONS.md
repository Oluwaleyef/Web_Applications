\# HACKMINDS Challenge 005 --- OPERATION:
BROKEN GATEWAY

**Theme:** Web Application Security Testing\
**Difficulty:** Beginner \

## Mission

You are an authorised junior tester assessing the supplied HACKMINDS
Demo Portal. Use Burp Suite Community Edition to understand the HTTP
traffic and investigate two deliberately planted weaknesses. Each
weakness has a separate CTF flag. Find both flags and explain the
security impact.

## Rules and scope

- In-scope target: `http://127.0.0.1:8000` only.
- Use the supplied synthetic account: `analyst / demo123`.
- Do not scan, attack, or test any other host or website.
- Do not expose the application to your network or the internet.
- Do not attempt denial of service, persistence, or destructive actions.
- Keep evidence free of real personal information.

## Tasks and marks

### Stage 1 --- Application discovery (15 marks)

1.  Start the local app and visit the home page.
2.  Sign in using the supplied training account.
3.  Identify the application routes and note the response status for the
    main pages.
4.  Submit one screenshot showing the app running locally.

### Stage 2 --- Burp and HTTP fundamentals (20 marks)

1.  Configure your browser to use Burp Proxy.
2.  Capture a request to `/profile?id=1001`.
3.  Identify the HTTP method, host, path/query parameter, and session
    cookie (if present).
4.  Submit a redacted request/response screenshot or saved evidence.

### Stage 3 --- IDOR investigation (25 marks)

1.  Use the profile request as your baseline.
2.  Investigate whether changing the profile identifier allows access to
    another user's profile.
3.  Record the exact request change and the server response.
4.  Recover the IDOR CTF flag and explain why the behaviour is an
    access-control failure.

### Stage 4 --- Stored XSS investigation (25 marks)

1.  Open the community comments page.
2.  Submit a harmless proof-of-execution payload in the supplied local
    lab only. The XSS flag is available to JavaScript executing in the
    comments page; use your successful proof of execution to reveal it.
3.  Verify whether the submitted content is stored and later executed
    when the comments page is loaded.
4.  Recover the XSS CTF flag and explain the root cause and impact.

Suggested harmless flag-retrieval payload for this lab:
`<script>alert(window.__HACKMINDS_XSS_FLAG)</script>`

### Stage 5 --- Evidence and report (15 marks)

Submit a concise report containing: - Scope and tools used - One finding
for IDOR and one for stored XSS - Steps to reproduce each issue -
Evidence (requests, responses, screenshots) - The two recovered flags -
Impact and practical remediation for each issue

## Evidence checklist

- [ ] Application home page running on localhost
- [ ] Burp-captured baseline profile request
- [ ] Modified profile request and response showing unauthorised profile
  data/flag
- [ ] Stored XSS submission request
- [ ] Browser evidence of harmless script execution
- [ ] Both flags recorded in report
- [ ] Remediation recommendations

## Remediation hints (not solutions)

Use server-side object-level authorisation for every profile request.
Treat comments as untrusted input; encode output for the correct context
and use a restrictive Content Security Policy as defence-in-depth.
