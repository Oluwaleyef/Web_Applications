# OPERATION: IDENTITY FRACTURE

## Mission briefing
A fictional service called Northstar Workspace has reported suspicious access to customer records and an unusual change in a multi-factor authentication workflow. You have been authorised to assess this local training application.

**Scope:** `http://127.0.0.1:5006` only.  
**Tools:** Browser and Burp Suite Community Edition are sufficient.  

## Rules
- Use only the synthetic accounts and records supplied in the lab.
- Do not attack systems outside localhost.
- Do not use destructive payloads, brute force, denial of service, or real OTP services.
- Capture clear request/response and browser evidence.
- Each vulnerability has its own independent CTF flag. Submit both separately.

## Objectives

### Objective 1 — Object-level access control 
Investigate how the application identifies and authorises access to workspace records. Determine whether a signed-in user can access a record belonging to another user by manipulating a client-controlled object reference.

Evidence should show:
- Your authenticated identity and a record you are allowed to view.
- The request modification you tested.
- The response demonstrating whether access was improperly granted.
- The corresponding flag, if the vulnerability is confirmed.

### Objective 2 — MFA workflow integrity 
Investigate the login and second-factor workflow. Observe how the application tracks the password and OTP stages, and whether the server independently enforces completion of the second factor before granting protected access.

Evidence should show:
- The initial login and MFA challenge.
- The relevant request/response sequence.
- Whether protected access is granted without completing the OTP step.
- The corresponding flag, if the weakness is confirmed.

## Synthetic test accounts
- `alex` / `LabPass!23`
- `sam` / `LabPass!23`

The lab uses a fixed demonstration OTP shown on the MFA challenge page. It is not connected to a real account or OTP provider.

## Submission
Submit a concise report containing:
1. Executive summary.
2. Steps to reproduce each finding.
3. Evidence (screenshots and raw HTTP excerpts).
4. Impact and realistic risk.
5. Remediation recommendations.
6. Both flags, clearly labelled by objective.

Do not include secrets from systems outside this lab.
