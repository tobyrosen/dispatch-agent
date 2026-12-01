# Use a private HTTP-only provider opener

Date: 2026-12-01
Status: accepted

## Context

Provider requests validate the URL and forbid redirects. Installing a global
urllib opener affected unrelated callers and left non-HTTP protocol handlers
registered.

## Decision

Use a private opener that registers HTTP and HTTPS handlers, preserves proxy
support, and rejects redirects. Keep the existing HTTPS-or-loopback-HTTP URL
validation before opening each request.

## Consequences

The provider transport has no file, FTP, or data handler and importing Dispatch
no longer changes the process-wide urllib opener.

## Follow-up

None.
