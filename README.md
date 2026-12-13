# Penetration Test Report: Unauthorized Review Submission via CORS Misconfiguration

**Date:** June 17, 2026  
**Author:** imsecure ([GitHub](https://github.com/imad457))  
**Methodology:** OWASP WSTG (`WSTG-CORS-01`) & server-side session/authorization verification  

## Executive Summary

This report documents a cross-origin security assessment targeting the PowerReviews review submission endpoint (`writeservices.powerreviews.com/war/writereview`). Misconfigured CORS headers combined with insufficient server-side origin/session binding can allow a malicious site visited by an authenticated user to read sensitive review context data (`review_session_id`, `context_hash`, `review_start_date`) and submit a review in that user's context without re-authentication.

## Key Findings & Severity (CVSS v3.1)

1. **CORS Misconfiguration (High — CVSS 3.1: 7.4)**  
   Overly permissive cross-origin access with credential support allows unauthorized origins to interact with and read responses from the review endpoint.
2. **Unauthorized Review Context Theft via CORS (High — CVSS 3.1: 7.5)**  
   Cross-origin requests can exfiltrate review session metadata (`review_session_id`, `review_start_date`, `product_template_id`, `image_template_id`, `context_hash`) to an external collector.
3. **Unauthorized Review Submission Using Stolen Context (High — CVSS 3.1: 7.3)**  
   Replaying stolen session/context parameters allows submitting reviews tied to a user's session/account flow without password re-entry, risking review integrity and moderation queues.

## Tools & Environment

- **Burp Suite Community Edition** (request/response inspection and CORS analysis)
- **Webhook.site** (proof-of-concept exfiltration endpoint during testing)

## Recommended Mitigations

- **Restrict CORS Headers:** Remove wildcard/over-broad `Access-Control-Allow-Origin` behavior when `Access-Control-Allow-Credentials` is enabled; explicitly allow only trusted origins and required methods/headers.
- **Enforce Origin Validation:** Validate the `Origin` header on state-changing API routes against a strict allowlist.
- **Bind Sessions & Tokens to Authenticated Users:** Require authenticated session/JWT verification and confirm that `session_id` / review context belongs to the authenticated user before accepting submissions.

## Repository Contents

- `Bug_bounty-edited.pdf` — Full penetration test report, request/response captures, PoC steps, and remediation code examples.

## Responsible Disclosure & Disclaimer

Published for educational and defensive security research purposes following testing and remediation guidance. Ensure all target identifiers, tokens, or sensitive details comply with applicable program rules and responsible disclosure practices before public release.
